# Escalation E-0015: five existing tests encode v0.3's appendix range or file name, and fail on v0.4

| Field | Value |
|---|---|
| Trigger | `test_modified` |
| Ticket and anchor | ORI-T-0201 (batch B1); draft ruling [[R59]]; [[R1]] in `ops/rulings.md` (the index's granularity) |
| Raised by | The lead session, 2026-12-01 |
| Question | May ORI-T-0201 modify exactly the five tests below, as the table says, so that they assert v0.4's index (A.1 to A.8, 59 entries) and the v0.4 file name, without weakening any assertion? |
| Recommendation | Yes, conditional on [[R59]] being signed and [[E-0014]] answered. Each test pins a fact about the methodology document, and v0.4 changes that fact. The edit moves each pinned value to v0.4 and keeps every assertion. Where a test proves that something *does not* resolve, the proof moves to the next unused number (`A.9`), so it still proves the same thing. No test is removed |
| What is blocked | The merge of ORI-T-0201 only. The branch carries the HTML, the regenerated index and the new `SOURCE_PATH`, and changes no test. Its CI fails exactly these five tests until the answer comes back |
| State | Open, with the operator |

### Context

Measured, not inferred. In a scratch worktree of `main` at `3663b07`, the lead replaced `methodology/AICD_Methodology_v0.3.html` with the v0.4 candidate as `methodology/AICD_Methodology_v0.4.html` ([[E-0014]]), changed `crates/ori-gates/src/sections.rs` `SOURCE_PATH` to that name, regenerated `methodology/sections.json` (`ORI_SECTIONS_REGENERATE=1 cargo test -p ori-gates sections`), and ran `cargo test --workspace --no-fail-fast`. Every test passed except these five:

| # | Test | File and line on `main` | Fails with | Proposed edit |
|---|---|---|---|---|
| 1 | `parses_the_granularity_ruling_r1_fixes` | `crates/ori-gates/src/sections.rs:1119` | `subsections: left 16, right 13` | Subsections 13 → 16; total entries 56 → 59; `children_of("A")` 5 → 8. Sections (40), appendices (3) and children of 24 (8) unchanged |
| 2 | `resolves_the_citation_granularities_the_repository_uses_and_no_others` | `crates/ori-gates/src/sections.rs:1208` | `A.6 does not resolve` | In the negative list, `A.6` → `A.9`. Add `A.8` to the positive list. Every other entry unchanged |
| 3 | `every_reference_to_this_repositorys_specification_resolves` | `crates/ori-gates/src/spec_refs.rs:1385`, through the test-module constant `EXCLUDED_FILES` at line 1114 | `left "methodology/AICD_Methodology_v0.3.html", right "methodology/AICD_Methodology_v0.4.html"` | In `EXCLUDED_FILES[1]`, the path `methodology/AICD_Methodology_v0.3.html` → `methodology/AICD_Methodology_v0.4.html`. The assertion that ties it to `SOURCE_PATH` is unchanged, and it is the assertion that caught this |
| 4 | `ori_t_0040_the_index_reads_the_committed_methodology_index` | `crates/ori-memory/src/citation.rs:1788` | the entry count | `index.len()` 56 → 59, and its message "40 sections, 3 appendices, 13 subsections" → "... 16 subsections"; in the negative list `A.6` → `A.9`. `section_count` (40) unchanged |
| 5 | `ori_t_0040_a_subsection_and_an_appendix_the_methodology_lacks_do_not_resolve` | `crates/ori-memory/src/citation.rs:1932` | `A.6` now resolves | `cite_appendix("A.6")` → `cite_appendix("A.9")`, and the expected list `["24.9", "25.3", "Z", "A.6"]` → `["24.9", "25.3", "Z", "A.9"]` |

Tiers: `crates/ori-gates` sections and spec references are "ori-gates (runners)", tier 1, and `crates/ori-memory/src/citation.rs` is tier 1 (`spec/RISK_MAP.md`). ORI-T-0201 is nonetheless tier 2, because [[R59]] makes the methodology version a tier 2 decision, so you merge it.

The review condition is the one [[R37]], [[R40]] and [[R50]] set: what each test proves does not get weaker. The lead's review counts assertion lines before and after, per modified test, and reports both numbers.

### Options rejected

| Option | Why not |
|---|---|
| Keep v0.3 as the indexed source and add v0.4 beside it | The citation gate would keep validating against v0.3 while the project says it implements v0.4. That is the "present but reporting nothing" defect of AICD §39 |
| Stop the parser from indexing A.6 to A.8, so the counts stay at 56 | It hides three real headings so that tests stay green, which weakens the index to protect the tests. It is also a change to production code made only to avoid this escalation |
| Delete the five tests and write new ones | Removal is the stronger form of modification, and it loses the history of what each one pinned |
