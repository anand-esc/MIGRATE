# Legacy Python Equivalence Converter

`legacy-pyconvert` migrates Python 2 source to Python 3 and checks that the
converted functions preserve behavior. It classifies each function, applies a
template or LLM-assisted conversion when appropriate, runs the original and
converted code in isolated Python 2.7 and Python 3.12 Docker sandboxes, and
writes a per-function report.

## What it guarantees

- Every discovered function appears in the final report.
- A function is marked **pass** only when the critic approves the conversion
  and the sandbox verifier returns `exact_match`.
- Clear behavioral mismatches and failed or unsupported conversions are
  reported as **fail**.
- Ambiguous verifier results and critic concerns remain **needs review**,
  even when the workflow itself is allowed to continue.
- Unsupported functions and conversion failures are not sent to the verifier.

## Use as a GitHub Action

```yaml
name: Migrate Python 2

on:
  workflow_dispatch:
  push:
    branches: [main]

jobs:
  migrate:
    runs-on: ubuntu-latest
    permissions:
      contents: write
      pull-requests: write
    steps:
      - uses: actions/checkout@v4

      - uses: anand-esc/MIGRATE@main
        with:
          target-path: legacy
          fail-on-mismatch: "true"
          auto-commit: "true"
```

The action installs the package, pulls the `python:2.7-slim` and
`python:3.12-slim` sandbox images, runs the complete pipeline, publishes a
GitHub job summary, uploads reports and converted files, and optionally
commits files under `migrated/`. On pull requests it also posts or updates a
summary comment. Grant `pull-requests: write` if that comment is required.

### Action inputs

| Input | Required | Default | Description |
|---|---:|---:|---|
| `target-path` | yes | — | Python 2 file or directory to migrate. |
| `fail-on-mismatch` | no | `true` | Exit non-zero when any function fails conversion or has a clear mismatch. Set to `false` for reporting without blocking. |
| `auto-commit` | no | `true` | Commit generated files under `migrated/`. |

### Action outputs

- `pass-count`: Functions with an exact behavioral match.
- `fail-count`: Functions with a failed conversion or clear mismatch.
- `needs-review-count`: Functions with an ambiguous result or critic concern.

## Run locally

Install the package and run the converter against a file or directory:

```bash
python -m pip install -e .
legacy-pyconvert convert legacy --out build --no-fail-on-mismatch
```

The converter discovers `*.py` files recursively, writes the detailed report
to `build/summary.json`, and writes converted files to `migrated/`.

Useful commands:

```bash
# Reprint an existing report and apply the failure gate
legacy-pyconvert verify --out build --fail-on-mismatch

# Emit a text report or GitHub Actions job-summary markdown
legacy-pyconvert report --out build
legacy-pyconvert report --out build --format github
```

The verifier requires Docker and uses the sandbox images
`python:2.7-slim` and `python:3.12-slim`. The converter reports which
classifier, converter, and verifier backends are active; local fallback
stubs are used when optional agent implementations are not installed.

## Statuses and artifacts

`build/summary.json` contains counts plus an entry for every classified
function, including its classification, critic verdict, verifier verdict,
status, and diagnostic detail. The pipeline uses these statuses:

| Status | Meaning |
|---|---|
| `pass` | Critic approved and sandbox returned `exact_match`. |
| `needs_review` | Sandbox was ambiguous or the critic raised a concern. |
| `fail` | Conversion failed, the function is unsupported, or behavior mismatched. |

The GitHub Action uploads `build/` as `test-summaries` and `migrated/` as
`converted-python3-files`.
