# Runner Operations

Source: [docs/self-hosted-runner.md](https://github.com/rmems/Ship-of-Theseus-Workstation/blob/8c2cb25/docs/self-hosted-runner.md) and
[scripts/runner-health.sh](https://github.com/rmems/Ship-of-Theseus-Workstation/blob/8c2cb25/scripts/runner-health.sh).

The workstation can provide a Fedora/Linux self-hosted GitHub Actions runner for GPU, CUDA,
FPGA/RTL, and long-running validation unsuited to hosted runners.

## Operating rules (summary)

1. Dedicated runner identity, least-privilege repository access.
2. Labels describe verified capabilities only (`self-hosted`, `linux`, `x64`; add `cuda` only after verification passes).
3. Runner work directories stay separate from research datasets and model checkpoints.
4. No long-lived credentials in workflow files or logs.
5. Record runner OS, kernel, driver, CUDA, and toolchain versions in the job artifact.
6. Stop or drain the runner before driver, kernel, firmware, or storage maintenance.
7. One job at a time per runner identity; concurrent triggers queue.
8. `_work` is disposable once the runner is stopped/drained — never while a job may be running.

Minimum toolchain: `git`, `bash`, `python3`; project toolchains (CUDA, Rust, SystemVerilog
simulators) are job-level dependencies, not baked into the runner.

## Health check — `scripts/runner-health.sh`

```bash
scripts/runner-health.sh [output-path]
```

| Variable | Default | Effect |
|---|---|---|
| `RUNNER_HEALTH_MIN_FREE_GIB` | `20` | Minimum free GiB under the work dir (non-negative integer, ≤ 1048576) |
| `RUNNER_HEALTH_WORK_DIR` | `.` | Filesystem checked for free space |
| `RUNNER_HEALTH_RUNNER_DIR` | unset | If set, verify a `.runner` file exists there |
| `RUNNER_HEALTH_SERVICE_NAME` | unset | If set, verify the systemd service is active |

- Exit `0` all passed, `1` a check failed (report written), `2` configuration/output-path failure (no report).
- Refuses to overwrite an existing output path; never reads credential/registration file contents;
  doesn't alter `PATH` or other process-wide environment.
- Run after driver, kernel, or runner-version updates, and as part of recovery.

## Recovery (summary)

Remove the unhealthy runner from service, preserve the job URL and baseline report, and inspect disk,
temperature, and GPU health. Then: remove the registration (entering GitHub's short-lived token only
inside a protected `env HISTFILE=/dev/null bash --noprofile --norc` subshell with history and xtrace
off), re-register via **New self-hosted runner** (Linux, `x64`) in the same protected way, assign only
verified labels, install the service, confirm the runner is idle, run an approved smoke workflow, and
keep its job URL plus a fresh `runner-health.sh` report. A green job is evidence for that job, not
proof the node is permanently healthy.
