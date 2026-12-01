# R61. AICD is a guide: the core takes its approach and nothing about tools, and every tool category is an open connection point

| | |
|---|---|
| Ruling | R61 |
| State | **Awaiting the operator's signature.** Drafted by the lead on 2026-12-01. Not in force until signed |
| Tier | 2: it redefines what the core is, and with it what a fork is ([[R52]]) |
| Made by | The operator, in session, 2026-12-01 (D-16, D-17), quoted below from `transition/00-README.md` section 2. Recorded by the lead on 2026-12-01 |
| Follows | [[R52]], [[R53]], [[R59]]; `transition/16-OPEN-TOOLS.md`; `transition/05-METHODOLOGY-PACK.md` section 6 |
| Register entry | Not made; see [[R51]] |

## The decision

D-16, 2026-12-01: "AICD V04 is a guide, not a rule, a guide on the approach on which we base our core, only in the approach, not on how it uses it's tools"

D-17, 2026-12-01: "It should be an OS any dev can take, connect it apps project and start working on them, and we know everyone has his own tools, so there system should be everything but not closed to specific tools"

## What it decides

1. **AICD v0.4 is a guide to the approach.** The core of Ori OS takes the approach and nothing about how tools are used.
2. **The core is the fourteen checks C1 to C14** of `transition/05-METHODOLOGY-PACK.md` section 6, each written against what a role can do and never against a role's name, a product's name or a tool. Everything else AICD describes (which roles, how many reviewers, which documents, which test families, how a product is brought in, how the forge and CI are laid out) ships as defaults the user may change ([[R52]], [[R54]]).
3. **No tool is required.** AI providers, git hosting, CI, trackers, error tracking, analytics, messaging, deployment, tools for agents, apps, app sources, secrets and the desktop are connection points (`transition/16-OPEN-TOOLS.md` section 3). One machine and one AI provider are enough to start.
4. **Two things that an earlier draft of `05` put in the core are guidance**, per `transition/05-METHODOLOGY-PACK.md` section 6: the reviewer on another model family than the agents it reviews (AICD §7), and the migration phases M0 to M5 (AICD §24). Each is on by default. When a user does without one, the system records the exception and adds the compensating review. For the first, this departs from the guide: AICD §7 states the family rule as a requirement, not as advice (see [[R53]]). For the second, the v0.4 migration rule bundles a procedure (M0 to M5) with a principle (no behavioral change before an as-built specification, a baseline and a rollback point exist), and only the procedure is moved out of the core by this point.

## What it does not decide

- **Whether C1 to C14 are the right fourteen.** They are the drafter's statement of the approach, not the operator's. Each becomes a gate only when it is proven on a planted defect (AICD §14; `spec/CI_CD.md` section 1). ADR-0005 (ORI-T-0206) records them.
- **How this repository is built.** The rules this session works under are unchanged by this ruling: `CLAUDE.md`, ADR-0002 as amended, [[R25]], [[R30]], [[R31]], [[R33]], [[R39]], [[R44]]. "AICD is a guide" is a statement about the product Ori OS. It does not loosen a rule this repository follows. Where the transition set and the repository's process disagree on how to work, the repository's process applies, and the disagreement is reported to the operator.
- **The two-adapter rule.** `transition/16-OPEN-TOOLS.md` section 3 says a slot counts as open only when a second adapter passes the same tests as the first. That is a proposal for ADR-0016 (ORI-T-0217), not part of this ruling.

## What it changes, once signed

- Brief principle 7 and the "Methodology" row of the brief's header (ORI-T-0204).
- `spec/adr/ADR-0001-stack.md`'s family refusal at identity creation becomes a default with a recorded exception. That is an ADR amendment under trigger `adr_area` (ORI-T-0218), and the broker's refusal stays in force until it is accepted.
- `CLAUDE.md` absolute rule 6 (no network call outside `ori-integrations`, `ori-runtime` and `ori-mcp`) and rule 7 (what an agent reads is data) are unchanged. `transition/12-SPEC-CHANGES.md` section 3 says the same.

## The tickets that carry it out

| Work | Ticket | State |
|---|---|---|
| ADR-0016, open connection points | ORI-T-0217 | Opened, not started |
| ADR-0005, the pack and its core checks | ORI-T-0206 | Opened, not started |
| ADR-0001 amended | ORI-T-0218 | Allocated |
| Brief principles and header | ORI-T-0204 | Opened 2026-12-01 |
| Second adapters per slot | None | Phase E2 of `transition/13-ROADMAP.md`, not ticketed |

## Signature

Not signed. The operator signs by writing "Signed by the operator" and the date on this line, or overrules the ruling in writing, in the pull request that carries this file.
