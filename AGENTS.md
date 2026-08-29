# Agent Instructions — template-docs-project

This repository is a **Copier + GitHub template**. It is not a normal docs
project: it is the *factory* that generates MkDocs projects. The actual
scaffolding that downstream projects receive lives in `template/`. The repo
root holds only the Copier config, this guide, and the template's own CI.

## The two distinct things in this repo

| Path | What it is |
|---|---|
| `copier.yaml` | Copier questions + `_subdirectory: template` |
| `template/` | the scaffolding **copied downstream** (mkdocs, docs, toolkit, CI) |
| `.github/workflows/validate.yml` | CI that proves the template renders & verifies |
| `README.md` | the template admin guide (create / update / adopt) |

When editing the template, you are editing `template/**`. When you want to
verify the template, use the template's CI pattern (below), NOT the downstream
`verify.sh` directly on this repo — this repo has no `mkdocs.yml` at root.

## How a project gets the template

- **New project:** `copier copy gh:42WASD/template-docs-project ./my-project`
  (NOT `copier create` — that subcommand does not exist).
- **Update an existing generated project:** `copier update .` (reads
  `.copier-answers.yml`).
- **Adopt a pre-existing repo:** `copier copy --defaults
  gh:42WASD/template-docs-project .`, answering each `Overwrite? [yes/no]`
  prompt (no = keep existing file, yes = import template's version).
- **Never hand-write `.copier-answers.yml`.** The official Copier docs call
  it an unsupported way to update; it tricks Copier into treating the project
  as freshly generated and can clobber files on the next update.

## Editing the template — rules

- **`.jinja` files** under `template/` are rendered with Jinja2 + the answers
  (`project_name`, `project_slug`, `org`, `author`). Use those variables; don't
  hardcode the demo values.
- Everything else under `template/` is copied verbatim.
- Add shared content/scripts to `template/` so every downstream project
  inherits them. Prefer a subfolder that matches the existing convention
  (`template/scripts/docs/`, `template/projects/tests/`).
- **Keep the toolkit lean.** `template/mkdocs.yml.jinja` ships only `search`,
  `minify`, `git-revision-date-localized`. Extra plugins propagate to every
  downstream project and enlarge the verification surface — add them
  per-project instead.

## Validating a template change

The CI workflow `.github/workflows/validate.yml` proves the template end-to-end:

1. Renders `template/` to a scratch dir (via `copier copy`).
2. `git init` + `uv sync`.
3. **Regenerates** nav + implementation and commits (the golden test needs a
   clean diff baseline).
4. Runs `bash scripts/docs/verify.sh` (validate -> pytest -> strict build).

If you changed a generator, `.jinja`, or the manifest inside `template/`, the
generated files in the *rendered* project must be regenerated before `verify`
or the golden test fails. Locally you can replicate:

```bash
tmp=$(mktemp -d)
copier copy --defaults gh:42WASD/template-docs-project "$tmp"
cd "$tmp/projects" && uv sync
cd "$tmp" && bash scripts/docs/verify.sh
```

### Validating doc-impact changes specifically

The doc-impact toolkit lives under
`template/scripts/docs/doc-impact/` + `template/projects/tests/
test_doc_impact.py`. When changing it:

1. Render + sync (as above). The placeholder `live-expectations.yaml`
   entries must parse and generate tests (4 examples covering
   service/command/file/kubectl probe types).
2. Run the battery in the render — non-network entries must pass or skip;
   `pytest -m quick` must collect.
3. Run `bash scripts/docs/verify.sh` in the render (golden must stay green —
   the doc-impact tests are additive to the SSOT suite, never mutating it).
4. Note: `doc-index.py` builds `doc-index.db` on demand — do NOT commit a
   pre-built db into `template/`; each downstream project's hook maintains
   its own.

## Editing the template repo itself

- When adding files, follow the repo-layout rule: put shared scaffolding under
  `template/`, tooling under `template/scripts/`, tests under
  `template/projects/tests/`, CI under `template/.github/workflows/`.
- Don't commit stray artifacts (`.venv/`, `__pycache__/`, `.pytest_cache/`,
  `site/`) — they are gitignored. Keep the template working tree clean.

## Elevated privileges (sudo)

When a task needs root/sudo (e.g. installing a system-wide toolchain, apt
packages, writing to `/usr/lib`, `/usr/local`, `/var`, etc.):

1. **Always run the `sudo` command directly** and prompt the user to enter the
   password interactively in the terminal.
2. **NEVER work around missing sudo** — no "pending", no alternative approach
   (e.g. installing to `~/.<tool>` to avoid sudo), no skipping. Ask for sudo,
   let the user authenticate, and continue.
3. Run **one sudo command at a time**, wait for it to complete, then continue.
4. Secrets never pass through the model: the password is typed straight into
   the terminal by the user.

Rule of thumb: elevated work always goes through sudo; the user authenticates
interactively.

## Read the technique

`template/scripts/docs/README.md` explains the SSOT manifest and the 4-layer
verification pipeline that downstream projects inherit. Understand it before
modifying the generators or toolkit.