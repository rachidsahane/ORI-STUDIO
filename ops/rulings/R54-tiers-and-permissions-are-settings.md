# R54. Tier rules and which agents may do what are editable in settings, within the core

| | |
|---|---|
| Ruling | R54 |
| State | **Awaiting the operator's signature.** Drafted by the lead on 2026-12-01. Not in force until signed |
| Tier | 2: it moves the permission matrix and the tier rules, today fixed in tier 2 code, into data a user edits |
| Made by | The operator, in session, 2026-12-01 (D-05), quoted below from `transition/00-README.md` section 2. Recorded by the lead on 2026-12-01 |
| Follows | [[R52]], [[R61]]; `transition/05-METHODOLOGY-PACK.md`, `transition/06-SETTINGS.md` |
| Register entry | Not made; see [[R51]] |

## The decision

D-05, 2026-12-01: "the tier permission should be something editable in settings and which bots have authorization on what"

## What it decides

1. The rules of each risk tier are a setting.
2. Which agent role may do what is a setting.
3. Both are edits to parameters in the sense of D-06 ([[R52]]). They are bounded by the core ([[R61]]). In `transition/05-METHODOLOGY-PACK.md` section 6, the checks that bound them are C5 (least access, no production access for a role that writes code), C7 (tiers ordered, each including the lower ones' requirements), C8 (the upper tiers need a human approval), C9 (humans hold permission changes), C10 (a human approval is the human's own words, attributed, scoped and bound) and C12 (a newly connected project starts at the strictest settings). `transition/06-SETTINGS.md` section 4 names C7 to C10 as the checks that lock the tier rules. A setting that fails one of them does not load under the AICD name.

## What it does not decide

- **What a save does, step by step.** `transition/06-SETTINGS.md` section 5 proposes a pipeline: the core checks, a diff of who gains and loses what, the human's approval in their own words, a register entry, regeneration of every enforcement point, and the forbidden-action test with rollback if it fails. Those are design proposals for ADR-0005 (ORI-T-0206) and for batch B3, not decisions.
- **This repository's own tiers.** `spec/RISK_MAP.md` stays the authority on the tier of every path in this repository, and ADR-0002 stays the authority on who merges what here. A tier edited in an Ori OS settings screen is a product behavior. It is not a way to re-tier a path of this repository, which stays a decisional ticket producing an ADR (ADR-0002, "What the agents must respect"; PRD P-09).

## What it changes, once signed

- `crates/ori-core/src/permission.rs` holds one fixed table, and `RISK_MAP` tiers it at 2 ("state machines, permission function"). Moving that table to data is batch B4 of `transition/11-ENGINE-REFACTOR.md`. It is tier 2 from its first ticket, and it is not started in phase 0. The audit (ORI-T-0203) measures it first.
- Every existing test that enumerates roles or tiers stays unmodified until a `test_modified` escalation names it and the operator answers (`CLAUDE.md` absolute rule 3). The audit lists them.

## The tickets that carry it out

| Work | Ticket | State |
|---|---|---|
| Audit of every role and tier use in `crates/` | ORI-T-0203 | Opened 2026-12-01; report only |
| ADR-0005, the pack and its core checks | ORI-T-0206 | Opened, not started |
| The settings screens | None yet | Phase C2 of `transition/13-ROADMAP.md`, not ticketed |

## Signature

Not signed. The operator signs by writing "Signed by the operator" and the date on this line, or overrules the ruling in writing, in the pull request that carries this file.
