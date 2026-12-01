# ORI-T-0206: ADR-0005, The methodology is a data pack with a locked core: format and location

| Field | Value |
|---|---|
| Title | Write ADR-0005: The methodology is a data pack with a locked core: format and location |
| Category | Decisional |
| Proposed risk tier | 2 (`spec/RISK_MAP.md`: ADRs under `spec/` are tier 2). The operator merges |
| Specification anchor | `spec/adr/ADR-0005-*.md` (new); AICD §20 (an ADR records context, options, decision, consequences and revisit conditions) |
| Acceptance criteria | Infrastructure: no `ORI-P1` criterion. The ADR follows `templates/adr.md`; every AICD citation resolves in the v0.4 index; every claim it rests on is either verified with its source or named as unverified |
| Evidence (defects) | Not a defect |
| Budget | 3 attempts, 45 minutes wall clock per attempt (`ops/phase-1-backlog.md`, "How to read this") |
| Filed by | The lead session, 2026-12-01 |
| Closing requirements | `spec/README.md` registry row added (paired with this ticket, documentation role); no new criterion |
| Role and branch | Documentation role, `spec/ORI-T-0206-adr-0005`, writes only `spec/adr/` and the `spec/README.md` row |
| State | **Opened 2026-12-01, not started.** Allocated in `ops/lock-table.md`; no claim until dispatch |

## Material

`transition/05-METHODOLOGY-PACK.md` (all), `transition/06-SETTINGS.md` sections 3 to 6, `transition/16-OPEN-TOOLS.md` section 2.

## Rulings it rests on

[[R52]], [[R54]], [[R61]]. All are drafts awaiting the operator's signature. The ADR is not opened for review before they are signed.

## Preconditions and what is unverified

The pack format (TOML) is To verify in `10-TOOLS.md` section 7 and no spike covers it. `TRADEMARK.md` (ORI-T-0222) is a prerequisite (`transition/12-SPEC-CHANGES.md` section 7). The core checks C1 to C14 count only once each is proven on a planted defect.

## Status the ADR may carry

Proposed until the format is verified and `TRADEMARK.md` exists. The session's instructions are explicit: an ADR that rests on an unverified claim is written "proposed", never "accepted".

## Order

`transition/12-SPEC-CHANGES.md` section 1: rulings, then PROJECT_BRIEF (ORI-T-0204), then the ADRs. This ticket is not dispatched before ORI-T-0204 is approved.
