# zig-template

Zig project template with agentic-first tooling, a locked mise toolchain, and CI.

**[SETUP.md](SETUP.md)** — step-by-step instructions to create a new project from this template.

## Features

- **Zig** (stable) and every other tool pinned in `mise.toml`, with per-platform checksums in `mise.lock`, via [mise](https://mise.jdx.dev)
- **ziglint** static analysis
- **Autodoc** HTML documentation (`zig build docs`)
- **lefthook** git hooks (format, lint, test)
- **GitHub Actions** CI (test, format, docs, lint)
- **Weekly update job** that moves the pins to the latest releases, runs every check, commits to `main`, and starts CI there
- **CLAUDE.md** + **AGENTS.md** for AI-assisted development

## Requirements

- [mise](https://mise.jdx.dev/getting-started.html), [activated in your shell](https://mise.jdx.dev/getting-started.html#activate-mise) so that `zig`, `ziglint` and `lefthook` are on `PATH`
- Or [direnv](https://direnv.net) in place of activation: run `direnv allow` once and `.envrc` loads the toolchain

Without either, prefix every command with `mise exec --`, including `git commit` and `git push`: the git hooks run `zig` and `ziglint`.

## Quick Start

```bash
mise trust              # let mise read this project's mise.toml
mise install --locked   # install the pinned tools
lefthook install        # set up git hooks
zig build               # build the executable
zig build run           # run the executable
zig build test          # run all tests
zig build docs          # generate documentation in zig-out/docs/
zig build fmt           # check formatting
ziglint                 # run linter
```

ziglint has no build for Intel Macs. mise skips it there, so the lint step of the git hooks fails; CI still lints.

The documentation loads WebAssembly, so serve `zig-out/docs/` over HTTP instead of opening `index.html` from disk, for example with `python3 -m http.server -d zig-out/docs`.

## Project Structure

```
src/
  root.zig         # Library public API
  main.zig         # Executable entry point
build.zig          # Build script
build.zig.zon      # Package manifest
.ziglint.zon       # Linter config
lefthook.yml       # Git hooks
mise.toml          # Toolchain pins
mise.lock          # Locked tool URLs and checksums
CLAUDE.md          # AI agent instructions
AGENTS.md          # -> CLAUDE.md (symlink)
SETUP.md           # Template setup guide (delete after use)
```

## License

MIT
