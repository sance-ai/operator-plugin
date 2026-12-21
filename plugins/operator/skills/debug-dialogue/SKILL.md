---
name: debug-dialogue
description: Use when investigating a specific Sance dialogue — why the bot replied the way it did, why it didn't escalate to a human, why a ping/follow-up or reminder never fired (or fired), why the dialogue is on the wrong tree node or stage. Timeline-first debugging with the sance-ai debug_dialogue tool.
---

# Debug one dialogue

Read first: `results` (reading one dialogue, following one turn, message statuses, lead
events), `guide/diagnose-agent-silent-or-wont-stop`, and the document of the mechanism the
question is about (`state-tree`, `schedules-and-follow-ups`, `time-rules`, `handoff`, `rag`),
its `Check it` section (`knowledge_get(id, section="check-it")`). They explain how the platform
works; this skill is how to read one dialogue's record through the MCP tools.

Goal: reconstruct what actually happened in one dialogue and name the cause with
evidence. The dialogue id comes from the dashboard; if the product id is unknown,
resolve it with `locate_entity(dialogue_id=...)` — one call, never a product search.

## The method: timeline first, prompts last

1. **First fetch — as a file**: `export_dialogue(product_id, dialogue_id)` (all
   sections, `include_instructions=false`) returns a one-shot link;
   `curl -sf -o .sance/<suggested_path> "<url>"` (`.sance/` in `.gitignore`; if curl
   fails, ask for a new link). Then query the file with `jq` instead of reading it
   whole — e.g. `jq '.legend.not_persisted'`, `jq '.lead_events[] | {created_at,
   scope, t: .event.event_type, d: .event.event_data}'`, `jq '.escalation'`,
   `jq '[.events[] | {event, at, llm_type, side, id}]'`. Read the `legend` first — it
   defines every event type, the link fields, and (critically) `not_persisted`: the
   things unknowable after the fact. Never assert a cause from that list.
   (No shell? Fall back to `debug_dialogue` with a narrow `sections` list, e.g.
   `["lead_events", "escalation"]`.)
2. **Build the timeline**: lead_events give you mutes (with reasons), stage changes,
   tree moves, ping skips, campaign assignment. Each event has a `scope` — events
   from sibling dialogues of the same lead often explain "mysterious" state. An agent on
   time rules writes no ping skip events: its steps, run or skipped, are `pings` › `runs`.
3. **Narrow to the suspicious turn**, then read what that question needs — from the
   file with `jq` (the sections below are top-level keys), or via a fresh export with
   `export_llm_message_instructions` (one system prompt, as a file) when you need a prompt:

| Question | Sections / tools |
|---|---|
| why did it SAY that | `events` (the llm_run for the turn), then `export_llm_message_instructions` for that one call (download, grep the relevant part) — the historical ground truth of what the model saw |
| why no escalation | `escalation`: gate_decisions rows (mode/label/armed/reason). No rows + mode=off means the gate never ran. Budget exhaustion is never persisted — treat as possible, not provable |
| why no ping / follow-up / reminder / stage message, or why one went | `pings`; its shape says the agent's world. **On time rules** (`runs_on_time_rules: true`) it is the rules' explanation: `runs`, the stored record of every step the rules handled in this dialogue (outcome, skip `reason`, `due_at`, `ran_at`), and `explanation`, what they do now: per rule its clocks (or `no_clock` and why), per step its `moment` and `state` (ran, skipped and why, waiting and for what), and `next`, the one thing the engine does next. The rules act in the person's current dialogue, `conversation_dialogue_id`; when that is another dialogue, debug it too. A message a rule wrote has no `ping_config_id`; its `creator` says the kind (`ping`, `meetings_reminder`, `stage_triggered_message`, a ticket step's `customer_support_*`). Meanings: `time-rules#reading-an-explanation`, `time-rules#skip-reasons`, `time-rules#failures-without-an-error`. On an operator connection the explanation is `api_read` `GET /v1/dialogues/{dialogue_id}/time-rules`. A dialogue that was live when its agent moved to time rules has both: messages with a `ping_config_id` from before the move, `runs` after it. **On the old settings**: the `eligibility_replay` evaluates every production clause against CURRENT state and names `first_failing_clause`; runtime-only gates (debounce, chain timing, throttling) are listed in the legend as non-replayable; a sent ping carries `ping_config_id` |
| why this tree node | `dialogue_tree`: `movements` are the historical record, with the routing decisions recovered from stored LLM runs (fields in the legend); how a decision is made: `state-tree`, section `how-one-decision-is-made` |
| what data did extraction write | `lead_snapshot`: CRM field values with per-row source/actor provenance, stage movements, refusal assignments (these store reason + confidence) |
| did retrieval fire, with what | `rag`: per-run gate decision, rewritten query, selected units |
| why didn't the bot know X | `rag` for that turn: was retrieval gated off, what was the rewritten query, which unit ids were selected. Then find the document that SHOULD have answered (`inspect_agent` area `knowledge_base` lists documents) and `export_knowledge_document(format="units")`: grep for the fact in `content`, and compare the unit's `search_text` with the rewritten query — a fact present in `content` but phrased very differently in `search_text` is a matching problem; a fact absent from every unit was never in the knowledge base (or was lost in extraction — compare with `format="original"`) |
| what did the client say about it | `feedback`: comments from clients and our team (tied to `message_id` in the transcript, with the quoted fragment), replies, every author's ratings and the kanban card; the comment's `state`, not the card's column, says whether it is handled |
| what WOULD the prompt be now | `prompt_dry_run` — current config only; never evidence about the past |

4. **Compare past vs present deliberately.** `instructions` from an llm_run = what
   ran THEN. `prompt_dry_run` = what would run NOW. Agent config, tree nodes and A/B
   bucket configs are unversioned — only prompt versions are pinned per message.

## Hard rules

- A cache-hit turn (`llm_cache_hit`) has NO stored prompt — say "served from cache,
  prompt unrecoverable", don't reconstruct it.
- A missing llm_run is not proof nothing ran (best-effort writes) — phrase as
  "no record", not "did not happen".
- What is not persisted is listed in the legend's `not_persisted`. If the cause seems to
  live there, say exactly that and stop. Why a message failed: `results`, section
  `message-statuses`.
- On the old settings, `eligible_now=true` in `eligibility_replay` does NOT mean the
  ping was eligible yesterday — the replay runs against current state; combine with
  lead_events for history. On time rules the past is stored: `runs` says why a step did
  not run then; `explanation` shows only the current occasions (this silence, the
  person's live meetings, the stage the lead is in), so an earlier silence's steps are
  read in `runs`.
- One section erroring (`section_error`) degrades that section only — report the
  gap, use the rest.
- A `pii` block right after `legend` means the company masks personal data and the
  export is pseudonymised: names, phones, e-mails and ids are consistent stand-ins
  (one person keeps one fake name across the bundle, the system prompts and later
  exports). Follow people by them, never present them as the real customer, and never
  report a "wrong name" as a bug. `[chat_id]`, `[contact]` and `[name]` are
  placeholders. The manager-approved answers of such a company export as `text` or
  `units` only. "Masking service unavailable" means retry later — there is no
  unmasked fallback.

## Report format

Chronological story of the incident with event timestamps, then the cause (or the
shortest list of candidate causes with what would distinguish them), then the fix or
escalation. Quote event ids / run ids so an engineer can pick up exactly where you
stopped.
