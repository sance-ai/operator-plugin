---
name: check-agent-setup
description: Use when a Sance agent seems broadly broken or freshly set up — channels not receiving/sending, CRM leads not importing or syncing, outreach not dispatching, follow-ups or reminders going out nowhere, knowledge base not answering. The readiness sweep across integration areas with the sance-ai MCP tools.
---

# Check an agent's setup (readiness sweep)

Read first: `map` (its symptom router names the documents and areas for each symptom) and
the guide the router names for the symptom: `guide/diagnose-nobody-written-to`,
`guide/diagnose-agent-silent-or-wont-stop`, `guide/diagnose-crm-stage-not-moved`,
`guide/diagnose-manager-not-told`, `guide/diagnose-tool-fails`. Each `inspect_agent` result
names its area's document in `docs_ref`; its `Check it` section explains the area's facts and
its failures without an error (`knowledge_get(docs_ref, section="check-it")`, once per area).
The guides call the HTTP API; here the same checks are read through `inspect_agent` and the
other MCP tools.

Goal: answer "is this agent wired up to actually run?" — connectivity and integration
health rather than conversational quality. Most "nothing happens" cases are one
silent gate failing early in a chain; the facts are built to expose exactly those.

## Phase 1 — orient and route

1. `knowledge_map` → the symptom router. Trust it for routing — it is maintained with the
   backend.
2. `product_overview(product_id)` → the agent, its channels (active? inbound?),
   campaigns and their statuses (product id unknown? `locate_entity(agent_id=...)`
   first — never iterate products). An agent with zero linked channels answers
   nothing, ever — check this before anything deeper.

## Phase 2 — sweep the areas

`inspect_agent` per area the router names for the symptom; for a full readiness audit, all
of them (`agent_channels`, `crm_integrations`, `outreach_campaigns`, `knowledge_base`,
`time_rules`, `schedule_and_pings`, `prepared_messages`, `agent_config`, and `ab_tests`,
`stage_triggered` when experiments or stage-triggered messages are involved). Read each
against its `Check it`. Facts often point across areas: follow the pointer, and walk a broken
chain the way the symptom's guide orders it.

`time_rules` first says which world runs the agent's follow-ups, reminders, stage messages
and give-up (`state.runs_on_time_rules`). On time rules, its `findings`, `timers`,
`pokes_waiting` and `recent_runs` are the health of all four (`time-rules#inspection-facts`),
and the ping configs, stage-triggered messages, calendar reminder steps and lead expiry are
stored and inert for this agent: not broken, whatever their facts say. `schedule_and_pings`
still gives the sending hours. On the old settings, `schedule_and_pings` and
`stage_triggered` are what runs, and `time_rules` has nothing more to say.

## When config looks fine

If every area is green but behavior is still wrong, the problem is per-dialogue, not
setup — switch to `debug-dialogue` with a concrete dialogue id. If a needed check
does not exist in any area's facts, say so explicitly ("not inspectable via MCP —
needs an engineer") instead of inferring.

## Report format

A readiness table (area → OK / broken → one-line evidence), then the broken chains in
dependency order — fix the earliest link first; downstream red often clears itself. Fixes
are described for the person to make in the dashboard.
