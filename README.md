# KilnVM PR Browser Sandbox Action

Zero-config GitHub Action (`kilnvm/pr-sandbox-action@v1`) that validates an optional `kiln.yaml` manifest and posts a sticky **"Try in Browser"** sandbox link + live SVG badge on every pull request - requiring **no API keys or paid secrets**.

## Quickstart (Zero Config)

Add `.github/workflows/kilnvm-pr-sandbox.yml` to any repository:

```yaml
name: Browser Sandbox Preview

on:
  pull_request:

permissions:
  contents: read
  pull-requests: write

jobs:
  sandbox-preview:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: kilnvm/pr-sandbox-action@v1
```

On every PR, contributors get a sticky comment linking straight to `https://kilnvm.dev/gh/<owner>/<repo>` alongside an embeddable README badge (`https://kilnvm.dev/badge/gh/<owner>/<repo>.svg`).

## Optional Inputs

| Input | Default | Description |
| :--- | :--- | :--- |
| `lab-slug` | `""` | Link to an existing `kilnvm.dev/lab/<slug>` lab instead of `/gh/<owner>/<repo>` |
| `kiln-yaml` | `""` | Validate a local `kiln.yaml` manifest in CI and derive `slug` automatically |
| `comment-on-pr` | `"true"` | Post or update a sticky PR comment (`pull_request` events) |
| `github-token` | `${{ github.token }}` | Token used for PR comments |
| `base-url` | `"https://kilnvm.dev"` | KilnVM public web origin used when building sandbox and badge URLs |

## Outputs

- `lab-url`: Resolved interactive browser sandbox URL
- `badge-markdown`: Copy-paste Markdown badge snippet

## Looking for Automated Release Sync?

If you already have a KilnVM Project ID and want CI to push updated `kiln.yaml` steps or rebuild custom container images on every tag release, see [`kilnvm/sync-action`](https://github.com/kilnvm/sync-action).
