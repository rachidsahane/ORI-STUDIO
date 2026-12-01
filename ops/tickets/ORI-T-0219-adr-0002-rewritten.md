# ORI-T-0219: ADR-0002 rewritten against AICD v0.4 §38

| Field | Value |
|---|---|
| Title | Rewrite `spec/adr/ADR-0002-single-operator.md` against v0.4 §38 |
| Category | Decisional |
| Proposed risk tier | 2 (ADR, and the merge path). The operator merges |
| Escalation | `adr_area` (ADR-0002, "Escalation scope": any change to who may merge at which tier) |
| Rulings | [[R59]]; [[R60]] Q9 and PD-04, each to be signed or overruled on its own |
| Precondition | ORI-T-0201 merged, so that v0.4 §38 is the text in the repository. **UNVERIFIED today** |
| Constraint | Until it is accepted, ADR-0002 as amended on 2026-09-27 governs: the lead session merges tier 0 and 1 when every check passes, the operator merges every tier 2. On one provider family, v0.4 §38's first substitute (independent review by a different model) is not met, and the rewrite must say what then holds (`ops/transition-set-review.md`, L1-04, L3-04, L6-01) |
| State | Allocated 2026-12-01; not started |
