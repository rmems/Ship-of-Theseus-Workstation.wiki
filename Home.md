# Ship of Theseus | AI/HPC Research Node — Wiki

![A purpose-built unbranded research workstation cutaway, modular hardware blocks and restrained sensor trails](assets/wiki-cover.png)

*Wiki cover illustration by Codex (OpenAI).*

**Ship-of-Theseus-Workstation** is the infrastructure record for the Ship of Theseus node: a
single-node AI/HPC research workstation (AMD Ryzen 9 9950X, ASUS ProArt RTX 5080 16 GB, 64 GB
DDR5-6000, Fedora Linux — per the [README](https://github.com/rmems/Ship-of-Theseus-Workstation/blob/8c2cb25/README.md) and
[configs/node-provenance.toml](https://github.com/rmems/Ship-of-Theseus-Workstation/blob/8c2cb25/configs/node-provenance.toml)) used as a local execution and
validation platform for AI/ML systems engineering, agentic systems, GPU/CUDA work, neuromorphic
computing, FPGA/RTL validation, and self-hosted CI.

The repository documents the **platform** research projects run on. Application code lives in
its own project repos; this repo owns node-level concerns — hardware, drivers, runtimes,
reproducibility practices, and runbooks.

## Pages

- [[Getting-Started]] — clone, collect a baseline, generate a sanitized report, check runner health
- [[Architecture]] — repo layout and the baseline → verify → report → runner-health evidence flow
- [[Scripts-and-Collectors]] — every script under `scripts/`, its output, and exit behaviour
- [[Provenance-Manifest]] — per-run environment provenance manifest (`theseus-provenance`), fields, and redaction rules
- [[Runner-Operations]] — self-hosted runner rules, `runner-health.sh`, and recovery
- [[Workload-Catalog]] — workload classes, execution mode, and provenance hooks
- [[Change-Log]] — infrastructure change-log convention and entry format
- [[Continuous-Integration]] — Portable CI (ShellCheck) and System report workflows

## Recent changes (code HEAD `7fb4b4e`)

- **#29** — fixed invalid YAML in `portable-ci.yml` (ShellCheck version check is now a block scalar) and silenced SC2329 in `runner-health.sh`. See [[Continuous-Integration]].
- **#24** — `CLAUDE.md` (verified-command table, architecture map) and `.codacy.yml`; **#20** — `.coderabbit.yaml`; **#21** — `.agents/setup` Amp orb setup script.

- **#25** (issue #8) — `scripts/theseus-provenance` and `schemas/provenance-manifest.schema.json`: a per-run, privacy-minimal provenance manifest for telemetry, benchmark, and experiment results. See [[Provenance-Manifest]].
- **#23** — `.cursor/environment.json` and `.cursor/install.sh` for Cursor cloud agents.
- **#14** — `scripts/runner-health.sh`: self-hosted runner health check plus runbook updates.
- **#15** — workload catalog gains **Execution mode** and **Provenance hook** columns.
- **#16** — `docs/change-log.md`: infrastructure change-log convention (no entries yet).
- Earlier: #17 output-path TOCTOU fix across collectors, #18 Portable CI with ShellCheck,
  #19 cleanup of the inventory directory on collection failure, #13 sanitized system report,
  #11 reproducible node baseline.

## Key repo docs

- [docs/node-baseline.md](https://github.com/rmems/Ship-of-Theseus-Workstation/blob/8c2cb25/docs/node-baseline.md) — reproducible node baseline and collector usage
- [docs/system-report.md](https://github.com/rmems/Ship-of-Theseus-Workstation/blob/8c2cb25/docs/system-report.md) — sanitized system-report artifact
- [docs/self-hosted-runner.md](https://github.com/rmems/Ship-of-Theseus-Workstation/blob/8c2cb25/docs/self-hosted-runner.md) — self-hosted runner runbook
- [docs/backup-recovery.md](https://github.com/rmems/Ship-of-Theseus-Workstation/blob/8c2cb25/docs/backup-recovery.md) — backup, recovery, and change procedure
- [docs/workload-catalog.md](https://github.com/rmems/Ship-of-Theseus-Workstation/blob/8c2cb25/docs/workload-catalog.md) — workload catalog
- [docs/change-log.md](https://github.com/rmems/Ship-of-Theseus-Workstation/blob/8c2cb25/docs/change-log.md) — infrastructure change log
- [docs/provenance-manifest.md](https://github.com/rmems/Ship-of-Theseus-Workstation/blob/d18450a/docs/provenance-manifest.md) — per-run provenance manifest

## Engineering principles (short)

1. Reproducibility over screenshots.
2. Measured performance over component marketing.
3. Infrastructure as an engineering artifact.
4. Project isolation — research code stays in its own repo.
5. Evolution is expected — leave an auditable trail.
6. Independent work should create evidence.

---

## Latest documentation refresh

- [Windows CPU temperature and dual boot](Scripts-and-Collectors#windows-cpu-temperature-and-dual-boot)
- [Devin DeepWiki](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/Ship-of-Theseus-Workstation?branch=main)
- [Repository revision reviewed](https://github.com/rmems/Ship-of-Theseus-Workstation/tree/c9387c78d963b1c5fb57c1abc90fa112e9ce3a80)

*Wiki updates by Codex (OpenAI).*
