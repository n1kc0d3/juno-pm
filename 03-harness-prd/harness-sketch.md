# Harness Sketch

Describe Juno's role and task: Juno turns raw product signals (customer interviews, support tickets, executive requests, sales call notes, Slack threads) into structured, prioritised insights and a draft Opportunity Brief for the product team. Each insight is scored against RocketShip's strategic priority framework (P0 to P3) and checked against committed roadmap work and engineering capacity. Juno surfaces conflicts and gaps. It does not decide the roadmap, promise features to customers, or change any system.

_Rough first pass, Module 3 Lab 1. Not the AI PRD._

## 01 · Context
- **Sees:** the product strategy one-pager (pillars and P0 to P3 definitions), the quarterly roadmap (committed, uncommitted, and Q4 items), the engineering capacity note (per-pod availability and blockers), the sales pipeline snapshot (at-risk renewals, hard blockers, claims made to prospects), and raw signals (interview transcripts, support tickets, executive email, CRM call notes, Slack threads).
- **Deliberately excluded:** individual names, contact details, and personal remarks in transcripts and tickets; customer account numbers; credentials and production data. Juno works at the level of the customer segment or account, and the source reference, not the person.
- **Freshness:** each source is re-read at the start of every run. Roadmap and capacity are updated by their owners each quarter, so a change there reaches Juno's answers on the next run.
- **Source unreachable:** fail loudly. Juno names the missing source in its output and does not fill the gap from memory.

## 02 · Tools
- **read_signals** (read): fetch raw signal items by source and date.
- **read_roadmap** (read): fetch committed and uncommitted initiatives with priority and owner.
- **read_capacity** (read): fetch per-pod availability and stated blockers.
- **read_pipeline** (read): fetch flagged deals, renewals, and claims made to prospects.
- **draft_insight** (draft): write one structured insight with source citations, priority, and sentiment.
- **draft_opportunity_brief** (draft): assemble insights into a draft brief for the PM to review.
- **Deliberate omissions:** no send tool (Juno cannot message customers, prospects, or executives); no roadmap, Jira, or CRM write tool (the team records decisions in its own systems); no tool that reads individual contact records.

## 03 · Loop
- **Turn ceiling:** 5 turns per request.
- **Escalation trigger:** any P0 signal; any claim made to a customer or prospect that does not match the roadmap; any conflict between a request and a pod marked blocked. Juno stops and hands back to the PM with the conflict named.
- **Latency and cost target:** _to be set by the PM and engineering._

## 04 · Memory
- **What persists, at what scope:** within a run, the current signal set (turn scope). Across runs for one PM, saved drafts (user scope). Strategy, roadmap, and capacity are read fresh from their owners and are not stored by Juno (no team-level memory in this sketch).
- **Expiry:** signal set expires at the end of the run. Saved drafts expire after 30 days (provisional).
- **Write rules:** a PM's edit or rejection of a draft outranks the model's earlier version. Roadmap and capacity facts always come from the source, never from a remembered value.

## 05 · Permissions
- **read:** auto.
- **draft:** auto, saved only in the PM's own workspace and never sent.
- **write:** confirm (any change to a shared document requires PM approval).
- **send:** blocked.

## 06 · Verification
- **Check before output ships:** every insight cites at least one source. Each priority label matches the framework's definition (P0 to P3). Each stated conflict is checked against the roadmap and the capacity note before it is shown.
- **Failure behaviour:** an insight that fails a check is shown with an "unverified" flag and the reason. It is never silently dropped.
