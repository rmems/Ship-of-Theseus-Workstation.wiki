# Getting Started

Ship-of-Theseus-Workstation is not something you install — it is the
infrastructure record for the Ship of Theseus research node. The typical flow
is: clone the repo, verify the environment, and collect a baseline.

## 1. Clone the repo

```bash
git clone https://github.com/rmems/Ship-of-Theseus-Workstation.git
cd Ship-of-Theseus-Workstation
```

## 2. Collect a node baseline

From the repository root, run the collectors documented in
`docs/node-baseline.md`:

```bash
scripts/collect-node-inventory.sh
scripts/verify-node-environment.sh
scripts/benchmark-node.sh
scripts/capture-telemetry.sh 5 60
```

- The inventory collector uses standard Linux tooling where available
  (`lshw`, `lm-sensors`, `nvidia-smi`, `lsblk`).
- The verifier requires Fedora (`ID=fedora` in `/etc/os-release`) and checks
  Python, NVIDIA visibility, CUDA compiler availability, and block-device
  inventory.
- The benchmark script writes and removes a 1 GiB temp file for its
  filesystem smoke test; telemetry always produces its CSV (GPU fields stay
  blank if `nvidia-smi` is unavailable).
- Do not commit secrets, tokens, SSH material, or private service URLs —
  review generated files before committing.

## 3. Generate a sanitized system report

The canonical sanitized execution-environment artifact is produced by
`scripts/theseus-report` (see `docs/system-report.md`). It records
allowlisted platform facts and deliberately excludes hostnames, usernames,
serial numbers, UUIDs, IP addresses, mount paths, and raw command output.
Install its only dependency first:

```bash
python3 -m pip install -r requirements.txt   # jsonschema[format]>=4.23,<5
scripts/theseus-report collect          # new timestamped dir under benchmarks/
scripts/theseus-report validate <dir>/system-report.json
```

## 4. Self-hosted runner

If the node will run GitHub Actions workloads, follow the runbook in
`docs/self-hosted-runner.md` — dedicated runner identity, least-privilege
access, and verified capability labels only (e.g. add `cuda` only after
environment verification passes). Check runner-relevant health with:

```bash
scripts/runner-health.sh                      # report under benchmarks/runner-health-<UTC>-<pid>.txt
RUNNER_HEALTH_RUNNER_DIR=/path/to/actions-runner \
RUNNER_HEALTH_SERVICE_NAME=<runner-service> scripts/runner-health.sh
```

Exit `0` = all checks passed, `1` = a check failed (report written), `2` =
configuration/output-path failure (no report). See [[Runner-Operations]].

## 5. Record infrastructure changes

Meaningful hardware, firmware, Fedora, driver, CUDA, or runner changes get a
dated entry in `docs/change-log.md` (see [[Change-Log]]), following the change
procedure in `docs/backup-recovery.md`.

## Next steps

- Read `docs/node-baseline.md` for baseline interpretation and provenance notes.
- Read `docs/workload-catalog.md` for the workload classes the node supports.
- Read `docs/backup-recovery.md` before making OS/driver/firmware changes.
- See [[Scripts-and-Collectors]] for each script's outputs and exit codes.
