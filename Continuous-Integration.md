# Continuous Integration

Two GitHub Actions workflows, both on `ubuntu-latest`, both triggered by pull requests to `main`
and pushes to `main`, with `contents: read` permissions and per-ref concurrency cancellation.

| Workflow | Job | What it runs |
|---|---|---|
| [portable-ci.yml](https://github.com/rmems/Ship-of-Theseus-Workstation/blob/8c2cb25/.github/workflows/portable-ci.yml) (#18) | `shellcheck` | Downloads ShellCheck v0.11.0 (SHA-256 verified), confirms the version, runs `shellcheck scripts/*.sh` |
| [system-report.yml](https://github.com/rmems/Ship-of-Theseus-Workstation/blob/8c2cb25/.github/workflows/system-report.yml) (#13) | `validate` | Python 3.13, installs `requirements.txt`, runs `python -m unittest -v tests/test_theseus_report.py`, checks `scripts/theseus-report --help`; since #25 also runs the three provenance test files (`test_theseus_provenance.py`, `_policy.py`, `_schema.py`) and checks `scripts/theseus-provenance --help` |

Actions are pinned to commit SHAs and checkout uses `persist-credentials: false`.

**Hardware gates** (GPU/CUDA/runner-specific checks on the self-hosted node) are not present yet;
they are meant to land alongside the tools they validate. See [[Runner-Operations]].

Note: the README describes Portable CI as running "ShellCheck plus the existing system-report
schema/fixture/unit-test checks"; in the workflow files those checks run in the separate
`system-report.yml` workflow, not inside `portable-ci.yml`.
