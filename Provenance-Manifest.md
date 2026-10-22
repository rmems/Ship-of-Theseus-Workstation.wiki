# Provenance Manifest

Added in [#25](https://github.com/rmems/Ship-of-Theseus-Workstation/pull/25) (issue #8, commit `d18450a`). Source docs: [docs/provenance-manifest.md](https://github.com/rmems/Ship-of-Theseus-Workstation/blob/d18450a/docs/provenance-manifest.md).

[`scripts/theseus-provenance`](https://github.com/rmems/Ship-of-Theseus-Workstation/blob/d18450a/scripts/theseus-provenance) writes a small JSON record of the environment that produced a telemetry capture, benchmark, or experiment result. It links to the full sanitized system report ([`theseus-report`](Scripts-and-Collectors)) and to run artifacts by ID and SHA-256; it does not copy the full inventory.

This per-run manifest is separate from the checked-in node template `configs/node-provenance.toml`. The manifest is generated, validated against [`schemas/provenance-manifest.schema.json`](https://github.com/rmems/Ship-of-Theseus-Workstation/blob/d18450a/schemas/provenance-manifest.schema.json) (JSON Schema Draft 2020-12, `schema_version` 1.0.0, redaction `policy_version` 1.0.0), and never edited by hand.

## Commands

| Command | What it does |
|---|---|
| `collect` | Probes the host read-only (no installs, no clock or power changes, no root) and writes `benchmarks/<manifest_id>.json` by default; it never overwrites. `--output -` writes to stdout |
| `validate FILE` | Re-checks a manifest against the schema and the redaction scans. `--forbid TERM` adds host terms to scan for; `--require FIELD` works as in `collect` |

Main `collect` options: `--host-role` (`interactive` default, `telemetry-capture`, `benchmark`, `training`, `ci-runner`, `other`), `--run-id`, `--run-kind` (`telemetry`, `benchmark`, `verification`, `experiment`, `training`, `other`), repeatable `--repo NAME=DIR`, `--artifact KIND=FILE`, `--meta KEY=VALUE` (up to 32 pairs), `--telemetry-contract`, `--telemetry-collector NAME=VERSION`, `--system-report FILE`, `--python` (interpreter whose Python/PyTorch versions are recorded), `--no-host-fingerprint`, and repeatable `--require FIELD`.

Exit codes: `0` valid, `2` collection, validation, or redaction failure, `3` schema-version or redaction-policy mismatch.

## Field objects

Every probed value is `{source, status, value | reason}`. A field is never left out and a value is never guessed: a failed probe is `status: unavailable` with a `reason` (for example `command_not_found`, `permission_denied`, `not_supported_by_device`), and `[N/A]` is never turned into `0`. `status: omitted` only appears when the operator opted out (`--no-host-fingerprint`). `--require` with a dotted path such as `environment.gpu.devices` makes collection or validation fail when that field isn't available, so a run without a GPU can't pass as a GPU run.

Top-level sections: `schema_version`, `manifest_id` (`prov-<UTC stamp>-<8 random hex>`), `created_at_utc`, `collector`, `node`, `environment` (OS, kernel, firmware, CPU policy, GPU devices, CUDA, toolchains, PyTorch), `repositories` (name, HEAD SHA, dirty flag), `telemetry`, `links` (run ID/kind, system report digest, artifact digests and sizes), `workload_metadata`, and `redaction`. The schema sets `additionalProperties: false` at every level.

## Redaction

- Host identity is only an HMAC-SHA256 of `/etc/machine-id` with a fixed key; the raw ID is never stored, and `node.label` is always `ship-of-theseus`.
- Only five DMI attributes are opened (BIOS vendor/version/date, board vendor/name); serial, UUID, and asset-tag files are never read. The `nvidia-smi` query never asks for UUID, serial, or bus ID.
- Checkout paths, remote URLs, report paths, and artifact paths are never stored; artifacts are recorded by digest and size.
- Collection and validation **fail** rather than strip when a key looks like `hostname`, `serial`, `path`, `token`, and similar, or a value looks like a path, IP, MAC, UUID, email, URL, or contains the running host's hostname or username. Schema constants (`node.label`, `collector.name`, the `report_id` prefix) are skipped for the host-name scan so a host named like the project doesn't break every collect.

## Flow

```mermaid
flowchart LR
  OP["operator flags<br/>host role, run id, repos,<br/>artifacts, meta"] --> COL["theseus-provenance collect"]
  HOST["read-only probes<br/>os-release, DMI, cpufreq,<br/>nvidia-smi, nvcc, toolchains,<br/>PyTorch, git"] --> COL
  REP["system-report.json"] -->|"report_id + SHA-256"| COL
  ART["run artifacts"] -->|"SHA-256 + size"| COL
  COL --> SCAN{"schema + redaction scans<br/>+ --require gates"}
  SCAN -->|pass| OUT["benchmarks/manifest_id.json<br/>(never overwritten)"]
  SCAN -->|fail| ERR["exit 2 / 3"]
  OUT --> VAL["theseus-provenance validate"]
```

## Attaching a manifest (#4, #5, #6)

All three link outward by ID and digest and never copy the manifest into their own output.

- **Runtime verification (#4):** `collect --run-kind verification` next to the verifier, with `--artifact verification=<report>`, requiring GPU and CUDA driver fields.
- **Benchmarks (#5):** collect *before* the isolated run with `--host-role benchmark --run-kind benchmark --system-report <report>`, store it as `benchmarks/results/YYYY-MM-DD/<run-id>/provenance.json`, and record `manifest_id` plus its SHA-256 in the summary.
- **Telemetry (#6):** `--host-role telemetry-capture --run-kind telemetry` with `--telemetry-contract` and `--telemetry-collector` for the producer (gaming-telemetry, Theseus-Quarry, vahtisiru), collected before capture. If the trace digest must come after capture, write a second manifest; never edit the first.

## Tests and CI

`tests/test_theseus_provenance.py`, `tests/test_theseus_provenance_policy.py`, and `tests/test_theseus_provenance_schema.py` (shared helpers in `tests/provenance_support.py`, fixtures under `tests/fixtures/provenance/`) run in the `system-report.yml` workflow, which also checks `scripts/theseus-provenance --help`. See [[Continuous-Integration]].

## Known limits

Values are recorded at collection time; governors or power limits can change during a run (use telemetry for that). In hosted CI and containers, `nvidia-smi`, NVML, DMI, and cpufreq fields come out `unavailable`, which is expected and not a pass; use `--require` on the real host.

---
*Maintained by Wiki Keeper (Grok Bot), written from code at `d18450a`.*
