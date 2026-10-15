# Architecture

This repo is an evidence record, not an application. Its "architecture" is the set of collectors,
schemas, runbooks, and CI that turn the physical node into timestamped, reviewable artifacts.

## Repository layout (at `8c2cb25`)

| Path | Contents |
|---|---|
| `README.md` | Hardware record, purpose, principles, CI summary |
| `configs/node-provenance.toml` | Provenance manifest template (schema 0.1): hardware record; software fields left blank until filled from a collected inventory |
| `docs/` | `node-baseline.md`, `system-report.md`, `self-hosted-runner.md`, `backup-recovery.md`, `workload-catalog.md`, `change-log.md` |
| `scripts/` | Collectors and checks (see [[Scripts-and-Collectors]]) |
| `schemas/system-report.schema.json` | JSON Schema for the sanitized report (schema version 1.0.0) |
| `tests/` | `test_theseus_report.py` plus parser fixtures under `tests/fixtures/system-report/` |
| `.github/workflows/` | `portable-ci.yml`, `system-report.yml` (see [[Continuous-Integration]]) |
| `benchmarks/` | Default output location for collectors; not checked in at HEAD (README lists it under "Planned structure") |

## Evidence flow

```mermaid
flowchart TD
  NODE["Ship of Theseus node<br/>Fedora Linux"] --> INV["collect-node-inventory.sh<br/>benchmarks/inventory-UTC/"]
  NODE --> VER["verify-node-environment.sh<br/>requires ID=fedora<br/>benchmarks/verification-UTC-pid.txt"]
  NODE --> BEN["benchmark-node.sh<br/>1 GiB write smoke test<br/>benchmarks/benchmark-UTC-pid.txt"]
  NODE --> TEL["capture-telemetry.sh interval duration<br/>benchmarks/telemetry-UTC-pid.csv"]
  NODE --> REP["theseus-report collect<br/>allowlisted, sanitized"]
  REP --> JSON["system-report.json"]
  JSON --> VAL["theseus-report validate<br/>schemas/system-report.schema.json"]
  NODE --> RH["runner-health.sh<br/>executables, free space, GPU,<br/>opt-in registration + service"]
  RH --> RHR["benchmarks/runner-health-UTC-pid.txt<br/>exit 0 / 1 / 2"]
  INV & VER & BEN & TEL & VAL & RHR --> REV["Human review<br/>(redact before committing)"]
  REV --> CL["docs/change-log.md entry<br/>validation + provenance links"]
  REV --> PROV["configs/node-provenance.toml<br/>software fields from collected data only"]
```

## Design rules visible in the code

- **Never overwrite evidence.** Every collector refuses an existing output path; default names are
  UTC-timestamped (and PID-suffixed for files). #17 closed a TOCTOU window between claiming and
  writing the output path; #19 removes a partially written inventory directory on failure.
- **Optional hardware is reported, not faked.** Telemetry leaves GPU columns blank without
  `nvidia-smi`; the system report records `available` / `unavailable` / `failed` per source (the schema also allows `omitted`);
  runner-health skips (not fails) GPU, registration, and service checks that aren't applicable or configured.
- **Sanitized public artifact.** `theseus-report` writes only allowlisted parsed fields and omits
  hostnames, usernames, IP/MAC, serials, UUIDs, disk names, mountpoints, env vars, and credentials.
- **Two CI tiers.** Hosted, deterministic checks run on `ubuntu-latest`; hardware gates are meant
  to land on the self-hosted node alongside the tools they validate.
