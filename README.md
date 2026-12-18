# kmx

kmx is a config-aware explorer for Linux kernel macros.

Much of the kernel is written in macros, which the preprocessor erases before
anything else sees the code. Names such as `PAGE_SIZE`, `HZ`, or `pr_fmt` have
many definitions across architectures, headers, and source files, and the active
definition depends on `.config`, the compiler, the include path, and the
translation unit. For a macro, an enum constant, or a `CONFIG_` symbol, kmx
shows:

- the definition selected by the current configuration and its evaluated value;
- the expansion peeled layer by layer: each nested macro's definition, the `#if`
  chain that selected it, its intermediate result, and the Kconfig decision
  behind each `CONFIG_` symbol;
- for a self-named macro such as `#define phys_to_virt phys_to_virt`, the C
  function or enum constant behind the name, with macros in the function body
  peeled the same way;
- when the answer differs across translation units, how the TUs of the current
  build split across variants.

The first line prints the conclusion: the evaluated value, or the expansion
simplified as far as C rules allow (see
[C expression rewrite rules](docs/architecture.md#c-expression-rewrite-rules)).
For a C function whose body is a single `return`, the conclusion is that return
expression in terms of the parameters, such as
`phys_to_virt(address) = (void *)((unsigned long)address + (unsigned long)page_offset_base)`
on x86. Every node in the tree below follows the same pattern (`call = result`),
followed by its definition, location, and selecting conditions. By default only
the active chain is shown; `--all` or `--candidates N` adds losing candidates
grouped by reason.

```
$ kmx ~/src/linux PAGE_SIZE
PAGE_SIZE = 4096 (0x1000, 4 KiB)  unsigned long

  tree     /home/me/src/linux
  context  6.12.112 @ 7aba70ab2e8d  x86_64  gcc 16.0.1
           virtual TU: <asm/page_types.h> (kbuild flags taken from linux/init/.main.o.cmd)
           predefined macros: queried from gcc
  TU  defined inside 1 source file(s), so the value depends on the TU

PAGE_SIZE = 4096 (0x1000, 4 KiB)
│ #define PAGE_SIZE (_AC(1,UL) << PAGE_SHIFT)
│                                           linux/arch/x86/include/asm/page_types.h:11
├─ _AC(1, UL) = 1
│  │ #define _AC(X,Y) __AC(X,Y)             linux/include/uapi/linux/const.h:21
│  │ ✓ #else  linux/include/uapi/linux/const.h:19
│  │   line 16: #ifdef __ASSEMBLY__ -> false (__ASSEMBLY__ undefined)
│  └─ __AC(1, UL) = 1
│       #define __AC(X,Y) (X##Y)            linux/include/uapi/linux/const.h:20
│       ✓ #else  linux/include/uapi/linux/const.h:19
│         line 16: #ifdef __ASSEMBLY__ -> false (__ASSEMBLY__ undefined)
└─ PAGE_SHIFT = 12 (0xc)
   │ #define PAGE_SHIFT CONFIG_PAGE_SHIFT   linux/arch/x86/include/asm/page_types.h:10
   └─ CONFIG_PAGE_SHIFT = 12 (0xc)
        #define CONFIG_PAGE_SHIFT 12        linux/include/generated/autoconf.h:24
        (.config:822 CONFIG_PAGE_SHIFT=12)
        ✓ Kconfig default 12 if PAGE_SIZE_4KB  [y: PAGE_SIZE_4KB=y]  linux/arch/Kconfig:1241

values across 3357 TUs of the current build: 3278 TUs get linux/arch/x86/include/asm/page_types.h:11 = 4096 (0x1000, 4 KiB); 1 other variant (--all)
```

kmx never modifies the kernel tree or the build directory. Its index and caches
live in a separate data directory.

## Documentation

- [Architecture](docs/architecture.md): C expression rewrite rules, how kmx
  works, source layout, DWARF types from the build, and index/data store details.
- [Verification and tests](docs/verification.md): accuracy measurements and the
  five oracle test suites.

## Requirements

- A Linux host, analyzing a kernel targeting x86_64, arm64, or riscv64.
- Rust 1.91 or newer to build.
- `git`, because the tree argument must be a kernel git work tree.
- A configured tree: `.config` in the tree, or in the Kbuild output directory
  passed with `-O`.

Optional, for exact answers:

- The compiler that builds the kernel (`gcc`, `gcc-N`, a cross
  `aarch64-linux-gnu-gcc`, or `clang`), matching the major version in `.config`
  or `include/generated/compile.h`. kmx runs it in preprocess-only mode to read
  predefined macros and `__has_attribute`/`__has_builtin` answers; without it,
  kmx uses built-in tables.
- A completed build (`vmlinux.a` or `built-in.a`/`built-in.o`, `modules.order`,
  and `.o.cmd` files). kmx then reads each file's real Kbuild flags, enumerates
  per-TU variants, and resolves `sizeof`/`offsetof` from DWARF. Without a
  build, kmx synthesizes `autoconf.h` from `.config` and uses representative
  flags. If a container build's `-isystem` directory does not exist on the host,
  kmx substitutes the local compiler's include directory
  (`-print-file-name=include`) and reports both paths.

## Installing

```sh
./install.sh
./install.sh --user
./install.sh --uninstall
```

`install.sh` builds kmx with Cargo and installs the binary and shell
completions. It is POSIX `sh` requiring only `cargo` and `install`, working the
same across Arch, Debian/Ubuntu, Fedora/RHEL, Void, and other distributions.
The default prefix is `/usr/local`; builds always run as your user, and
`install.sh` invokes `sudo` or `doas` only when copying into an unwritable
prefix. Pass `--user` to install under `~/.local` without root, `--prefix DIR`
or `--destdir DIR` for packaging, and `--no-build` to install an existing
`target/release/kmx`. `install.sh` refuses to run under `sudo`. `--uninstall`
removes installed files while keeping indexes in the data directory.

| Installed file | Purpose |
| --- | --- |
| `PREFIX/bin/kmx` | The program. |
| `PREFIX/share/bash-completion/completions/kmx` | bash completion, loaded by bash-completion. |
| `PREFIX/share/zsh/site-functions/_kmx` | zsh completion (`/usr/local/share/zsh/site-functions` is on zsh's default `fpath`). |
| `PREFIX/share/fish/vendor_completions.d/kmx.fish` | fish completion. |
| `PREFIX/share/doc/kmx/` | This README and the license. |

Reinstalling or upgrading kmx preserves existing indexes. The binary is
replaced via atomic rename so running queries finish undisturbed. Caches are
keyed by a hash of kmx's sources, and older index formats rebuild automatically
on next use.

## Building

```sh
cargo build --release
```

The binary is `target/release/kmx`.

## Usage

```
kmx <TREE> [OPTIONS] [COMMAND] [ARGS]...
kmx <TREE> <NAME>...                         same as: kmx <TREE> show <NAME>...
kmx ls | rm <ID|TREE>... | prune | inspect <ID|TREE>...
kmx --completions zsh|bash|fish
```

`TREE` comes first for every analysis command and must be the top level of a
Linux kernel git work tree (no subdirectories, non-git paths, or nested git
repos/submodules). kmx never guesses the tree from the current directory.
Management commands (`ls`, `rm`, `prune`, `inspect`, `name`) take no `TREE`; a
tree directory sharing one of those names is written as `./ls`.

`TREE` may also be a 16-hex-digit ID from `kmx ls` (or any unique prefix of at
least 4 hex digits), which uses the recorded build directory without `-O`. An
existing path takes precedence over an ID. kmx validates kernel trees by
content (top-level `Makefile`, `Kconfig`, `init/main.c`,
`include/linux/kconfig.h`, `scripts/Kbuild.include`, and
`scripts/kconfig/conf.c`), rejecting U-Boot, barebox, Zephyr, or partial copies.

```sh
kmx ~/src/linux PAGE_SIZE                     # tree with .config in place
kmx ~/src/linux -O ~/build/arm64 PAGE_SIZE    # out-of-tree build (make O=...)
kmx ~/src/linux PAGE_SIZE HZ THREAD_SIZE      # several names at once
kmx ~/src/linux FIX_APIC_BASE                 # enum constant
kmx ~/src/linux CONFIG_HZ                     # Kconfig symbol
kmx ~/src/linux expand 'ALIGN(13, 8)'
kmx ~/src/linux line mm/slub.c:1000
kmx ~/src/linux list 'SZ_*K' --resolve
kmx ~/src/linux grep -w PAGE_SIZE             # every definition, one line each, with status
kmx ~/src/linux uses CONFIG_PAGE_SHIFT        # definitions whose body uses a name
kmx ~/src/linux HZ --set HZ_250=y             # what-if override
kmx ls                                        # every indexed tree
kmx rm 2c2efcc13985                           # delete one index by ID prefix or tree path
```

### Commands

| Command | Purpose |
| --- | --- |
| `show NAME...` | Resolve macros, enum constants, or `CONFIG_` symbols (default command). |
| `expand TEXT` | Expand arbitrary text; defining headers are included automatically. |
| `line FILE:LINE` | Expand every macro on one source line in that file's context up to `LINE`. |
| `list [PATTERN] [--regex] [--resolve]` | List names matching a glob (or regex) with definition counts; `--resolve` adds active value and site. |
| `grep PATTERN [-w] [-g]` | Print every matching definition with status (`path:line: definition  [status]`). Regex by default; `-w` matches whole names, `-g` takes a glob. |
| `uses NAME` | Print definitions whose body references `NAME`, with status. |
| `dump [--format tsv\|json]` | Dump all macros active in a context (requires `--in` or `--include`). |
| `index` | Rebuild the tree's index from scratch and read DWARF types from the build. |
| `refresh` | Update the index incrementally (or rebuild on large or arch changes) and refresh DWARF types. |
| `ls` | List indexed trees with ID, name, kernel, commit, `.config` hash, content hash, arch, state, age, size, and path. |
| `rm ID\|TREE...` | Delete indexes by ID prefix or tree path. |
| `prune` | Delete indexes whose tree or build directory is gone, invalid, or incomplete. |
| `inspect ID\|TREE...` | Show full metadata and current state of each index. |
| `name ID\|TREE [NAME] [--clear]` | Print, set, or clear the name shown by `ls` and `inspect`. |

### Options

| Option | Meaning |
| --- | --- |
| `-O, --build-dir DIR` | Kbuild output directory (`O=`) holding `.config` and generated headers. |
| `--norefresh` | Refuse to update a stale index; report differences and exit 3 (alias `--no-refresh`). |
| `--cc SPEC` | Override compiler identity (e.g. `gcc-13.2`, `clang-19`). |
| `--set SYM=VAL` | What-if Kconfig override, re-evaluating Kconfig rules. Repeatable. |
| `--in FILE[:LINE]` | Preprocess as part of `FILE`, optionally up to `LINE`. |
| `--include HEADER` | Build a virtual TU including `HEADER`. Repeatable. |
| `--style tree\|steps\|report` | Output layout (`tree` is default). |
| `--depth N` | Limit expansion tree depth. |
| `--candidates N\|all\|none` | Show losing candidates, N per reason (`show`/`expand`/`line` default to active only; `grep`/`uses` default to 3). |
| `--all` | Show all candidates, all census variants, and full function bodies. |
| `--scope kernel\|all` | Search kernel proper for all architectures (default) or also `tools/`, `scripts/`, `Documentation/`, and `usr/`. |
| `-b, --brief` | Print only the cleaned-up conclusion line per name. |
| `--json` | JSON Lines output (one object per result, including `refined` and `layout` fields). |
| `--vimgrep` | Format `grep`, `uses`, and `list` as `path:line:column:text` for editor quickfix lists. |
| `--color auto\|always\|never` | Color control (`auto` colors terminals and honors `NO_COLOR`/`CLICOLOR_FORCE`). |
| `--pager` | Page terminal output through `$KMX_PAGER`, `$PAGER`, or `less -FRX`. |
| `--ascii` | Draw trees with ASCII instead of Unicode box-drawing characters. |
| `--no-census` | Skip enumerating per-TU variants of TU-dependent macros. |
| `--no-memo` | Bypass and skip writing memoized query results. |
| `-j, --threads N` | Worker threads (default: all cores). |
| `-q, --quiet` | Suppress progress notices on stderr. |
| `--completions zsh\|bash\|fish` | Print a Tab-completion script for that shell. |

### Output

`tree` peels the subject depth-first, wrapping C code longer than 80 columns
(or terminal width) in kernel style and truncating conclusions over 400
characters unless `--all` is given. `steps` lists rewrite steps in order;
`report` prints summary, dependency, and candidate sections.

Reports print the full path once on the `tree` line (and `build` for `-O`),
then prefix paths with the directory basename (`--vimgrep` keeps paths starting
with `TREE`; `--json` uses tree-relative paths). The context line separates the
kernel release from HEAD with Nerd Font glyph `U+F126` by default, or `@` with
`--ascii`. Output is monochrome when piped and uses the 16-color ANSI palette
on terminals. Integer values use LP64 C rules and print in decimal, hex, and
exact KiB/MiB/GiB/TiB multiples.

Candidate statuses: `active`, `what-if replaced`, `overridden`, `undefined
later`, `condition false`, `not reached`, `other context`, `shadowed`, `not
included`, `TU-local`, `other arch`, and `host/userspace` (with `--scope all`).

kmx never guesses: an unknown name, missing file/line/header, empty `expand`,
ineffective `--set`, or irrelevant option is an error on stderr with nothing
on stdout. A name present in the tree but disabled by `.config` is not an
error; kmx reports it as undefined and lists why each candidate lost.

## Tab completion

`install.sh` installs completions for bash, zsh, and fish; `kmx --completions
SHELL` prints the same scripts for manual installation:

```sh
kmx --completions zsh  > ~/.zfunc/_kmx
kmx --completions bash > ~/.local/share/bash-completion/completions/kmx
kmx --completions fish > ~/.config/fish/completions/kmx.fish
```

For zsh, add `~/.zfunc` to `fpath` before `compinit` (`fpath=(~/.zfunc
$fpath)`). Completion covers tree directories, management commands, index IDs,
options and values, macro/enum/`CONFIG_` names, `--set SYMBOL=` values,
tree-relative paths, and headers, reading from the existing index in a few
milliseconds without re-verifying the tree.

## Exit status

| Status | Meaning |
| --- | --- |
| 0 | Success. |
| 1 | Name not found, or no name matched a `list` pattern. |
| 2 | Invalid input, usage error, or unusable `TREE` (not a kernel git work tree, nested repos, no `.config`, or unsupported arch). |
| 3 | `--norefresh` was passed and the tree differs from its index. |
| 4 | Any other failure. |

## Environment

| Variable | Effect |
| --- | --- |
| `KMX_HOME` | Data directory. |
| `XDG_DATA_HOME` | Parent of the default data directory. |
| `KMX_PAGER`, `PAGER` | Pager for `--pager`. |
| `NO_COLOR`, `CLICOLOR_FORCE` | Color control for `--color auto`. |
| `KMX_TIMING` | Print phase timings to stderr. |
| `KMX_SCAN=scalar` | Disable the AVX2 directive scanner. |

## Limitations

- Only 64-bit x86_64, arm64, and riscv64 kernels are supported.
- kmx operates at the directive level; C types come from build DWARF, so an
  unbuilt or edited tree leaves `sizeof` and `offsetof` unresolved.
- `__COUNTER__`, `__LINE__`, and `__FILE__` stay symbolic in analysis output.
- The census splits variants by `MODULE` only; other per-object symbols such as
  `KBUILD_MODNAME` mark a macro TU-dependent without per-object enumeration.
- Without a completed build, kmx cannot enumerate TUs, and generated headers
  other than `autoconf.h` and `asm-generic` wrappers are absent.
- Every `lib.a` member counts as linked, so on kernels without `vmlinux.a` (or
  with `MODULES` off) the census may include a few unreferenced `lib.a` TUs.
- Replacing a container build's compiler headers with the host compiler's may
  differ in compiler version (kernels from 5.15 onward no longer include them).
- Self-named macros follow only explicit C function definitions in the context
  (not macro-generated or K&R definitions). Enum constants participate in
  values when DWARF holds their enum or when reached via a self-named macro.

## License

kmx is released under the BSD Zero Clause License (0BSD); see `LICENSE`. The
crates it depends on are distributed under their own permissive licenses (MIT,
Apache-2.0, Unlicense, BSL-1.0, and Unicode-3.0).
