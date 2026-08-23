# template-docs-project

A Copier + GitHub template for MkDocs documentation built with a
**Single-Source-of-Truth (SSOT)** reading-order manifest, guarded by a
deterministic verification toolkit that runs in CI.

**This repo is the template itself.** The actual scaffolding copied downstream
lives in [`template/`](template/) (`_subdirectory` in
[`copier.yaml`](copier.yaml)). The repo root holds only the Copier config +
this guide. CI validates the template end-to-end (render → sync → verify) on
every change.

## Create a NEW project

**Option A — "Use this template"** (simplest; no Copier answers, so it can't
later `copier update`):

1. Click **Use this template** → your new repo.
2. Replace placeholders, add content, run `scripts/docs/verify.sh`.

**Option B — Copier (recommended)** — records answers so future updates work:

```bash
uv tool install copier
copier create gh:42WASD/template-docs-project ./my-project
cd my-project/projects && uv sync
```

## Update an existing project

```bash
copier update --yes .
```

Copier reads `.copier-answers.yml` (records the exact template commit) and
does a **3-way merge** — bringing in template improvements without overwriting
your docs's own edits. **This is on-demand, not automatic.**

## Adopt an existing repo (e.g. `ubuntu-server-iac`)

Repos created before Copier (or via "Use this template") have no answers file.
Adopt them without clobbering existing files by adding just the **handshake**
answers file, then commit it. This makes `copier update` work with your
existing layout and never touches your files:

```bash
# run from the repo you want to adopt (must be a clean git worktree)
cat > .copier-answers.yml <<'EOF'
# Changes here will be overwritten by Copier; NEVER EDIT MANUALLY
_commit: <TEMPLATE_COMMIT_SHA>     # e.g. c829363 — run: gh repo view 42WASD/template-docs-project --json pushedAt (or use HEAD)
_src_path: gh:42WASD/template-docs-project
project_name: <your repo name>
project_slug: <your repo slug>
org: 42WASD
author: <your github handle>
EOF
git add .copier-answers.yml && git commit -m "adopt copier template"
```

> **Note:** `copier copy --defaults --overwrite=false` does **not** work — Copier
> treats `--overwrite` as a bare flag, so `--overwrite=false` merely prints help
> and exits without copying anything. The handshake-file method above is the
> reliable non-destructive adoption.

After that, `copier update` works normally.

## Template development

```bash
tmp=$(mktemp -d)
copier copy --defaults gh:42WASD/template-docs-project "$tmp"
cd "$tmp/projects" && uv sync
cd "$tmp" && bash scripts/docs/verify.sh
```

## Layout

```
copier.yaml             # Copier questions + _subdirectory: template
template/               # the scaffolding copied downstream
  mkdocs.yml.jinja
  docs/…
  projects/…            # uv + pytest verification suite
  scripts/docs/…        # toolkit + verify.sh
  .github/workflows/…   # CI
```
