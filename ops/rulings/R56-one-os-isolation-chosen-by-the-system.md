# R56. One OS and one installer; the system, not the user, chooses how agents are isolated

| | |
|---|---|
| Ruling | R56 |
| State | **Awaiting the operator's signature.** Drafted by the lead on 2026-12-01. Not in force until signed |
| Tier | 2: it changes the isolation model, which `spec/RISK_MAP.md` tiers at 2 (`crates/ori-runtime/src/container.rs, injector.rs`) |
| Made by | The operator, in session, 2026-12-01 (D-08), quoted below from `transition/00-README.md` section 2. Recorded by the lead on 2026-12-01 |
| Follows | [[R51]], [[R55]]; `transition/08-OS-IMAGE.md` section 5; [[R36]], which this ruling does not close |
| Register entry | Not made; see [[R51]] |

## The decision

D-08, 2026-12-01: "I just want a single OS someone may install as it's main OS"

## What it decides

1. There is one OS and one installer. There is no separate server edition and desktop edition.
2. How strongly agents are isolated is decided by the system from the machine it finds. The user is not asked to choose a sandbox technology. The operator's words state the first point directly. The second is `transition/00-README.md`'s reading of D-08 ("isolation is chosen by the system, not by the user"), and the operator confirms or corrects it at signature.

## What it does not decide

- **Which sandbox levels exist and how they are detected.** `transition/08-OS-IMAGE.md` section 5 proposes microVM, then gVisor, then user-only. `transition/10-TOOLS.md` section 5 marks the microVM row, the gVisor row and every OS control row as **To verify**. Spike S1 tests them. ADR-0009 (ORI-T-0210) is therefore written "proposed". `transition/12-SPEC-CHANGES.md` section 4 says the same.
- **Whether the container path is removed.** `transition/11-ENGINE-REFACTOR.md` section 7 proposes replacing Docker or Podman as the default isolation and keeping the container path as a development fallback. Removing code is destructive work under `CLAUDE.md` absolute rule 10. It starts with a discovery stage that changes nothing and stops for the operator's decision. Nothing is removed by this ruling.

## What it does not close

`transition/08-OS-IMAGE.md` section 6 says the per-user network rules close [[R36]] ("egress now, provider-only later") and its ticket ORI-T-0110. **They do not close it today, and this ruling does not.** The module `ori.network` does not exist, and its row in `transition/10-TOOLS.md` section 5 is To verify. [[R36]] and ORI-T-0110 stay open until a network control exists and is proven on a planted defect, the rule `spec/CI_CD.md` section 1 sets for every gate. They are closed then, by a ruling that cites that proof.

## The tickets that carry it out

| Work | Ticket | State |
|---|---|---|
| ADR-0009, sandbox level chosen by detection, with a minimum per role | ORI-T-0210 | Opened, not started; "proposed" until S1 |
| Brief section 7 ("Agent isolation by git worktree always, and by container by default for coder agents") rewritten | ORI-T-0204 | Opened 2026-12-01 |
| The sandbox module and its tests | None | Phase C1 of `transition/13-ROADMAP.md`; no NixOS module is written in phase 0 |

## Signature

Not signed. The operator signs by writing "Signed by the operator" and the date on this line, or overrules the ruling in writing, in the pull request that carries this file.
