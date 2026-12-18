# AI PRD · Juno

> Module 3 · Harness / AI PRD. The AI product requirements doc specifying all six harness surfaces, built with the **M3 · AI PRD Builder** (archetype and starting settings from the **M3 · Harness Architecture Decider**). Filled in from the harness sketch in `03-harness-prd/harness-sketch.md`. Items marked _TBD_ are not yet decided.

## Problem & user

Product managers at RocketShip receive raw product signals from many places at once: customer interviews, support tickets, executive requests, sales call notes, and Slack threads. Each one is unstructured, and none is scored against the strategic priority framework or checked against committed roadmap work and engineering capacity. The result is that conflicts surface in sprint planning rather than before it, and customer or prospect claims can outrun what the roadmap supports.

The user is a product manager who reviews these signals and decides what to act on. Juno serves that PM.

## The harness

| Surface | Specification |
|---|---|
| 01 Context | Strategy one-pager (P0 to P3 framework), quarterly roadmap, engineering capacity note, sales pipeline snapshot, raw signals (interviews, support tickets, executive email, CRM call notes, Slack). Individual names, contact details, and customer account numbers excluded. Fails loudly on an unreachable source. |
| 02 Tools | read_signals, read_roadmap, read_capacity, read_pipeline (read); draft_insight, draft_opportunity_brief (draft). No send, roadmap/Jira/CRM write, or individual-contact tools. |
| 03 Loop | Turn ceiling 5 per request. Escalates to the PM on any P0 signal, any customer or prospect claim not matching the roadmap, or any request that conflicts with a pod marked blocked. Latency and cost target _TBD_. |
| 04 Memory | Within a run: the current signal set. Per PM: saved drafts, 30-day expiry (provisional). Strategy, roadmap, and capacity are read fresh and not stored. PM edits outrank earlier model output. |
| 05 Permissions | read: auto · draft: auto (PM workspace only, never sent) · write: confirm · send: blocked |
| 06 Verification | Every insight cites at least one source. Priority labels match the P0 to P3 definitions. Stated conflicts are checked against the roadmap and capacity note before display. Failing insights are shown with an "unverified" flag and the reason. |

## 01 Context · Data Requirements

- **Required sources:** Product strategy one-pager; Product quarterly roadmap (Q3 committed, Q4 planned); Engineering capacity note (per-pod availability and blockers); Sales pipeline snapshot (at-risk renewals, deal blockers, claims made to prospects); raw signals from customer interviews, support tickets, executive email, CRM call notes, and Slack threads.
- **Deliberate exclusions:** Individual names, contact details, and personal remarks in transcripts and tickets (Juno works at segment or account level, with source references). Customer account numbers. Credentials and production data. These are excluded to limit personal data in outputs and to keep the sources at the level a PM needs.
- **SLA of truth:** Each source is re-read at the start of every run. Owners update roadmap and capacity each quarter, so a change reaches Juno's answers on the next run.
- **When a source is unreachable:** Fail loudly. Juno names the missing source in its output and does not fill the gap from memory.

## 02 Tools · System Capabilities

- **The verb list:**
  - `read_signals` (read): fetch raw signal items by source and date.
  - `read_roadmap` (read): fetch committed and uncommitted initiatives with priority and owner.
  - `read_capacity` (read): fetch per-pod availability and stated blockers.
  - `read_pipeline` (read): fetch flagged deals, renewals, and claims made to prospects.
  - `draft_insight` (draft): write one structured insight with source citations, priority, and sentiment.
  - `draft_opportunity_brief` (draft): assemble insights into a draft brief for PM review.
- **Deliberate omissions:**
  - No send tool. Juno cannot message customers, prospects, or executives, because an outbound message from an AI is a decision for a human.
  - No roadmap, Jira, or CRM write tool. The team records decisions in its own systems, so Juno's output is never the record of a decision.
  - No tool that reads individual contact records. Account-level context is enough for the PM's decisions.

## 03 Loop · AI Costs & Latency

- **Turn ceiling:** 5 turns per request.
- **Escalation trigger:** Juno stops and hands back to the PM on any P0 signal; any claim made to a customer or prospect that does not match the roadmap; or any conflict between a request and a pod marked blocked. The conflict is named in the hand-back.
- **Latency and cost target:** _TBD (to be set by the PM and engineering)._

## 04 Memory · Data Requirements

- **What persists, at what scope:**
  - Turn scope: the current signal set, for the length of a run.
  - User scope: saved drafts in the PM's own workspace.
  - Strategy, roadmap, and capacity are not stored by Juno. They are read fresh from their owners each run.
- **Expiry:** Signal set expires at the end of the run. Saved drafts expire after 30 days (provisional).
- **Write rules:** A PM's edit or rejection of a draft outranks the model's earlier version. Roadmap and capacity facts always come from the source, never from a remembered value.

## 05 Permissions · AI Risks & Mitigations

| Side-effect class | Tier |
|---|---|
| read | auto |
| draft | auto (saved only in the PM's own workspace; never sent) |
| write | confirm (any change to a shared document needs PM approval) |
| send | blocked |

**Justification:** Reads are auto because they cannot change any system and the PM can see what was read. Drafts are auto because they are saved only in the PM's workspace and do nothing until a human acts on them. Writes are confirm because a change to a shared document affects other people and is hard to undo cleanly. Sends are blocked because a message to a customer, prospect, or executive is outward-facing and cannot be recalled, and the claims it could make may commit the company to things it has not scoped.

## 06 Verification · AI Testing & Measurement

- **The check before output ships:** Every insight cites at least one source. Each priority label matches the P0 to P3 definitions in the strategy one-pager. Each stated conflict is checked against the roadmap and the capacity note before it is shown.
- **Failure behaviour:** An insight that fails a check is shown with an "unverified" flag and the reason. It is never silently dropped.

## Eval plan

_Stub. Module 5 fills this in: the human eval rubric in `05-evals/human-rubric.md`, with its pass bar._

## Out of scope

- Any capability not in the verb list: sending messages to customers, prospects, or executives; writing to the roadmap, Jira, or CRM; reading individual contact records.
- Any action tiered `blocked`: sending any message on the team's behalf.
- Deciding the roadmap or assigning work. Juno surfaces conflicts; the PM decides.
