# ORI-T-0203: audit of every role and tier use in `crates/` (batch B2)

| Field | Value |
|---|---|
| Title | List every use of a role or a tier, production versus test, as lookup, exhaustive match or data; list the tests v0.4 makes wrong |
| Category | Auto |
| Proposed risk tier | 1 (operational record; changes no code) |
| Specification anchor | `transition/11-ENGINE-REFACTOR.md` sections 2, 5 and 10 |
| Acceptance criteria | Infrastructure. Token counts reproduce with `rg -o '\bRole::[A-Z]'` and `'\bTier::[A-Z]'`; every exhaustive match in production code is listed with its site and arms; every test the move makes wrong is named, starting with `crates/ori-core/src/types.rs:1686` |
| Budget | One workflow run plus verification |
| Filed by | The lead session, 2026-12-01 |
| Output | `ops/audit-roles-and-tiers.md` (claim 128) |
| State | In progress, 2026-12-01 |

No code changes. A test the audit names is not touched: each is changed only through a `test_modified` escalation, when the batch that needs it is planned.
