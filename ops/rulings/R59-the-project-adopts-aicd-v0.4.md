# R59. The project adopts AICD v0.4

| | |
|---|---|
| Ruling | R59 |
| State | **Awaiting the operator's signature.** Drafted by the lead on 2026-12-01. Not in force until signed |
| Tier | 2: it changes the methodology version the product implements and every refusal cites (`spec/PROJECT_BRIEF.md` principle 7) |
| Made by | The operator, in session, 2026-12-01, quoted below from the session's instructions to the lead. `transition/00-README.md` section 2 records no decision D-nn for it; `transition/12-SPEC-CHANGES.md` section 2 lists it with no source. Recorded by the lead on 2026-12-01 |
| Follows | [[R61]] (D-16, AICD as a guide); `transition/11-ENGINE-REFACTOR.md` sections 3 and 8 (batch B1); [[R1]] in `ops/rulings.md`, which it would restate |
| Register entry | Not made; see [[R51]] |

## The decision

The operator, in session, 2026-12-01: "transition/AICD_Methodology_v0.4.html is the new version of the methodology. The repository is still on v0.3."

And, in the same instructions: "Methodology v0.4 (batch B1 of 11-ENGINE-REFACTOR.md). Replace the v0.3 HTML, regenerate methodology/sections.json, run the citation checks."

## The file is not where the decision says it is

There is no `transition/AICD_Methodology_v0.4.html`, and `ori-os-transition.zip` holds only the seventeen Markdown files. The lead found one candidate outside the repository: `~/Downloads/aicd.html`, 212,404 bytes, dated 2026-12-01 00:07, SHA-256 `d30bf7504f3c770099de9b59bd037456f53aae3b7b636fa56b49a6fc2da45f45`, whose metadata reads "Methodology guide, version 0.4 working draft". It matches `transition/00-README.md` section 4 ("Supplied by the operator on 2026-12-01"). **That it is the file the operator meant is the lead's inference, not a fact.** Escalation [[E-0014]] (`precondition_missing`) asks the operator to confirm the file by its hash. Until then, every statement below about v0.4 is a statement about that candidate.

## What it decides

1. The product implements AICD v0.4 in place of v0.3. Read with [[R61]]: v0.4 is the guide whose approach is the core, not a rulebook about tools.
2. The v0.4 HTML replaces `methodology/AICD_Methodology_v0.3.html`, and `methodology/sections.json` is regenerated from it.

## What changes in the repository's own rules, once signed

- **[[R1]]'s appendix range.** [[R1]] (`ops/rulings.md`) indexes "the 40 sections, the 3 appendices, `§24.1` to `§24.8` and `A.1` to `A.5`", because v0.3 numbers subsections in exactly those two places. The v0.4 candidate adds `A.6` (human approval record), `A.7` (register of rules in force: entry) and `A.8` (fleet halt and resume record), and has the same 40 numbered sections with the same titles, checked heading by heading against v0.3. Once signed, the index admits `A.1` to `A.8`. [[R1]] is not edited: `ops/rulings.md` is closed to new entries ([[R30]]), and this ruling restates it.
- **The anchor defects.** `ops/methodology-anchor-defects.md` records that v0.3's sections 23 to 30 carry anchors `s24` to `s31` and that `s31` is duplicated. In the candidate, sections 23 to 30 carry `s23` to `s30` and no section anchor is duplicated. The record stays as written; it describes v0.3.

## What it does not decide

- **The five existing tests that v0.4 makes fail.** With the candidate in place, the whole workspace suite fails exactly five tests, each because it encodes v0.3's appendix range or the v0.3 file name: three in `crates/ori-gates` and two in `crates/ori-memory`. `CLAUDE.md` absolute rule 3 forbids modifying them without an answer. Escalation [[E-0015]] (`test_modified`) names each one and the edit proposed. This ruling authorizes none of them.
- **What the citing code must now do.** v0.4 kept every section number, so the citation gate passes while code citing a rewritten section still implements v0.3. The content-review list (ORI-T-0202) says, per changed section the code cites, what must change. It changes no code.
- **The new rules v0.4 brings**, among them tier 3, automatic tier 1, delegated merges under the revised AICD §38, approval records, the register of rules in force and fleet halt. Adopting the version adopts the guide; building each rule into the engine is batches B7 and B8 of `transition/11-ENGINE-REFACTOR.md`, not started. **For how this repository is merged, ADR-0002 as amended on 2026-09-27 stays in force until it is rewritten (ORI-T-0219) and accepted.**

## The tickets that carry it out

| Work | Ticket | State |
|---|---|---|
| Replace the HTML, regenerate the index, point the index's source at it | ORI-T-0201 | Branch `feat/ORI-T-0201-methodology-v0.4`; blocked on [[E-0014]] and [[E-0015]] |
| Content-review list | ORI-T-0202 | Opened 2026-12-01 |
| `spec/agents/CLAUDE.md` and the `spec/README.md` methodology row name the v0.4 file | ORI-T-0220 | Allocated; documentation role; merges with ORI-T-0201 |
| Root `CLAUDE.md` regenerated from it | ORI-T-0221 | Allocated; paired with ORI-T-0220 |
| Templates A.6, A.7 and A.8 in `templates/` | ORI-T-0223 | Allocated |
| ADR-0002 rewritten against v0.4 §38 | ORI-T-0219 | Allocated |

## Signature

Not signed. The operator signs by writing "Signed by the operator" and the date on this line, or overrules the ruling in writing, in the pull request that carries this file.
