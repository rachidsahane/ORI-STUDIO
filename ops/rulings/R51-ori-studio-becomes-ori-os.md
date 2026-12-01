# R51. Ori Studio becomes Ori OS, a Linux distribution installable as a main OS and deployed mainly on always-on machines

| | |
|---|---|
| Ruling | R51 |
| State | **Awaiting the operator's signature.** Drafted by the lead on 2026-12-01. Not in force until signed. Nothing may cite it as decided before then |
| Tier | 2: it rewrites the brief, the foundation document every other document derives from |
| Made by | The operator, in session, 2026-11-30 (D-01, D-02), quoted below from `transition/00-README.md` section 2. Recorded by the lead on 2026-12-01 |
| Follows | `transition/` (proposal set read against commit `3663b07`), `transition/12-SPEC-CHANGES.md` section 2 |
| Register entry | Not made. The register of rules in force (AICD §29 in v0.4) does not exist in this repository; ORI-T-0223 brings its template |

## The decision

D-01, 2026-11-30: "I want to upgrade it, from a simple IDE into an OS, I think doing one from scratch may be difficult, let's just say a linux distribution"

D-02, 2026-11-30: "I want an Os installable as a main OS, but I want it to be mainly deployed on VPS for it to be working non stop"

## What it decides

1. The product changes form. It is no longer a desktop workspace and CLI on three operating systems (`spec/PROJECT_BRIEF.md` sections 3 and 7). It is an operating system, built as a Linux distribution rather than from scratch.
2. The distribution can be installed as a machine's main operating system.
3. Its main deployment is an always-on machine, so that the fleet works without stopping. The operator's words name a VPS. D-14 and D-15 (ruling [[R60]]) later make one PC enough and make a PC the first install; that is the first install, and it does not withdraw "mainly deployed" on always-on machines.

## What it does not decide

- Which Linux base. That is [[R55]] (NixOS).
- Whether the cross-platform desktop application survives. That is [[R57]].
- The names "Ori OS", "Ori Console" and "Ori engine", the retirement of "Ori Studio" and the repository rename. Those are question Q8 of `transition/15-DECISIONS.md`, carried by [[R60]].
- Anything about the engine's code. The engine is unchanged by this ruling. `transition/11-ENGINE-REFACTOR.md` is a proposal, and its batches B3 onward are not started in this phase.

## The contradiction it creates, and which document is corrected first

`spec/PROJECT_BRIEF.md` states "This is the one document every human reads in full before anything else exists. Everything else in the specification derives from it. If a later document contradicts this one, this one is corrected first, deliberately, and the other regenerated." Once signed, this ruling contradicts brief sections 3, 4 (principles 6 and 9), 6 (the distribution bullet and the non-goals), 7 (the fixed constraints) and 8. The brief is therefore corrected first, by ORI-T-0204. Every other specification document keeps its current text until the brief is approved, and is then regenerated in the order of `transition/12-SPEC-CHANGES.md` section 1.

## The tickets that carry it out

| Work | Ticket | State |
|---|---|---|
| PROJECT_BRIEF version 0.2, from `transition/01-VISION.md` | ORI-T-0204 | Opened 2026-12-01; draft on `spec/ORI-T-0204-project-brief-v0.2` |
| ADR-0004, Ori OS is a NixOS-based distribution, Linux only | ORI-T-0205 | Opened, not started |
| ARCHITECTURE, ROADMAP, RISK_MAP, SECURITY_NOTES, ENV_SETUP, and every later document | None yet | Not ticketed. They are ticketed after the brief is approved, at the batch planning of phase 0's documentation batch. Listed here so this ruling does not read as having done them |

## Signature

Not signed. The operator signs by writing "Signed by the operator" and the date on this line, or overrules the ruling in writing, in the pull request that carries this file.
