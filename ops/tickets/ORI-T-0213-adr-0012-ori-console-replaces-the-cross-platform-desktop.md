# ORI-T-0213: ADR-0012, Ori Console replaces the cross-platform desktop app

| Field | Value |
|---|---|
| Title | Write ADR-0012: Ori Console replaces the cross-platform desktop app |
| Category | Decisional |
| Proposed risk tier | 2 (`spec/RISK_MAP.md`: ADRs under `spec/` are tier 2). The operator merges |
| Specification anchor | `spec/adr/ADR-0012-*.md` (new); AICD §20 (an ADR records context, options, decision, consequences and revisit conditions) |
| Acceptance criteria | Infrastructure: no `ORI-P1` criterion. The ADR follows `templates/adr.md`; every AICD citation resolves in the v0.4 index; every claim it rests on is either verified with its source or named as unverified |
| Evidence (defects) | Not a defect |
| Budget | 3 attempts, 45 minutes wall clock per attempt (`ops/phase-1-backlog.md`, "How to read this") |
| Filed by | The lead session, 2026-12-01 |
| Closing requirements | `spec/README.md` registry row added (paired with this ticket, documentation role); no new criterion |
| Role and branch | Documentation role, `spec/ORI-T-0213-adr-0012`, writes only `spec/adr/` and the `spec/README.md` row |
| State | **Opened 2026-12-01, not started.** Allocated in `ops/lock-table.md`; no claim until dispatch |

## Material

`transition/09-ORI-CONSOLE.md` (all).

## Rulings it rests on

[[R57]], [[R60]] P-09. All are drafts awaiting the operator's signature. The ADR is not opened for review before they are signed.

## Preconditions and what is unverified

Depends on ORI-T-0218 (ADR-0001 amended). The live view it would show is To verify (`10-TOOLS.md` section 3), but the ADR decides the replacement, not the live view.

## Status the ADR may carry

May be accepted once its rulings are signed and ORI-T-0218 is accepted. The session's instructions are explicit: an ADR that rests on an unverified claim is written "proposed", never "accepted".

## Order

`transition/12-SPEC-CHANGES.md` section 1: rulings, then PROJECT_BRIEF (ORI-T-0204), then the ADRs. This ticket is not dispatched before ORI-T-0204 is approved.
