# Scripts and Collectors

All scripts live in [`scripts/`](https://github.com/rmems/Ship-of-Theseus-Workstation/blob/8c2cb25/scripts) and are run from the repository root. Generated
evidence goes under `benchmarks/` by default. Review outputs before committing — telemetry and
benchmark files can reveal host details.

| Script | Usage | Default output | Notes |
|---|---|---|---|
| [collect-node-inventory.sh](https://github.com/rmems/Ship-of-Theseus-Workstation/blob/8c2cb25/scripts/collect-node-inventory.sh) | `[out-dir]` | `benchmarks/inventory-<UTC>/` | Directory of command-named files (`lscpu.txt`, `python-version.txt`, `lsblk.json`, …) plus `collected_at_utc.txt`; uses `lshw`, `lm-sensors`, `nvidia-smi` where available. Refuses an existing path (exit 2) and removes its own partial directory on failure. |
| [verify-node-environment.sh](https://github.com/rmems/Ship-of-Theseus-Workstation/blob/8c2cb25/scripts/verify-node-environment.sh) | `[out-file]` | `benchmarks/verification-<UTC>-<pid>.txt` | Sources `/etc/os-release` and requires `ID=fedora`; checks Python, NVIDIA visibility, CUDA compiler, block-device inventory. Emits `collected_at_utc`, `command_family`. |
| [benchmark-node.sh](https://github.com/rmems/Ship-of-Theseus-Workstation/blob/8c2cb25/scripts/benchmark-node.sh) | `[out-file]` | `benchmarks/benchmark-<UTC>-<pid>.txt` | Records each inventory command's status; writes and removes a 1 GiB temp file; exits nonzero if collection or the write fails. Not a workload benchmark — use `stress-ng` / `fio` for controlled tests. |
| [capture-telemetry.sh](https://github.com/rmems/Ship-of-Theseus-Workstation/blob/8c2cb25/scripts/capture-telemetry.sh) | `[interval=5] [duration=60] [out.csv]` | `benchmarks/telemetry-<UTC>-<pid>.csv` | Columns: `timestamp_utc, gpu_temperature_c, gpu_power_w, gpu_utilization_pct, gpu_memory_used_mib, cpu_temperature_c`. GPU fields blank without `nvidia-smi`. Interval must be a positive integer, duration a non-negative integer (else exit 2). |
| [theseus-report](https://github.com/rmems/Ship-of-Theseus-Workstation/blob/8c2cb25/scripts/theseus-report) | `collect [--output DIR]` / `validate FILE` | new timestamped, PID-suffixed dir under `benchmarks/` | Python CLI; sanitized `system-report.json` validated against [schemas/system-report.schema.json](https://github.com/rmems/Ship-of-Theseus-Workstation/blob/8c2cb25/schemas/system-report.schema.json). Needs `requirements.txt` (`jsonschema[format]>=4.23,<5`). No root required. |
| [theseus-provenance](https://github.com/rmems/Ship-of-Theseus-Workstation/blob/d18450a/scripts/theseus-provenance) | `collect [options]` / `validate FILE` | `benchmarks/<manifest_id>.json` (never overwrites; `--output -` for stdout) | Added in #25. Per-run environment provenance manifest validated against [schemas/provenance-manifest.schema.json](https://github.com/rmems/Ship-of-Theseus-Workstation/blob/d18450a/schemas/provenance-manifest.schema.json); exit `0` / `2` / `3`. See [[Provenance-Manifest]]. |
| [runner-health.sh](https://github.com/rmems/Ship-of-Theseus-Workstation/blob/8c2cb25/scripts/runner-health.sh) | `[out-file]` | `benchmarks/runner-health-<UTC>-<pid>.txt` | Added in #14. See [[Runner-Operations]]. |

## runner-health.sh at a glance

Checks, in order, each logged as `PASS`, `FAIL`, or `SKIP` to stdout and the report:

1. Required executables: `git`, `bash`, `python3`.
2. Free space ≥ `RUNNER_HEALTH_MIN_FREE_GIB` (default 20) under `RUNNER_HEALTH_WORK_DIR` (default `.`).
3. GPU visibility via `nvidia-smi` — skipped when `nvidia-smi` isn't installed (non-GPU runner).
4. Runner registration — only if `RUNNER_HEALTH_RUNNER_DIR` is set; checks for a `.runner` file's presence, never its contents.
5. Runner service — only if `RUNNER_HEALTH_SERVICE_NAME` is set; `systemctl is-active`.

Exit codes: `0` all passed · `1` one or more failed (report written) · `2` bad config or output
path (no report). The report header carries `collected_at_utc` and `command_family=runner-health`.

## System report sections

| Section | Meaning |
|---|---|
| `identity` | Architecture, Fedora release, kernel, CPU topology, total memory, GPU model/VRAM/driver/capability, CUDA toolkit version, block-device model/size/transport |
| `volatile` | Point-in-time values (e.g. available memory, uptime) |
| `collection_status` | Per-source availability/failure with non-sensitive reason classes |

## Windows CPU temperature and dual boot

The collector includes an optional Windows CPU-temperature source and keeps the sensor bridge separate from the main collection loop. Interpret missing values as unavailable readings rather than zero. The workstation specification records Fedora as the primary environment and Windows 11 as the alternate boot on the Fanxiang drive. Use the node baseline and telemetry sources to distinguish observed inventory from a particular capture.

[README.md](https://github.com/rmems/Ship-of-Theseus-Workstation/blob/c9387c78d963b1c5fb57c1abc90fa112e9ce3a80/README.md) | [docs/node-baseline.md](https://github.com/rmems/Ship-of-Theseus-Workstation/blob/c9387c78d963b1c5fb57c1abc90fa112e9ce3a80/docs/node-baseline.md) | [scripts/telemetry_sensors.py](https://github.com/rmems/Ship-of-Theseus-Workstation/blob/c9387c78d963b1c5fb57c1abc90fa112e9ce3a80/scripts/telemetry_sensors.py) | [scripts/windows-cpu-temperature/Program.cs](https://github.com/rmems/Ship-of-Theseus-Workstation/blob/c9387c78d963b1c5fb57c1abc90fa112e9ce3a80/scripts/windows-cpu-temperature/Program.cs)
