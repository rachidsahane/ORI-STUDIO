# R53. AI providers are a setting of their own, open to any agent runtime, model API or self-hosted model

| | |
|---|---|
| Ruling | R53 |
| State | **Awaiting the operator's signature.** Drafted by the lead on 2026-12-01. Not in force until signed |
| Tier | 2: it changes the stack ADR (`spec/adr/ADR-0001-stack.md`) and the identity rule it enforces |
| Made by | The operator, in session, 2026-11-30 (D-04), quoted below from `transition/00-README.md` section 2. Recorded by the lead on 2026-12-01 |
| Follows | [[R51]]; `transition/07-PROVIDERS.md`; [[R33]], [[R39]], [[R44]], which this ruling does not change |
| Register entry | Not made; see [[R51]] |

## The decision

D-04, 2026-11-30: "that should be a setting on it's own where users can connect their different AI for the OS to use them ,it may be agents like Claude, chatgpt etc or their own poster LLM they want to connect to the system"

"Poster LLM" is quoted as given. `transition/01-VISION.md` and `07-PROVIDERS.md` read it as a self-hosted model. That reading is the drafter's, and the operator confirms or corrects it at signature.

## What it decides

1. Providers are their own settings area. The user connects them; the product ships none and requires no particular one.
2. A provider may be an agent runtime (the operator names Claude and ChatGPT), a model API, or a model the user runs themselves.
3. Read with [[R61]] (D-17): **one provider is enough to start.** This is a deliberate departure from the guide, not a reading of it. AICD §7 does not advise a different family; in v0.3 and in the v0.4 candidate alike it states "AICD requires that the lead/reviewer run on a different model family than the coders it reviews", and its v0.4 exception covers a lead review that cannot run on another family "(quota, outage, tooling)", recorded on the pull request and compensated "by an additional independent reviewer or by a human reading the diff". Ori OS makes the requirement a default under D-16: with one family connected, the system records the exception and adds that compensation on every review. `transition/07-PROVIDERS.md` section 4 and `14-RISKS.md` risk 14 call §7 advice, which is wrong, and are corrected by the documents that carry this ruling.

## What it changes, once signed

`spec/adr/ADR-0001-stack.md` states "A lead identity and the coders it reviews never share a model family, and the check is enforced at identity creation, not at review time", and the product enforces that at `broker.identity.create` (ORI-T-0028, ORI-T-0108). Under this ruling and [[R61]], that refusal becomes a default with a recorded exception. **That is an amendment of ADR-0001, and no code changes until it is accepted.** It is ORI-T-0218, raised under trigger `adr_area` when it is worked. Until then the broker keeps refusing a lead that shares its coders' family, because that is what the accepted ADR says.

## What it does not change

- [[R33]], [[R39]] and [[R44]] record which models **this build session** runs: the lead session on Claude Opus 5.5, coders on Claude Sonnet 5.5 or Haiku 5.5. They are about how this repository is built, not about what the product allows. `transition/12-SPEC-CHANGES.md` section 2 says they "describe a state that `07` now allows". That is a statement about the product, and it changes nothing in those rulings. They stay as written, and no pull request report claims SO-1 of ADR-0002 as satisfied.
- Where the provider registry lives in the engine, how chains are ordered and how quotas are tracked. Those are ADR-0006 (ORI-T-0207), and the engine work is batch B9 of `transition/11-ENGINE-REFACTOR.md`, not started.
- Whether a self-hosted model may run on the fleet node. Question Q11 of `transition/15-DECISIONS.md` (no) is carried by [[R60]].

## The tickets that carry it out

| Work | Ticket | State |
|---|---|---|
| ADR-0006, the provider registry | ORI-T-0207 | Opened, not started |
| ADR-0001 amended: the family rule as a default with a recorded exception | ORI-T-0218 | Allocated; worked after the brief |
| Brief principle 3 extended to self-hosted models | ORI-T-0204 | Opened 2026-12-01 |
| Provider registry in the engine | None yet | Batch B9, not ticketed |

## Signature

Not signed. The operator signs by writing "Signed by the operator" and the date on this line, or overrules the ruling in writing, in the pull request that carries this file.
