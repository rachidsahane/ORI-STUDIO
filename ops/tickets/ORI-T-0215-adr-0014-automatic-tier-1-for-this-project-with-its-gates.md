# ORI-T-0215: ADR-0014, Automatic tier 1 for this project, with its gates and a post-merge audit sampled at one change in ten to start

| Field | Value |
|---|---|
| Title | Write ADR-0014: Automatic tier 1 for this project, with its gates and a post-merge audit sampled at one change in ten to start |
| Category | Decisional |
| Proposed risk tier | 2 (`spec/RISK_MAP.md`: ADRs under `spec/` are tier 2). The operator merges |
| Specification anchor | `spec/adr/ADR-0014-*.md` (new); AICD §20 (an ADR records context, options, decision, consequences and revisit conditions) |
| Acceptance criteria | Infrastructure: no `ORI-P1` criterion. The ADR follows `templates/adr.md`; every AICD citation resolves in the v0.4 index; every claim it rests on is either verified with its source or named as unverified |
| Evidence (defects) | Not a defect |
| Budget | 3 attempts, 45 minutes wall clock per attempt (`ops/phase-1-backlog.md`, "How to read this") |
| Filed by | The lead session, 2026-12-01 |
| Closing requirements | `spec/README.md` registry row added (paired with this ticket, documentation role); no new criterion |
| Role and branch | Documentation role, `spec/ORI-T-0215-adr-0014`, writes only `spec/adr/` and the `spec/README.md` row |
| State | **Opened 2026-12-01, not started.** Allocated in `ops/lock-table.md`; no claim until dispatch |

## Material

v0.4 AICD §13 ("Automatic tier 1", "Who executes the merge") and §38; `transition/15-DECISIONS.md` Q9.

## Rulings it rests on

[[R59]], [[R60]] Q9, PD-04. All are drafts awaiting the operator's signature. The ADR is not opened for review before they are signed.

## Preconditions and what is unverified

**This ADR changes how this repository merges, so it is decisional and is raised under `adr_area` (ADR-0002, "Escalation scope").** It is written together with ORI-T-0219. The sampled post-merge audit has no mechanism in the engine (batch B7) and none by hand is defined: an ADR declaring the audit in force without one would be a control on paper (AICD §39). The v0.4 text is the candidate of [[E-0014]].

## Status the ADR may carry

Proposed until ORI-T-0219 is accepted and the audit has a mechanism, by hand or in the engine. The session's instructions are explicit: an ADR that rests on an unverified claim is written "proposed", never "accepted".

## Order

`transition/12-SPEC-CHANGES.md` section 1: rulings, then PROJECT_BRIEF (ORI-T-0204), then the ADRs. This ticket is not dispatched before ORI-T-0204 is approved.
