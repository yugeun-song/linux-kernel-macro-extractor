# Architecture

## C expression rewrite rules

kmx cleans up expanded C expressions using only rewrites that hold for every C
expression:

- **Redundant parentheses.** Parentheses are dropped only when the C grammar
  proves them redundant. `(x) - y` keeps its parentheses whenever `x` could be
  a type name, because `(x)` would then be a cast. Function parameters are
  known variables, and declarations inside a statement expression `({ ... })`
  prove which identifiers are types and which are variables.
- **Integer constant folding.** Operations on integer constants fold into one
  literal of the same type: `1UL << ((39) - 1)` becomes `0x4000000000UL`.
  Results of bit operations or hexadecimal operands are written in hexadecimal.
  Undefined or implementation-defined operations (signed overflow, shifts by
  the width of the type, or right shifts of negative values) are never folded.
- **`sizeof`, `offsetof`, and `typeof`.** `sizeof` and `offsetof` of a kernel
  type fold into numbers when the build can answer them exactly (see
  [Types from the build](#types-from-the-build)): `PAGE_SIZE / sizeof (struct
  mem_section)` becomes `0x100UL`, so `NR_SECTION_ROOTS` on 4.6 arm64 ends as
  `1024`. Basic types and pointers fold from the 64-bit LP64 data model,
  `sizeof` of an expression folds when its type is certain, and `typeof` of
  such an expression works in a cast.
- **Compiler builtins.** `__builtin_constant_p(e)` becomes `1` only when `e` is
  a constant expression containing no function call, because GCC answers `0` or
  defers for anything else. `__builtin_choose_expr` selects its branch under
  the same condition. `__builtin_clz`, `ctz`, `popcount`, `parity`, `ffs`,
  `clrsb`, and `bswap32/64` fold using GCC's argument conversions; `clz` and
  `ctz` of zero (undefined behavior) stay as written.
- **Constant conditionals.** A conditional (`?:`) with a constant condition
  keeps only the selected operand, converted to the common type of both
  operands once both types are certain. A call's type comes from the
  declaration compiled by the build. For example, `order_base_2(sizeof(struct
  page))` on 6.18 arm64 ends as `6`.
- **Enum constants.** An enum constant in an expression folds to its value when
  the build's DWARF holds its enum, the enum is visible in the context, and the
  value fits in `int`.
- **Associative constant chains.** Constants in a chain of `&`, `|`, `^`,
  `+`/`-`, or `*` combine into one constant wherever operand types make the
  combination exact: `pmd & 0xffffffffffe00000UL & 0xffffffffffffUL` becomes
  `pmd & 0xffffffe00000UL`.
- **Repeated casts.** A cast applied to its own result is written once:
  `(unsigned long)(unsigned long)address` becomes `(unsigned long)address` (as
  in riscv64's `virt_to_phys`, where `__pa()` recasts an already-cast value).
  Only basic types and pointers to them qualify, because a typedef name could
  be a variable and `typeof` of a variably modified type evaluates its operand.
- **No-op statements in statement expressions.** Empty statements and `(void)`
  applied to a constant or to a non-VLA `sizeof` are removed from statement
  expressions. With `CONFIG_DEBUG_VM` off, `({ VM_BUG_ON(x); y; })` becomes
  `({ y; })`. The final statement carries the expression's value and stays;
  `({ y; })` is not reduced to `y`, because the two differ as lvalues and in
  constant expressions.

Each resolved `sizeof` or `offsetof` gets its own node under the macro that
used it, showing the value, the type's definition and source location, and its
members with offset and size (up to 20 members unless `--all` is given). Each
replaced enum constant gets a node showing its definition.

```
└─ sizeof (struct mem_section) = 16 (0x10)
     struct mem_section            kernel/include/linux/mmzone.h:1040
     offset  size  member
          0     8  unsigned long section_mem_map
          8     8  unsigned long *pageblock_flags
     (DWARF of this build: the same in 3 compile units)
```

## How it works

```mermaid
flowchart LR
    T[kernel git tree] --> V{index fresh?}
    V -- edited, HEAD moved or .config changed --> R[refresh]
    V -- yes --> I[(index)]
    R --> I
    I --> C[candidates for NAME]
    C --> X[contexts: one virtual TU per defining header, or --in / --include]
    X --> S[directive simulation with Kbuild flags]
    S --> J[judge every candidate]
    S --> E[layered expansion and C value]
    E --> K[Kconfig explanation for CONFIG_ symbols]
    J --> M[TU census across the build]
    M --> O[report: tree, steps, report, brief or JSON]
    K --> O
```

**Index.** On first use, kmx indexes every tracked source, header, Kconfig, and
generated file: about 87,000 files and 3 million names for a Linux 6.12 tree,
taking about 2.5 seconds on 8 cores. Every directive definition is recorded
with its location and `#if` nesting depth, along with enum constants, enum
types, and every identifier used inside a `#define` body (which powers `uses`).
Names live in memory-mapped FSTs.

**Contexts.** A macro has no value in isolation. By default, kmx builds one
virtual translation unit per header that defines the name, preprocessed with
real Kbuild flags read from a `.o.cmd` file. If the expansion still contains
identifiers defined by another header, kmx adds those headers automatically
unless doing so would change which definition wins. `--in FILE[:LINE]` uses
the exact TU of a source file instead, and `--include` builds a virtual TU from
the named headers.

**Simulation.** The simulator implements the C preprocessor's directive layer
as GCC does: the Kbuild include chain (quote, `-I`, and `-isystem` paths),
`#include_next`, include guards, `#pragma once`, `push_macro`/`pop_macro`,
`__has_include`, `__has_attribute`, `__has_builtin`, GNU variadic extensions,
and `__VA_OPT__`. Predefined macros come from running the configured compiler
with the kernel's own flags.

**Choosing the headline.** When multiple headers define the same name
differently, kmx counts which definition each TU of the build ends up seeing.
If header B includes header A and B's definition comes last, a TU including
both sees B's definition. The headline is the variant seen by the most TUs. For
example, `HZ` is `1000` on an x86_64 build with `CONFIG_HZ_1000=y`, not `100`
from the UAPI header: `include/asm-generic/param.h` includes the UAPI header,
removes `HZ` with `#undef`, and redefines `HZ` as `CONFIG_HZ`.

**Census.** A macro is TU-dependent if a source file defines it, if headers
define it differently, if it is a fallback under `#ifndef NAME`, or if it
depends on per-object Kbuild symbols such as `KBUILD_MODNAME`. For TU-dependent
macros, kmx enumerates the TUs linked by the current build from `vmlinux.a` (or
from the `built-in.a`/`built-in.o` lists linked by top-level and arch Makefiles
in older kernels), `lib.a` archives, `modules.order`, and `.mod` files.
Composite objects, thin archives, and `objcopy`-derived objects (`*.stub.o`,
`*.pi.o`) are traced back to their sources. kmx assigns each TU its variant
from `.o.cmd` dependency lists, simulating a TU only when dependency lists are
insufficient (at most 16 TUs for competing headers). When the active definition
depends on `MODULE`, module objects (compiled with `-DMODULE`) receive the
module definition so `THIS_MODULE` and `module_init` show separate built-in and
module variants. `--no-census` disables the census.

**Kconfig.** kmx parses the full Kconfig tree, including Kconfig's macro
language, and evaluates it with `menuconfig` semantics: visibility,
dependencies including `depends on X if Y`, `select`, `imply`, defaults,
choices (with dependent entries forming submenus), ranges, typed comparisons,
and `MODULES`-off demotion. Values decided by toolchain tests
(`$(cc-option,...)` and similar) come from `.config`, and any `select` or
`imply` depending on a toolchain test follows the recorded outcome. Each
`CONFIG_` node explains why the symbol has its value and which defaults or
selects lost. Evaluation matches `.config` exactly on every tested
configuration.

**What-if.** `--set SYM=VAL` applies a user override, re-evaluates the entire
Kconfig tree, regenerates `autoconf.h` in memory, and answers the query against
that state. kmx reports every symbol whose value changed. For example, an arm64
query with `--set ARM64_64K_PAGES=y` reports `PAGE_SIZE = 65536 (0x10000, 64
KiB)`. Overrides that cannot take effect are errors: wrong type, out-of-range
number, or a value overruled by Kconfig rules (such as `--set
X86_LOCAL_APIC=n` on x86_64: `"Kconfig keeps X86_LOCAL_APIC at y: default y
applies (no prompt: the value is always computed)"`).

**Enums.** For an enum constant, kmx shows the active body of the enum after
`#if` processing, expands X-macro members, computes every member's value in
order, and lists excluded members together with their `#if` conditions.

## Source layout

Each stage lives in its own module under `src/`:

| Module | Responsibility |
| --- | --- |
| `tree` | kernel tree detection, git queries (`git`), `.config` (`dot_config`), architecture rules (`arch`), source and object `Layout` (`layout`) |
| `index` | `sources` lists tracked and generated files, `extract` collects definitions and uses, `build` assembles the FST index, `verify` detects edits, `format` encodes the index |
| `syntax` | lexer (`lex`), directive scanner (`scan`), enum finder (`enums`) |
| `pp` | preprocessor: `sim` runs the directive layer (`sim/include` resolves includes and guards), `expand` expands macros, `expr` evaluates `#if` expressions, `files`, `hide_set`, `macros`, `kbuild` reads compile flags, `predef` and `features` model the compiler |
| `kconfig` | Kconfig parser (`parse`), model (`model`), and evaluator (`eval`) |
| `types` | DWARF type table: `dwarf` reads `vmlinux` and module DWARF, `encode` serializes the compact table, `mod` queries layouts and freshness |
| `analysis` | query engine: `candidates`, `context`, `show`, `expand` (arbitrary-text and line expansion), `expansion` (layered expansion tree), `explain` (`#if` chain reasons), `report` (report data model), `value`, `c_const` (typed C integer arithmetic), `c_expr` (conclusion cleanup and rewrites), `c_func` (self-named C function lookup), `c_type` (C type resolution and `sizeof`/`offsetof`), `census`, `build_graph` (`build_graph/scan` reads `.cmd` files and archives), `enums`, `kconf` (Kconfig details and what-if) |
| `workspace` | opens a tree, checks index freshness, refreshes indexes, and manages per-tree caches |
| `store` | data directory layout: projects, manifests, generations, memoization |
| `projects` | index status for `kmx ls` and lookup by ID or path |
| `render` | terminal and JSON output: `tree`, `steps`, `sections`, `table`, `c_format`, `human`, `paths`, `style` |
| `cli`, `cmd` | argument parsing (`cli`), command handlers (`show`, `expand`, `grep`, `list`, `manage`, `validate`), and shell completions (`complete`, `completion/`) |
| `intern`, `error`, `timing` | string interning (`intern`), unified error types (`error`), and phase timing (`timing`) |

## Types from the build

The compiler records the size and layout of every type it uses in the DWARF of
`vmlinux` and each kernel module. kmx reads that DWARF from `vmlinux` and from
every module listed in `modules.order` once per build, storing a compact table
of structures, unions, enums, typedefs, functions, and variables keyed by name
and declaration line. Queries read this table from disk. The first query after
a build that needs type info builds the table in a few seconds, unless `kmx
TREE index` already built it (kbuildlab's `tags` command runs `kmx index`, and
`kbuildlab update` runs `tags` after building).

kmx answers a `sizeof`, `offsetof`, or enum lookup only when the result is
certain:

- **Visibility.** The type must be visible where the macro expands: its
  definition lies in a file of the context on a line not excluded by `#if`.
  When the defining header is outside the context and only one header defines
  that name, kmx includes it automatically and notes the addition after the
  tree.
- **Uniqueness across compile units.** A type definition must have the same
  size in every compile unit that uses it, and the same members for `offsetof`.
  Headers compiled twice under different macros (such as `fs/binfmt_elf.c`
  included via `compat_binfmt_elf.c`) leave ambiguous types unresolved.
- **Build freshness.** The build must be newer than the sources. If any tracked
  source file or `.config` is newer than `vmlinux`, kmx skips type folding and
  names the newer file after the tree. Any module older than the newest source
  is excluded.
- **Uncompiled types and alignment.** Types unused by any compiled unit do not
  appear in DWARF. `__alignof__` is never folded because DWARF does not record
  whether a type is packed.

## Index and data store

The data directory is `$KMX_HOME`, falling back to `$XDG_DATA_HOME/kmx` and
then `~/.local/share/kmx`. The store persists across reboots. Each pair of
source tree and build directory is one project; two different paths are two
separate projects even when they hold identical kernels.

Each project keeps one state of its tree. A fingerprint records the kernel
version, HEAD commit and git tree hash, dirty state, and a hash of `.config`:

- Every invocation checks the fingerprint and every indexed file: about 87,000
  `stat` calls in roughly 12 ms. Content hashing distinguishes real edits from
  timestamp-only touches, and newly added files are detected via changed
  directories and `git check-ignore`.
- When files changed, HEAD moved (commit, checkout, rebase, or pull), the
  kernel version changed, or `.config` changed, kmx reports the change on
  stderr and updates the index before answering: incrementally (~0.1 s for a
  typical edit), or with a full rebuild for large changes or architecture
  changes. A commit that leaves file contents unchanged (such as an amended
  commit message) updates only the recorded HEAD.
- `--norefresh` reports the difference (including a `.config` diff) and exits
  with status 3 instead of updating.

Results are memoized per index state and build so repeated queries take about
15 ms; relinking `vmlinux` or rewriting `modules.order` invalidates the memo.
Analysis caches (Kconfig, build graph, compiler answers, and the type table)
live beside the index and refresh when their inputs change.

`kmx ls` lists every project, similar to `docker images`:

```
$ kmx ls
ID            NAME     KERNEL    COMMIT        CONFIG        CONTENT       ARCH    STATE       INDEXED     SIZE      TREE
fc789d5303c8  -        4.6.7     096998b11906  5be1a07c9d22  78cdbc68fe13  arm64   up to date  1 hour ago  31.9 MiB  ~/kernels/v4.6-arm64/kernel
2c2efcc13985  desktop  6.12.112  7aba70ab2e8d  e03f6a41b8c7  7144062f30c5  x86_64  HEAD moved  3 days ago  87.1 MiB  ~/kernels/v6.12-x86_64/kernel
2 kernel trees, 119.0 MiB in ~/.local/share/kmx
```

When the table is wider than the terminal (or `COLUMNS` when stdout is not a
terminal), `kmx ls` switches to one tree block per index:

```
fc789d5303c8  -  4.6.7  arm64  up to date
├─ commit   096998b11906
├─ config   5be1a07c9d22
├─ content  78cdbc68fe13
├─ indexed  1 hour ago
├─ size     31.9 MiB
└─ tree     ~/kernels/v4.6-arm64/kernel
```

`NAME` is the label assigned with `kmx name`, and `CONFIG` is the hash of the
indexed `.config` (`inspect` shows the same fields). Two trees on the same
kernel version and commit have distinct `CONFIG` hashes when their
configurations differ, and `NAME` labels them. A valid name has up to 32
letters, digits, `.`, `_`, `+`, or `-`, does not start with `-`, and belongs to
one index at a time; it lives beside the index so rebuilding preserves it, and
`kmx name ID|TREE --clear` removes it.

`CONTENT` is the git tree hash of the indexed HEAD, suffixed with `+` when the
index includes uncommitted edits. `STATE` is `up to date`; `edited`, `HEAD
moved`, or `config changed` (updated on next analysis); `old format` (rebuilt
on next use); or `missing`, `build missing`, `not a kernel`, or `incomplete`
(removed by `kmx prune`). `kmx inspect ID|TREE` prints full metadata, `kmx rm
ID|TREE` deletes indexes, and `kmx TREE index` rebuilds an index from scratch.
`--json` formats `ls` and `inspect` as JSON Lines.
