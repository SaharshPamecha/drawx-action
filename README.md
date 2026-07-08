# DrawX — Architecture Diagram Sync

A GitHub Action that regenerates your repository's architecture diagram with [DrawX](https://getdrawx.com) on every push, so your documentation never drifts from your code.

## What it does

1. **Analyzes your repo** — DrawX's AI reads your codebase and generates an architecture diagram.
2. **Writes diagram files** — `.drawx/architecture.drawio` (editable in any draw.io editor) + `.drawx/ARCHITECTURE.md` (human-readable summary).
3. **Commits or PRs** — your choice. Either pushes directly to the branch, or opens a pull request for review.

Every push regenerates. The diagram stays in sync as your code evolves.

## Setup (2 minutes)

### 1. Get a DrawX API key

Go to [app.getdrawx.com/profile#api-keys](https://app.getdrawx.com/profile#api-keys) and create an API key (requires a Pro or Teams plan).

### 2. Add the key as a repository secret

`Settings → Secrets and variables → Actions → New repository secret → Name: DRAWX_API_KEY`

### 3. Add the workflow

Create `.github/workflows/drawx-sync.yml` in your repository:

```yaml
name: "DrawX: Architecture Diagram Sync"

on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: write
  pull-requests: write

jobs:
  drawx-sync:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - uses: SaharshPamecha/drawx-action@v1
        with:
          api_key: ${{ secrets.DRAWX_API_KEY }}
```

That's it. Push to `main` and your architecture diagram updates automatically.

## Inputs

| Input | Default | Description |
|-------|---------|-------------|
| `api_key` | (required) | Your DrawX API key. Use `${{ secrets.DRAWX_API_KEY }}`. |
| `mode` | `commit` | `commit` = push directly to the branch. `pr` = open/update a pull request. |
| `diagram_type` | `auto` | `auto`, `architecture`, `sequence`, `erd`, `infra`, `dependency`, `cicd`, `network`, `class` |
| `generation_mode` | `pro` | AI quality tier: `flash` (fastest), `pro` (balanced), `ultra` (highest quality). |
| `output_dir` | `.drawx` | Where diagram files are written relative to repo root. |
| `github_token` | `${{ github.token }}` | Used to read the repo (for private repos) and to commit/PR. |
| `repo_url` | current repo | Override to analyze a different repository. |
| `api_base` | `https://app.getdrawx.com` | Override only for self-hosted DrawX instances. |

## Outputs

| Output | Description |
|--------|-------------|
| `diagram_path` | Path to the generated `.drawio` file. |
| `changed` | `"true"` if the diagram was updated, `"false"` if unchanged. |

## Private repositories

For private repos, the default `GITHUB_TOKEN` already has read access. If you need to analyze a *different* private repo (not the one running the Action), pass a Personal Access Token:

```yaml
- uses: SaharshPamecha/drawx-action@v1
  with:
    api_key: ${{ secrets.DRAWX_API_KEY }}
    github_token: ${{ secrets.MY_PAT_WITH_REPO_SCOPE }}
    repo_url: https://github.com/my-org/private-repo
```

## Example output

After running, you'll find:

```
.drawx/
├── architecture.drawio    ← editable diagram (open with draw.io, DrawX, or VS Code)
└── ARCHITECTURE.md        ← human-readable architecture summary
```

The `.drawio` file renders as an SVG preview in GitHub's file viewer. The markdown sidecar gives your team a quick-reference summary.

## Pricing

This Action uses the DrawX public API. Each run counts as one API call against your plan's included quota. Pricing: [getdrawx.com/pricing](https://getdrawx.com/pricing).

## Support

- [DrawX API docs](https://app.getdrawx.com/api-docs)
- [Email](mailto:saharshpamecha5@gmail.com)
- Issues on this repo

---

Built by [DrawX](https://getdrawx.com) — diagrams that stay true to your code.
