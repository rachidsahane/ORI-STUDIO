# ORI-T-0201: methodology v0.4 into the repository (batch B1)

| Field | Value |
|---|---|
| Title | Replace the AICD v0.3 HTML with v0.4 and regenerate the section index |
| Category | Decisional (it changes the methodology version, draft ruling [[R59]]) |
| Proposed risk tier | 2, by [[R59]]. By path alone tier 1: `crates/ori-gates` sections is "ori-gates (runners)", `crates/ori-core/src/error.rs` is "ori-core (other types)"; `methodology/` has no row in `spec/RISK_MAP.md`. The operator merges |
| Specification anchor | `spec/README.md` methodology row; `spec/LLD.md` section 1 (layout); [[R1]]; AICD §29 |
| Acceptance criteria | ORI-P1-033 (the restatement of the index agrees with the index) stays green; the citation test `citations_resolve_everywhere_but_the_recorded_design_artifact` stays green |
| Evidence (defects) | Not a defect |
| Budget | 3 attempts, 45 minutes wall clock per attempt |
| Filed by | The lead session, 2026-12-01 |
| Closing requirements | ORI-T-0220 and ORI-T-0221 merge with it; ORI-T-0202 exists |
| Branch | `feat/ORI-T-0201-methodology-v0.4`, commit `879a519` |
| Declared scope (claim 126) | `methodology/AICD_Methodology_v0.3.html` (removed), `methodology/AICD_Methodology_v0.4.html` (new), `methodology/sections.json`, `crates/ori-gates/src/sections.rs` (`SOURCE_PATH` only), `crates/ori-core/src/error.rs` (two doc comments), `.gitattributes` (one comment), `NOTICE` (one line). After [[E-0015]] is answered: the five tests it names, exactly as it says, and nothing else |
| State | Committed on the branch, no test modified. **Blocked on [[E-0014]] (which file) and [[E-0015]] (five tests).** CI fails exactly those five tests until then |

## What was measured

In a scratch worktree of `main` at `3663b07`, with a target directory of its own: the v0.4 candidate in place, `SOURCE_PATH` changed, the index regenerated, then `cargo test --workspace --no-fail-fast`. The five failures are listed in [[E-0015]]. Everything else passes, including the citation test that resolves every AICD citation in the tree against the index.

## What it deliberately does not change

- The comment in `crates/ori-core/src/permission.rs` that says the matrix was taken from the v0.3 file. It is still true: the matrix is v0.3's. v0.4 adds two rows (security reviewer, coordinator), and that is a content-review item (ORI-T-0202) and batch B4 work.
- The hand-checked title sample in `sections.rs`'s tests, whose comment names v0.3. The titles are identical in v0.4, and the comment is inside a test, which `CLAUDE.md` rule 3 protects.
- `README.md`, `spec/` and `CLAUDE.md`. They name the v0.3 file and are other roles' and other tickets' (ORI-T-0220, ORI-T-0221, and the README ticket of `transition/12-SPEC-CHANGES.md` section 3).
