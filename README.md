# Sance Operator Plugin

Claude Code plugin for Sance AI staff: connects the platform's `sance-ai` MCP server and
installs the skills for working on a company's agents — the platform's knowledge base,
configuration review, dialogue debugging, prompt authoring, time rules (follow-ups, reminders,
stage messages), synthetic-customer tests, client feedback and research across many
dialogues.

## Install (once per laptop)

In Claude Code:

```
/plugin marketplace add sance-ai/operator-plugin
/plugin install operator@sance-ai
```

Restart the session. The first tool call opens a browser — a consent page, then
Yandex login. Use your work (`@ru.sance.ai`) Yandex account. Then, on the "Connect as"
page, choose **Admin**: every tool below, for every company. (**Operator** gives the app an
operator token for one company instead; it is for installations that should reach only that
company.) Done: tokens refresh silently, no secrets to store.

### Coming from `sance-inspection`

The plugin is now `operator` and the marketplace `sance-ai` (they were `sance-inspection`
and `sance`). Remove the old pair and install the new one:

```
/plugin uninstall sance-inspection@sance
/plugin marketplace remove sance
/plugin marketplace add sance-ai/operator-plugin
/plugin install operator@sance-ai
```

Skills are now `operator:<skill>`; the entry skill is `operator:start-here`. Permission rules
in your Claude Code settings that name `mcp__plugin_sance-inspection_sance-ai__...` need the
new prefix `mcp__plugin_operator_sance-ai__...` (the server, its URL and your login are
unchanged).

## What you get

- MCP server `sance-ai` (https://mcp-inspection.ru.sance.ai):
  - the platform's knowledge base, the same one the platform serves from the build that runs:
    `knowledge_map` (the platform map and the catalog of documents and guides),
    `knowledge_search` (find units and sections by words, API operations and schemas
    included), `knowledge_get` (read one unit or one section);
  - per-area agent inspection, prompt texts and authoring, dialogue debug bundles,
    historical LLM system prompts, synthetic-customer tests, client feedback and dialogue
    transcripts in bulk;
  - `api_read` and `api_write`: the platform's published HTTP API for the one company each
    call names (`company_id`), as you limited to that company, with no admin rights.
    `api_read` performs GETs and the POSTs whose knowledge page marks them "Reads only"
    (searches, previews); `api_write` every other POST, PUT, PATCH and DELETE;
  - `create_operator_token`, `list_operator_tokens`, `revoke_operator_token`: operator
    tokens, the credential of an installation that should reach one company only (the
    knowledge tools and the API tools for that company).
- Skills:
  - `start-here` — the knowledge base, login troubleshooting, the platform API, operator
    tokens, which skill for which question, tool etiquette, the rules for the tools that
    write;
  - `review-agent-config` — config coherence review;
  - `debug-dialogue` — "why did the bot do that" in one dialogue;
  - `check-agent-setup` — integration/readiness sweep;
  - `edit-tree-and-knowledge` — change one node of a dialogue tree, or add or replace a
    knowledge file, after the user's approval of the exact change (live at once);
  - `edit-time-rules` — set up or change an agent's follow-ups, meeting reminders, stage
    messages and give-up as time rules, or move an agent from its pings to them: draft,
    preview on scenarios and live conversations, save after the user's approval of the exact
    document (live at once; the first save moves the whole agent);
  - `rewrite-prompt` — draft a new prompt version, get the user's explicit approval of
    the exact text, save it (disabled by default);
  - `decompose-into-playbooks` — split a monolith prompt into a core + playbooks and
    create them, one approval per item;
  - `test-with-synthetic-customers` — write simulated customers (by hand or from real
    dialogues), run them against the live agent or a draft version, triage the results
    and report findings;
  - `work-client-feedback` — read the feedback queue, investigate remarks, then reply,
    move cards and resolve comments after approval of the exact text or change;
  - `speech-insights` — what customers ask, object to and decide across many dialogues:
    every dialogue of a filtered set read, counts with denominators, quotes with message ids.

Everything is read-only except:

- `save_dialogue_node` and `save_knowledge_document`: they change a live agent at once and
  keep no earlier version;
- `create_prompt_version` and `create_prompt` (prompts; a new version is disabled until
  someone enables it);
- the synthetic-customer tools (`create_sim_personas`, `update_sim_persona`,
  `draft_sim_persona`, `run_sim_personas`): test data and token spend;
- the client-feedback writes (`reply_feedback_comment`, `move_feedback_card`,
  `set_feedback_comment_state`): visible to the client under the signed-in user's identity;
- `api_write`: any published write of the API, live for the named company at once (an
  agent's time rules among them);
- `create_operator_token` and `revoke_operator_token`: a token is shown once, and a revoked
  one stops working at once.

Every write requires the user's approval. What these tools cannot change (admin-only
operations, companies that mask personal data, file uploads) happens in the dashboard.

## Updating

Maintainers: bump `version` in `plugins/operator/.claude-plugin/plugin.json`
and push. Users: `/plugin marketplace update sance-ai` (or wait for the periodic
refresh).

## Design principle

Skills carry *how to do the work through the MCP tools* only. How the platform works
(entities, mechanisms, settings, statuses, what a change does) lives in the platform's
knowledge base, written next to the code and checked against it, and the skills point into
it by unit id instead of copying it. If a skill and the knowledge base or a tool result
disagree, the knowledge base and the tool result win.
