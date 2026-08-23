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
Adopt them without clobbering existing files:

```bash
copier copy --defaults --overwrite=false gh:42WASD/template-docs-project .
git status   # review: adds .copier-answers.yml + missing template files only
git commit
```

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
