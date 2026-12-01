# R58. Ori OS is a full desktop OS with installable apps, which the agents can operate

| | |
|---|---|
| Ruling | R58 |
| State | **Awaiting the operator's signature.** Drafted by the lead on 2026-12-01. Not in force until signed |
| Tier | 2: it widens what agents can reach from a worktree and a container to apps, documents and a desktop, and SECURITY_NOTES trust boundaries change with it |
| Made by | The operator, in session, 2026-12-01 (D-10), quoted below from `transition/00-README.md` section 2. Recorded by the lead on 2026-12-01 |
| Follows | [[R51]], [[R57]]; `transition/03-DESKTOP-AND-AGENT-CONTROL.md`, `transition/04-APPS.md` |
| Register entry | Not made; see [[R51]] |

## The decision

D-10, 2026-12-01: "I want a linux OS where I will be able to install app inside, my bots will be able to access all of them, create documents and everything [...] we may have a native app to visualize the state of the agents, workflow, project etc, but it's first of all a full OS manipulable by the agents fully"

The elision "[...]" is in the record in `transition/00-README.md`. It is quoted as recorded.

## What it decides

1. Ori OS is a full desktop operating system in which apps can be installed.
2. The agents can use the installed apps, create documents and do general computer work, not only software work.
3. It is "first of all" an OS the agents can operate. The native app of [[R57]] comes second.

## How "fully" is read, and who decided that reading

D-10 asks for an OS "manipulable by the agents fully". AICD §17 gives every agent the least access its role needs, and check C5 of `transition/05-METHODOLOGY-PACK.md` section 6 locks that. The two are reconciled in `transition/03-DESKTOP-AND-AGENT-CONTROL.md` section 8: full control inside each agent's own desktop, within its role; changes to the machine itself through a ticket on the OS configuration, at tier 2; nothing the core forbids. **That reading is the drafter's, confirmed under delegation D-12** (question Q1 of `transition/15-DECISIONS.md`, carried by [[R60]]), and not the operator's own words. It is put to the operator here: signing this ruling with Q1 signed in [[R60]] adopts it, and overruling Q1 reopens it.

## What it does not decide

- **How agents see and act on apps.** Recommendations P-01 to P-04 (GNOME, headless agent desktops, files then app interfaces then the screen, Flatpak) are carried by [[R60]]. `transition/10-TOOLS.md` marks the agent-desktop compositor, virtual input, the live view, shell extensions, Flatpak and per-role app groups as **To verify**. ADR-0007, ADR-0008 and ADR-0011 are therefore written "proposed".
- **The order.** Performance decision PD-10 (`transition/15-DECISIONS.md` section 5) ships terminal-only agents first and graphical work in phase C3. That is [[R60]].

## The tickets that carry it out

| Work | Ticket | State |
|---|---|---|
| ADR-0007, GNOME for the human desktop, a headless compositor per agent | ORI-T-0208 | Opened, not started; "proposed" until spike S2 |
| ADR-0008, agents operate apps in three levels; the graphical level is one MCP tool set | ORI-T-0209 | Opened, not started; "proposed" (virtual input is To verify) |
| ADR-0011, apps through Flatpak, granted per role | ORI-T-0212 | Opened, not started; "proposed" until spike S3 |
| ADR-0015, the "desk task" ticket category, as a Change Proposal | ORI-T-0216 | Opened, not started |
| SECURITY_NOTES: text on a screen steering an agent, apps as attack surface, takeover | None | Not ticketed; after the brief, in the order of `transition/12-SPEC-CHANGES.md` section 1 |
| `ori-desktop`, `ori-apps` | None | Batch B12; the operator's instruction for this session forbids starting it |

## Signature

Not signed. The operator signs by writing "Signed by the operator" and the date on this line, or overrules the ruling in writing, in the pull request that carries this file.
