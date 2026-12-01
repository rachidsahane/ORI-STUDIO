# ORI-T-0214: ADR-0013, Remote access by remote desktop on a private network only

| Field | Value |
|---|---|
| Title | Write ADR-0013: Remote access by remote desktop on a private network only |
| Category | Decisional |
| Proposed risk tier | 2 (`spec/RISK_MAP.md`: ADRs under `spec/` are tier 2). The operator merges |
| Specification anchor | `spec/adr/ADR-0013-*.md` (new); AICD §20 (an ADR records context, options, decision, consequences and revisit conditions) |
| Acceptance criteria | Infrastructure: no `ORI-P1` criterion. The ADR follows `templates/adr.md`; every AICD citation resolves in the v0.4 index; every claim it rests on is either verified with its source or named as unverified |
| Evidence (defects) | Not a defect |
| Budget | 3 attempts, 45 minutes wall clock per attempt (`ops/phase-1-backlog.md`, "How to read this") |
| Filed by | The lead session, 2026-12-01 |
| Closing requirements | `spec/README.md` registry row added (paired with this ticket, documentation role); no new criterion |
| Role and branch | Documentation role, `spec/ORI-T-0214-adr-0013`, writes only `spec/adr/` and the `spec/README.md` row |
| State | **Opened 2026-12-01, not started.** Allocated in `ops/lock-table.md`; no claim until dispatch |

## Material

`transition/08-OS-IMAGE.md` sections 6 and 9, `transition/03-DESKTOP-AND-AGENT-CONTROL.md` section 10.

## Rulings it rests on

[[R60]] P-10. All are drafts awaiting the operator's signature. The ADR is not opened for review before they are signed.

## Preconditions and what is unverified

Spike S4. The private network itself is "Open" in `10-TOOLS.md` section 8 (VPN or SSH tunnel, the user's choice).

## Status the ADR may carry

Proposed until S4 has run. The session's instructions are explicit: an ADR that rests on an unverified claim is written "proposed", never "accepted".

## Order

`transition/12-SPEC-CHANGES.md` section 1: rulings, then PROJECT_BRIEF (ORI-T-0204), then the ADRs. This ticket is not dispatched before ORI-T-0204 is approved.
