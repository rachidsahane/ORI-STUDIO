# R52. The methodology is a base the user may edit in its parameters, tooling and extensions; an edit to the core is a fork

| | |
|---|---|
| Ruling | R52 |
| State | **Awaiting the operator's signature.** Drafted by the lead on 2026-12-01. Not in force until signed |
| Tier | 2: it removes a non-goal of the brief ("Configurability exists where the methodology has parameters and nowhere else") |
| Made by | The operator, in session, 2026-11-30 (D-03) and 2026-12-01 (D-06), quoted below from `transition/00-README.md` section 2. Recorded by the lead on 2026-12-01 |
| Follows | [[R51]]; `transition/05-METHODOLOGY-PACK.md`; `transition/12-SPEC-CHANGES.md` section 2 |
| Register entry | Not made; see [[R51]] |

## The decision

D-03, 2026-11-30: "je veux que la methodology serve de base mais qu'il puisse être éditer selon la façon de travailler de l'utilisateur"

D-06, 2026-12-01: "if a user may edit the core, I don't think so, only the parameters, tooling and extensions. the core edits is allows as a fork"

## What it decides

1. The methodology is the base the product runs, and the user may adapt it to the way they work.
2. What the user may edit is named by D-06: **parameters, tooling and extensions**. The core is not editable in place.
3. Editing the core is allowed, as a fork. A fork is the user's own methodology, not AICD under another configuration.
4. What "the core" is, is not fixed by D-03 or D-06. [[R61]] fixes it, from D-16, as the approach only, expressed as the fourteen checks C1 to C14 of `transition/05-METHODOLOGY-PACK.md` section 6. This ruling and [[R61]] are read together.

## What it does not decide

- **The pack's format and location.** `transition/05-METHODOLOGY-PACK.md` and recommendation P-05 propose TOML files in the organizational repository. `transition/10-TOOLS.md` section 7 marks "Pack format: TOML files" as **To verify**. The format is therefore not decided here, and ADR-0005 (ORI-T-0206) is written "proposed" until it is verified.
- **What a fork may be called.** `transition/05-METHODOLOGY-PACK.md` section 7 says a fork may not carry the AICD name. The policy that would say so, `TRADEMARK.md`, does not exist in this repository. The v0.4 candidate HTML points to it ("The name AICD is subject to the trademark policy in TRADEMARK.md"). Writing it is the operator's, as the author of the methodology and holder of the name, and is ORI-T-0222. Until it exists, nothing in this repository states the naming rule as in force.

## What it changes, once signed

- Brief section 6, the non-goal "Being a general agent orchestration framework ... Configurability exists where the methodology has parameters and nowhere else", is reworded (ORI-T-0204). `transition/12-SPEC-CHANGES.md` section 6 proposes: "the default is AICD; a fork is the user's own methodology under its own name".
- Brief principle 7 ("The methodology document is the source of truth for the tool") is reworded around the pack (ORI-T-0204), with [[R59]].
- The engine is not changed by this ruling. The pack crate `ori-pack` is batch B3 of `transition/11-ENGINE-REFACTOR.md` and is not started in phase 0.

## The tickets that carry it out

| Work | Ticket | State |
|---|---|---|
| Brief non-goal and principle 7 | ORI-T-0204 | Opened 2026-12-01 |
| ADR-0005, the methodology as a data pack with a locked core | ORI-T-0206 | Opened, not started; "proposed" until the format is verified and `TRADEMARK.md` exists |
| `TRADEMARK.md` | ORI-T-0222 | Allocated; the text is the operator's |
| `ori-pack` and the core checks | None yet | Batch B3, not ticketed until the audit (ORI-T-0203) sizes it |

## Signature

Not signed. The operator signs by writing "Signed by the operator" and the date on this line, or overrules the ruling in writing, in the pull request that carries this file.
