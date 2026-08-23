# <YOUR_PROJECT> Docs

Welcome to the documentation for **<YOUR_PROJECT>**.

This site is built on a **Single-Source-of-Truth (SSOT)** reading-order manifest.
Read `scripts/docs/README.md` to understand the technique before adding content.

## Reference Design

See the Reference Design section (auto-generated nav) for the ordered parts and
phases. Only **actionable** phases (marked `tracked: true` in the manifest)
appear on the Implementation progress page.

## Quick start (template)

```bash
# 1. Set your project values
#    - mkdocs.yml:  <YOUR_ORG>, <YOUR_PROJECT>, <YOUR_NAME>
#    - projects/pyproject.toml: project name/description

# 2. Install deps
cd projects && uv sync

# 3. Validate + build
bash ../scripts/docs/verify.sh
```

## Implementation progress

See the Implementation page for live build progress (generated from
`docs/implementation/progress.yaml`).