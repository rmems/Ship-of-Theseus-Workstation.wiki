# Change Log Convention

Source: [docs/change-log.md](https://github.com/rmems/Ship-of-Theseus-Workstation/blob/8c2cb25/docs/change-log.md) (initialized in #16).

A curated, chronological record of meaningful infrastructure changes — **not** a mirror of `git log` —
so a shift in benchmark or experiment behaviour can be tied to a dated change instead of unexplained drift.

**Belongs:** hardware replacement/addition; BIOS/firmware changes that materially affect workloads
(EXPO/XMP, PCIe lane allocation, power limits); Fedora major upgrades; NVIDIA driver transitions;
CUDA/runtime transitions; self-hosted runner architecture or service changes.

**Doesn't belong:** routine package updates, dependency bumps, or churn that wouldn't plausibly
explain a change in benchmark/experiment behaviour.

## Entry format

```markdown
### YYYY-MM-DD — Short title

- **Change:**
- **Reason:**
- **Expected impact:**
- **Validation performed:**
- **Provenance links:**
```

Newest first within a section; selective and human-written, following Keep a Changelog's curation
principle. At `8c2cb25` the **Unreleased** section has no entries — no verified historical changes
were available to record.

## Related procedure

[docs/backup-recovery.md](https://github.com/rmems/Ship-of-Theseus-Workstation/blob/8c2cb25/docs/backup-recovery.md) change procedure: collect inventory and
verification → record intended change and affected workloads → apply in a maintenance window →
re-run verification and relevant benchmark/smoke test → record differences, failures, rollback steps.
The minimum recovery record includes current inventory, provenance manifest, runner scope (no tokens),
data/model restore locations, last known-good driver/runtime combination, and dated major changes.
