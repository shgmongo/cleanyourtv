# Security scanning

This repo's Python runs on a laptop, not on the TV, and it opens the TV's shell — so two scans keep a bad
copy-and-paste from leaking a secret and catch Python issues early. They live in `.github/workflows/security.yml`
and run on every push to `main` and on every pull request. They are not in the `requirements.txt` the TV tools
need; they are a build step, installed fresh in the workflow.

## What runs

- **Secret scan (gitleaks).** Looks for secrets — keys, tokens, credentials, ADB keys — in what is pushed, on
  push and pull request. It is network, so it can only see what is in the history.
- **Python scan (ruff + bandit).** The binding gate.

  - `ruff check tools/ --select F` — pyflakes: missing or unused imports, undefined names.
  - `bandit -r tools/ --severity-level high` — only High findings: weak hashes, SQL injection, subprocess
    calls that run untrusted input.

## How to run the local scan

The local scan is the binding gate, because it scans the whole tree — including a developer's own files that
gitleaks never sees. Keep it green.

```bash
python3 -m venv .venv && .venv/bin/pip install ruff bandit
.venv/bin/ruff check tools/ --select F
.venv/bin/bandit -r tools/ --severity-level high
```

`ruff` and `bandit` are a build step, not a project dependency, so they are not in `tools/requirements.txt`. The
`tools/venv` from the quick start already has what the TV tools need; this installs the scanners alongside it.

## Why these flags

The flags are the config the maintainer agreed to. `--select F` is ruff's correctness set; `--severity-level
high` is bandit reporting only what High needs, nothing that trips on old code. If a real finding is added
below that bar, the scan stays green and the finding has to be fixed by hand. The config lives in
`.github/workflows/security.yml` — change it there, and mention it to the maintainer.
