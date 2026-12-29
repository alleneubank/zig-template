# Template Setup

How to create a new project from this template. Delete this file when done.

## 1. Create your repo

**GitHub UI:** Click **"Use this template"** > **"Create a new repository"**, then clone it.

**CLI:**
```bash
gh repo create my-project --template alleneubank/zig-template --public --clone
cd my-project
```

## 2. Install the toolchain

Install mise and activate it, or use direnv, as in [README.md](README.md#requirements). Then:

```bash
mise trust
mise install --locked
direnv allow       # only with direnv
lefthook install   # set up git hooks
```

## 3. Rename the project

The template uses `zig-template` for the executable and `zig_template` for the Zig module and package. Replace both with your own names: hyphens for the executable, underscores for the module.

Example: renaming to `my-tool` / `my_tool`:

```bash
perl -pi -e 's/zig-template/my-tool/g; s/zig_template/my_tool/g' build.zig build.zig.zon src/*.zig
```

Renaming invalidates `.fingerprint` in `build.zig.zon`. Run `zig build`; it fails with
`invalid fingerprint ... use this value: 0x...`. Paste that value into
`.fingerprint`.

## 4. Verify

```bash
zig build test && zig build fmt && zig build docs && ziglint   # should print nothing
zig build run                                                  # should print the name and version
```

## 5. Update documentation

- **README.md** — rewrite to describe your project (remove template features list)
- **CLAUDE.md** — update project name, description, and conventions as your project evolves; remove its Template Usage section
- **LICENSE** — verify copyright holder and year

## 6. Delete this file

```bash
rm SETUP.md
git add -A && git commit -m "init: set up project from zig-template"
```

## What to keep

- `AGENTS.md` symlink — some AI tools look for this instead of `CLAUDE.md`
- `.ziglint.zon` — linter config, customize rules as needed
- `lefthook.yml` — git hooks for fmt/lint/test
- `.github/workflows/ci.yml` — CI pipeline
- `.github/workflows/update-deps.yml` — weekly toolchain update. It pushes to `main`, then starts CI on that commit; it fails if a branch rule blocks the push. When a new release breaks a check, the job fails and leaves `main` as it was; move the pins by hand with `mise upgrade --bump` and fix the code. It does not update the GitHub Actions pinned in the workflows.
