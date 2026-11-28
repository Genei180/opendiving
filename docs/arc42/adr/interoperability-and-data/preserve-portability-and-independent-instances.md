# Preserve portability and independent instances as product goals

- **Status:** established
- **Date:** 2026-11-21
- **Scope:** product + API + clients

## Context and problem statement

OpenDiving's value proposition is that a dive history outlives a vendor or
service. Users need to retain original files, export their logbook and operate
an instance they control.

## Decision drivers

- Divers need a practical exit path and recoverable data.
- Self-hosted instances must remain viable without a central project service.

## Decision outcome

Treat retained original files, documented backup/restore, open-format export
and independently operable instances as product quality goals.

The structured logbook format used for portability is decided separately in
[Use DiveJSON for structured logbook portability](use-divejson-for-structured-logbook-portability.md).

## Consequences

### Positive

- New features are assessed against clear data-ownership guarantees.

### Negative / trade-offs

- Supporting an additional portability format requires ongoing compatibility and
  maintenance work.

## Links

- [arc42 quality requirements](../../10-quality-requirements.md)
- [Use DiveJSON for structured logbook portability](use-divejson-for-structured-logbook-portability.md)
- [Backup and restore](../../../backup-restore.md)
- [Product README](../../../../README.md)
