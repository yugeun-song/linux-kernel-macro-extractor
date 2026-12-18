# linux-kernel-macro-extractor

kmx, a config-aware explorer for Linux kernel macros, written in Rust.
For a macro, an enum constant or a `CONFIG_` symbol, it shows the
definition that the current configuration selects, its value and its
expansion layer by layer.

- `docs/architecture.md` explains each stage ("How it works") and includes a
  "Source layout" table mapping modules under `src/` to the stages.
  `docs/verification.md` describes every test.
- Build with `cargo build --release` and test with `cargo test`; both
  commands are in `README.md`. Building needs Rust 1.91 or newer
  (`rust-version` in `Cargo.toml`). The command-line tests need `git`.
- The oracle tests in `tests/` compare kmx with the compiler, Kconfig,
  `pahole` or gdb. Each runs only when its environment variable is set,
  and most need a real kernel tree (`docs/verification.md`, "Tests").
- kmx never modifies the kernel tree or the build directory. Its index
  and caches live in a separate data directory (`docs/architecture.md`, "Index
  and data store"). A change must keep both properties.
- Keep every Rust source in rustfmt's default style (`cargo fmt`); the
  repository has no rustfmt configuration file.
