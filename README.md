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
copier copy gh:42WASD/template-docs-project ./my-project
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
Copier supports applying a template **over a preexisting project** directly
(`copier copy <template> .`). It will report every template file that collides
with an existing file and ask whether to overwrite it — answer **`no`** to keep
your richer, project-specific content, **`yes`** to import the template's
version. New template files not already present are created automatically.

```bash
# run from the repo you want to adopt (must be a clean git worktree)
copier copy --defaults gh:42WASD/template-docs-project .
#   "conflict  <file> ? Overwrite <file>? [yes/no]"
#     -> no  = keep your existing file (project-specific content)
#     -> yes = import the template's version (shared toolkit files)
git status          # review every change
git commit
```

> **Do NOT hand-write a `.copier-answers.yml`.** The official docs explicitly
> warn: *"Never change the answers file manually. This will trick Copier,
> making it believe that those modified answers produced the current
> subproject... This is an unsupported way to update."* A hand-rolled answers
> file with no generation history makes `copier update` treat the template as a
> fresh copy and **overwrite** your files. Adoption must go through `copier
> copy` so Copier records real answers.

> **Note:** `copier copy --defaults --overwrite=false` does **not** work — Copier
> treats `--overwrite` as a bare flag, so `--overwrite=false` merely prints help
> and exits without copying anything. Answer the per-file prompts instead.

After adoption, `copier update` (only after a real `copier copy` established
the answers file) applies 3-way merges safely.

## Template development

```bash
tmp=$(mktemp -d)
copier copy --defaults gh:42WASD/template-docs-project "$tmp"
cd "$tmp/projects" && uv sync
cd "$tmp" && bash scripts/docs/verify.sh
```

## The doc-impact toolkit (doc-vs-reality)

Beyond build-time validation, the template ships a runtime defense for
projects that document **live infrastructure**: docs drift when commands
change the world they describe.

- `template/scripts/docs/doc-impact/impact_search.py` — "smart diff":
  describe a change in free text, get back the docs to review. Hybrid
  FTS5-BM25 + fuzzy retrieval over a **committed SQLite index**
  (`doc-index.db`), so clones get the index free and it self-updates via a
  post-commit hook (`setup-git-hooks.sh`, once per clone).
- `template/scripts/docs/doc-impact/live-expectations.yaml` +
  `template/projects/tests/test_doc_impact.py` — declarative live-state
  claims (pytest + testinfra). `pytest -m quick` = fast host-only battery;
  full run adds network targets. Ships with placeholder entries
  demonstrating all 8 probe types — downstream projects edit the YAML, not
  code.

Validation rule for changing these: render the template to a temp dir,
`uv sync`, run the battery, and ensure `verify.sh` still passes.

## Layout

```
copier.yaml             # Copier questions + _subdirectory: template
template/               # the scaffolding copied downstream
  mkdocs.yml.jinja
  docs/…
  projects/…            # uv + pytest verification suite
  scripts/docs/…        # toolkit + verify.sh + doc-impact/
  .github/workflows/…   # CI
```
