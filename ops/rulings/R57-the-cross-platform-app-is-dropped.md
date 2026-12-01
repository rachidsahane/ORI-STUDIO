# R57. The cross-platform desktop application is dropped; Ori Console is a native app on Ori OS only

| | |
|---|---|
| Ruling | R57 |
| State | **Awaiting the operator's signature.** Drafted by the lead on 2026-12-01. Not in force until signed |
| Tier | 2: it is a stack decision (`spec/adr/ADR-0001-stack.md`: Tauri 2 desktop shell, distribution for macOS, Windows and Linux) |
| Made by | The operator, in session, 2026-12-01 (D-09, D-10), quoted below from `transition/00-README.md` section 2. Recorded by the lead on 2026-12-01 |
| Follows | [[R51]]; `transition/09-ORI-CONSOLE.md` |
| Register entry | Not made; see [[R51]] |

## The decision

D-09, 2026-12-01: Chosen from the options presented ("Drop it")

D-10, 2026-12-01: "I want a linux OS where I will be able to install app inside, my bots will be able to access all of them, create documents and everything [...] we may have a native app to visualize the state of the agents, workflow, project etc, but it's first of all a full OS manipulable by the agents fully"

The elision "[...]" is in the record in `transition/00-README.md`. It is quoted as recorded.

## What it decides

1. There is no macOS or Windows application any more. The cross-platform Tauri desktop application of `spec/PROJECT_BRIEF.md` section 7 is dropped.
2. The view of the fleet survives as a native app that runs on Ori OS only. `transition/00-README.md` names it Ori Console.

## What it does not decide

- **The Console's technology.** Recommendation P-09 (Tauri 2 and SolidJS on Linux only, `transition/09-ORI-CONSOLE.md` section 2) is a drafter's recommendation decided under delegation D-12, and is carried by [[R60]], not here. D-09 drops the cross-platform app. Whether its stack is reused on Linux is a separate choice.
- **Removing the code.** `apps/desktop/`, the Windows named-pipe transport, and the macOS and Windows CI jobs exist today. Removing them is destructive work under `CLAUDE.md` absolute rule 10. Each removal starts with a discovery stage that changes nothing and stops for the operator's decision. The CI matrix in `.github/workflows` is tier 2 (`spec/RISK_MAP.md`, supply chain). Nothing is removed by this ruling. Until the matrix changes, the Windows checks still run and still bind every pull request.

## The tickets that carry it out

| Work | Ticket | State |
|---|---|---|
| ADR-0012, Ori Console replaces the cross-platform desktop app | ORI-T-0213 | Opened, not started |
| ADR-0001 amended: Linux only, the named pipe removed | ORI-T-0218 | Allocated |
| Brief sections 3, 4 (principles 1 and 9), 6 and 7 | ORI-T-0204 | Opened 2026-12-01 |
| Removal of the cross-platform code and CI jobs | None | Not ticketed. Discovery-first, after ADR-0012 is accepted |
| Ori Console | None | Batch B14 and phase C2. The operator's instruction for this session forbids building it |

## Signature

Not signed. The operator signs by writing "Signed by the operator" and the date on this line, or overrules the ruling in writing, in the pull request that carries this file.
