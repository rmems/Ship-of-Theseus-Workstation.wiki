# Workload Catalog

Source: [docs/workload-catalog.md](https://github.com/rmems/Ship-of-Theseus-Workstation/blob/8c2cb25/docs/workload-catalog.md). Since #15 the catalog has
**Execution mode** and **Provenance hook** columns.

| Workload class | Repository | Node dependency | Execution mode | Provenance hook (as written) |
|---|---|---|---|---|
| Local model experimentation and evaluation | rmems/agoge-forger | RTX 5080, NVIDIA driver, CUDA/runtime, fast primary storage | Interactive / batch; hosted CI covers code quality and Python smoke/inference, not this GPU workload | Planned: `theseus-report` baseline (#3) |
| Synthetic-data generation and agent trajectories | rmems/synthetic-factory, rmems/operation-prometheus | CPU parallelism, memory, storage throughput, repo tooling | Batch (local); hosted CI covers validation, not dataset generation | Planned: `theseus-report` baseline (#3) |
| CUDA / Blackwell systems work | rmems/blackwell-kernel-lab | RTX 5080, driver/toolkit, compiler and profiling tools | Interactive plus CI (`ci-gpu.yml`) | Planned: `theseus-report` baseline (#3) |
| Neuromorphic computing | rmems/corinth-canal | CPU parallelism, memory, reproducible simulation env | Interactive plus CI (`gpu-tests.yml`) | Planned: `theseus-report` baseline (#3) |
| FPGA / RTL validation | rmems/silicon-hdl | Fedora toolchain, local simulators | CI (`vivado-ci.yml`, `sim.yml`) plus interactive | Planned: `theseus-report` baseline (#3) |
| Workstation GitHub Actions | rmems/Ship-of-Theseus-Workstation | Fedora host, runner service, labels, disk and thermal headroom | Hosted CI (`system-report.yml` on `ubuntu-latest`); no self-hosted runner-gated workflow yet | Planned: `scripts/runner-health.sh` report (#14) |

Each row also lists the evidence to record (e.g. model/runtime versions and GPU query; commit SHA and
dataset/config version; tool versions and artifact digest; runner/job URL and maintenance record).

How the columns are derived (per the doc): CI references are checked against each repo's public
workflow files; hosted vs. self-hosted is inferred from `runs-on`; "interactive"/"batch" labels are
best-effort until a workload owner confirms them. The catalog describes dependency classes, not ownership.

## Status of the provenance hooks at `8c2cb25`

- `scripts/theseus-report` **exists** (merged in #13).
- `scripts/runner-health.sh` **exists** (merged in #14) — see [[Runner-Operations]].

The catalog text still marks both hooks "Planned" and says `runner-health.sh` is "the remaining
missing artifact"; that wording predates #14 and is stale relative to the code.
