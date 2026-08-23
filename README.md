# <YOUR_PROJECT> Docs Template

A ready-made GitHub **template repository** for any project that wants
MkDocs + Material documentation built on a **Single-Source-of-Truth (SSOT)**
reading-order manifest, guarded by a deterministic verification toolkit that
runs in CI.

> **Use this template** → GitHub → **"Use this template"** → creates a new repo
> with everything pre-wired. Then replace the `<YOUR_*>` placeholders and add
> your content.

## Why this exists

Docs that rely on hand-written numbering and manual checks drift and break
*silently*: two pages both claiming "Phase 3", a broken link, an orphaned page,
or generator output that no longer matches the committed files. This template
solves that by making **every number derived** from a single manifest and
turning every failure mode into an **automated CI failure**.

## What you get

| Piece | Purpose |
|---|---|
| `mkdocs.yml` | MkDocs + Material config, with a `validation:` block so `--strict` catches broken links/anchors/orphans |
| `docs/reference-design/_sequence.yaml` | **SSOT** — the only place reading order is defined |
| `scripts/docs/` | Generators + a one-command `verify.sh` pipeline |
| `projects/` | `uv` Python env with the test suite |
| `.github/workflows/docs.yml` | Runs the whole toolkit, then deploys to GitHub Pages |

## Quick start

```bash
# 1. Rename your project in the placeholders:
#    - mkdocs.yml:  <YOUR_ORG>, <YOUR_PROJECT>, <YOUR_NAME>
#    - projects/pyproject.toml: name / description
#    - docs/index.md + README: headings

# 2. Install deps
cd projects && uv sync

# 3. Run the one-command toolkit (validate -> tests -> strict build)
bash scripts/docs/verify.sh
```

## The SSOT manifest

`docs/reference-design/_sequence.yaml` is the single source of truth. All
numerals (I, II, III…) and phase numbers (1, 2, 3…) are **derived from list
position** — never stored in page files. To insert/remove/reorder, edit that
one file and re-run `bash scripts/docs/verify.sh`.

## Read the technique

`scripts/docs/README.md` — the full technique, the 4 verification layers, and
how to add new checks.

## Layout

```
mkdocs.yml                      # config + validation block
docs/
  index.md
  reference-design/
    _sequence.yaml              # SSOT manifest
    <part>/<section>/index.md   # content pages
  implementation/
    progress.yaml               # status per phase
    index.md                    # generated progress page
scripts/docs/
  docs_manifest.py              # loader + structural validation
  docs-generate-nav.py          # nav generator
  docs-generate-implementation.py
  verify.sh                     # one-command pipeline
  README.md                     # the technique guide
projects/
  pyproject.toml                # uv + pytest
  tests/                        # golden + parity tests
.github/workflows/              # CI: verify + deploy pages
```