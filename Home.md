# Ship of Theseus | AI/HPC Research Node — Wiki

**Ship-of-Theseus-Workstation** is the infrastructure record for the Ship of Theseus
node: a single-node AI/HPC research workstation (AMD Ryzen 9 9950X, RTX 5080 16 GB,
64 GB DDR5-6000, Fedora Linux) used as a local execution and validation platform
for AI/ML systems engineering, agentic systems, GPU/CUDA work, neuromorphic
computing, FPGA/RTL validation, and self-hosted CI.

The repository documents the **platform** research projects run on. Application
code lives in its own project repos; this repo owns node-level concerns —
hardware, drivers, runtimes, reproducibility practices, and runbooks.

## Pages

- [[Getting-Started]] — Clone the repo, verify the node, and collect a baseline.

## Key repo docs

- `docs/node-baseline.md` — reproducible node baseline and collector usage
- `docs/self-hosted-runner.md` — self-hosted GitHub Actions runner runbook
- `docs/backup-recovery.md` — backup and recovery notes
- `docs/workload-catalog.md` — workload catalog
- `docs/system-report.md` — sanitized system-report artifact documentation

## Engineering principles (short)

1. Reproducibility over screenshots.
2. Measured performance over component marketing.
3. Infrastructure as an engineering artifact.
4. Project isolation — research code stays in its own repo.
5. Evolution is expected — leave an auditable trail.
