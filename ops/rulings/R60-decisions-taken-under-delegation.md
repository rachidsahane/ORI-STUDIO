# R60. The decisions of `transition/15-DECISIONS.md`, taken under delegation D-12: Q1 to Q12, P-01 to P-10, PD-01 to PD-15

| | |
|---|---|
| Ruling | R60 |
| State | **Awaiting the operator's signature, item by item.** Drafted by the lead on 2026-12-01. No item is in force until the operator signs it. Each item may be signed or overruled on its own |
| Tier | 2: several items change the merge path, the isolation model and the stack |
| Made by | **Not by the operator.** The items were decided by Claude on the operator's delegation D-12, as `transition/15-DECISIONS.md` section 1 states ("Decided by Claude, on the operator's delegation. Each decision stays the operator's to overrule, and none is a ruling until the operator signs it"). The operator's own words below are the delegation and four answers that corrected or settled items. Recorded by the lead on 2026-12-01 |
| Follows | [[R51]] to [[R59]], [[R61]]; `transition/14-RISKS.md`, `transition/15-DECISIONS.md` |
| Register entry | Not made; see [[R51]] |

## The operator's words

D-11, 2026-12-01: "we'll open the work for the ruling, and we're not executing anything now but restructuring everything to start moving from Ori studio to Ori OS"

D-12, 2026-12-01: "take the best decisions from RISKS in order to have the best performance possible"

D-13, 2026-12-01: "Yes, Forego as the default for me, but for the OS, users may connect their GitHub or any other git tool"

D-14, 2026-12-01: "Why 3 machines ? if a user install it on it's PC, won't it work ??"

D-15, 2026-12-01: "we're not working on what I have but what should be possible on the OS" and "what I want is my full OS to be ready, I will first install it on a PC to see"

D-11 is how the whole transition set is to be read: restructure, execute nothing. D-12 is a delegation, not a decision. A delegated decision is still not the operator's own words, and AICD §17 makes an agent's statement that a human approved something no approval. That is why every item below waits for the operator's signature.

## The items

"Rests on" names a row of `transition/10-TOOLS.md` marked **To verify**, or a spike of `transition/13-ROADMAP.md`. An item that rests on one is decided as a direction only. The ADR that records it is written "proposed" and is accepted only after its spike.

### Answers to the open questions (section 3 of 15)

| # | Decided under D-12 | Rests on, or conflicts with | Signed |
|---|---|---|---|
| Q1 | "Fully operable" read as in `03` section 8: full control inside each agent's own desktop, machine changes through tickets | See [[R58]] | |
| Q2 | GNOME as the default human desktop of the first release; the desktop is a slot | Remote login is "Checked" in `10` section 3; the shell extensions are To verify; spike S4 | |
| Q3 | A "desk task" fast lane: a new category, tier 0 by default, raised automatically if it touches anything outside | It is a fifth ticket category, so it is a Change Proposal under AICD §29 before it is anything else (ADR-0015, ORI-T-0216) | |
| Q4 | Messaging is an open slot; the first two adapters built are Telegram and WhatsApp | Build order, not a requirement ([[R61]]). `10` section 8 marks it "Decided (D-12)", where that table's legend reserves "Decided" for the operator's own choices | |
| Q5 | Git hosting is an open connection; Forgejo is the operator's own default and can run locally (D-13) | The local Forgejo packaging is To verify (`10` section 8) | |
| Q6 | The first machine is the operator's PC as its main OS (D-15); hardware virtualization preferred for an always-on node | Spike S1 | |
| Q7 | The operator's lead session executes, under the repository's ticket process, with coders as [[R39]] and [[R44]] organize it | None. It is how this session works today | |
| Q8 | Ori OS, Ori Console, Ori engine; "Ori Studio" retired; the repository renamed, with a redirect | Renaming the GitHub repository is outward-facing and hard to reverse. Signing this item does not rename it; the operator does that, at a time they choose | |
| Q9 | Automatic tier 1, with tier 0, as AICD §38 describes for a single operator; a post-merge audit sampled at one change in ten to start | **Conflicts with how this repository merges today.** ADR-0002 as amended on 2026-09-27 governs, and nothing changes until ADR-0014 (ORI-T-0215) and the rewritten ADR-0002 (ORI-T-0219) are accepted | |
| Q10 | No team on one node in the first release; one login per person kept in the design | None | |
| Q11 | No self-hosted model on the fleet node | None | |
| Q12 | The brief's "what would make it fail" rewritten and kept as a standing warning | ORI-T-0204 | |

### The drafter's recommendations (section 4 of 15)

| # | Decided under D-12 | Rests on, or conflicts with | Signed |
|---|---|---|---|
| P-01 | GNOME as the default human desktop | As Q2 | |
| P-02 | A lightweight headless compositor per agent desktop, started on demand, with a warm pool of one | The compositor, virtual input and the live view are To verify (`10` sections 3 and 4); spike S2 | |
| P-03 | Files and commands first, app interfaces second, the screen last | None | |
| P-04 | Apps through Flatpak, access granted per role | Both rows of `10` section 6 are To verify; spike S3 | |
| P-05 | The pack as TOML files in the organizational repository | **`10` section 7 marks the pack format To verify, while `15` section 4 marks P-05 "Decided" with no spike.** No spike in `13` covers it | |
| P-06 | Roles and tiers as data, the core protected by a validator, compiled once at load | Sized by the audit, ORI-T-0203 | |
| P-07 | The sandbox chosen by detection: microVM where possible, gVisor otherwise, a minimum per role | Both sandbox rows of `10` section 5 are To verify; spike S1 | |
| P-08 | One machine by default; fleet, forge and runner node roles as an option | None | |
| P-09 | Ori Console on Tauri 2 and SolidJS, Linux only | ADR-0001, amended (ORI-T-0218) | |
| P-10 | Remote desktop over a private network only | Spike S4 | |

### Performance decisions (section 5 of 15)

| # | Decided under D-12 | Rests on, or conflicts with | Signed |
|---|---|---|---|
| PD-01 | One machine is the default and runs the whole system (D-14); a local forge and runners kept apart by storage quotas and resource limits | The CI-runner row of `10` section 8 is To verify | |
| PD-02 | A machine with hardware virtualization preferred; a rented virtual server works at the weaker sandbox level | Spike S1 | |
| PD-03 | Runners sized on measured throughput; obsolete runs cancelled; build caches shared | Spike S6 | |
| PD-04 | The operator approves only what changes what users get. Tier 0 and 1 merge automatically. Tier 2 and 3 merges are delegated to the agent reviewers per product and stay inert until the operator approves deployment or activation | **Conflicts with ADR-0002 as amended on 2026-09-27 and with the operator's instruction for this session ("I merge tier 2 myself").** For this repository the operator merges every tier 2 pull request until ADR-0002 is rewritten (ORI-T-0219) and accepted, and the operator withdraws that instruction in their own words | |
| PD-05 | Work-in-progress limits from the measured capacity of review and CI | Spike S6 | |
| PD-06 | Two provider families recommended, not required; chains ordered by calibration results | [[R53]], [[R61]] | |
| PD-07 | The pack validated and compiled once at start or on save | None | |
| PD-08 | The graphical level reachable only by roles the pack gives a desktop | None | |
| PD-09 | Agent desktops on demand, from a warm pool of one, limited by memory pressure | Spike S2 | |
| PD-10 | Terminal-only agents first; graphical work in phase C3 | None | |
| PD-11 | The lead role split by product area when review time sets the pace | None | |
| PD-12 | Roles with irregular load in shared pools across products | None | |
| PD-13 | Monitoring agents report changes of state only | None | |
| PD-14 | The metrics of AICD §21 recorded from the first boot; every limit set from them | None | |
| PD-15 | Working copies, caches and the event log on fast local storage | None | |

## The tickets that carry it out

The items name work across every phase of `transition/13-ROADMAP.md`. Phase 0 work is ticketed now: ORI-T-0204 (brief), ORI-T-0205 to ORI-T-0217 (ADR-0004 to ADR-0016), ORI-T-0218 (ADR-0001 amended), ORI-T-0219 (ADR-0002 rewritten). **Everything after phase 0 is not ticketed.** It is ticketed at each phase's batch planning, after the audit (ORI-T-0203) sizes it, and nothing in this ruling describes it as started.

## Signature

Not signed. The operator signs each item by writing "Signed" or "Overruled" in its row, or signs the whole ruling by writing "Signed by the operator" and the date on this line, in the pull request that carries this file.
