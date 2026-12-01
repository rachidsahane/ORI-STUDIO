# R55. NixOS is the Linux base of Ori OS

| | |
|---|---|
| Ruling | R55 |
| State | **Awaiting the operator's signature.** Drafted by the lead on 2026-12-01. Not in force until signed |
| Tier | 2: it is a stack decision, and `spec/adr/ADR-0001-stack.md` is the stack ADR |
| Made by | The operator, in session, 2026-12-01 (D-07), quoted below from `transition/00-README.md` section 2. Recorded by the lead on 2026-12-01 |
| Follows | [[R51]]; `transition/08-OS-IMAGE.md`, `transition/10-TOOLS.md` section 2 |
| Register entry | Not made; see [[R51]] |

## The decision

D-07, 2026-12-01: Chosen from the options presented ("NixOS")

The operator chose from a list the drafter presented, and the quoted word is the choice. The options presented and the drafter's reasons are in `transition/08-OS-IMAGE.md` section 1. They are not the operator's words and are not part of this ruling.

## What it decides

The Linux distribution Ori OS is built on is NixOS.

## What it does not decide

The base is decided. How it is used is not. Every row of `transition/10-TOOLS.md` section 2 that this choice rests on in practice is marked **To verify**:

| Row of `10-TOOLS.md` section 2 | Status there | Verified by |
|---|---|---|
| Install on a server over SSH | To verify | Spike S5 |
| Installer for a PC | To verify | Spike S5 |
| Secrets at rest | To verify | Not named by any spike in `13-ROADMAP.md` |
| OS tests: NixOS virtual-machine tests | To verify | Not named by any spike in `13-ROADMAP.md` |

This ruling settles none of them. ADR-0004 (ORI-T-0205) records the decision and is written **"proposed"** until spike S5 has run, because an ADR whose installer and test harness are unverified would rest on unverified claims. Two of the rows have no spike to verify them. That is a gap in the set, reported to the operator with this ruling.

## The tickets that carry it out

| Work | Ticket | State |
|---|---|---|
| ADR-0004, Ori OS is a NixOS-based distribution, Linux only | ORI-T-0205 | Opened, not started; "proposed" until S5 |
| ADR-0001 amended: Linux only, the engine as a system service, packaging through the OS | ORI-T-0218 | Allocated |
| Any NixOS module | None | Not in phase 0. The operator's instruction for this session forbids writing one |

## Signature

Not signed. The operator signs by writing "Signed by the operator" and the date on this line, or overrules the ruling in writing, in the pull request that carries this file.
