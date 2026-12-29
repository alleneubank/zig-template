# zig-template

Zig project template with agentic-first tooling.

## Quick Reference

- **Install tools:** `mise trust && mise install --locked` (then activate mise or run `direnv allow`; otherwise prefix commands, `git commit` and `git push` included, with `mise exec --`)
- **Install git hooks:** `lefthook install`
- **Build:** `zig build`
- **Run:** `zig build run`
- **Test:** `zig build test`
- **Format check:** `zig build fmt`
- **Lint:** `ziglint`
- **Generate docs:** `zig build docs` (output in `zig-out/docs/`)
- **All checks:** `zig build test && zig build fmt && zig build docs && ziglint`

## Project Layout

```
src/root.zig     # Library entry point (public API for consumers)
src/main.zig     # Executable entry point (imports library)
build.zig        # Build script (test, docs, fmt, run steps)
build.zig.zon    # Package manifest (name, version, deps)
.ziglint.zon     # Linter configuration
lefthook.yml     # Git hooks
mise.toml        # Toolchain pins (Zig, ziglint, lefthook, jq, ripgrep)
mise.lock        # Locked tool URLs and checksums (`mise lock`)
```

## Build Steps

| Command | Description |
|---------|-------------|
| `zig build` | Build the executable |
| `zig build run` | Run the executable |
| `zig build run -- args` | Run with arguments |
| `zig build test` | Run all unit tests |
| `zig build docs` | Generate autodoc HTML |
| `zig build fmt` | Check source formatting |

## Tooling

- **mise** — toolchain manager; `mise.toml` pins exact versions, `mise.lock` pins per-platform checksums for linux-x64, linux-arm64, macos-x64, macos-arm64
- **Zig** — latest stable; `.minimum_zig_version` in `build.zig.zon` is the oldest release the code supports, not the pin
- **ziglint** — static analysis (prebuilt GitHub release; none for Intel Macs, where mise skips it)
- **lefthook** — git hooks; pre-commit formats and re-stages the staged `.zig` files, then lints and tests; pre-push runs the fmt, lint and test checks
- **zig fmt** — canonical formatter (built into zig)
- **Weekly update job** — `.github/workflows/update-deps.yml` runs `mise upgrade --bump`, then all checks, and commits the new pins to `main` and starts CI there

## Conventions

- Tests live alongside code in `test` blocks within `.zig` files
- Library public API is in `src/root.zig`; internal modules are separate `.zig` files imported with `@import`
- Use `std.log.scoped` for namespaced logging
- Pass allocators explicitly — never use global state for allocation
- Define explicit error sets — avoid `anyerror`
- Prefer `const` over `var`; prefer slices over raw pointers

## Template Usage

See [SETUP.md](SETUP.md) for step-by-step instructions to create a new project from this template. Delete `SETUP.md` after cutover.
