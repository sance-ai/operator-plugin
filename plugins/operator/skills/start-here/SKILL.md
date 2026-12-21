---
name: start-here
description: Use for any Sance AI platform task through the sance-ai MCP server — how an agent is set up or how a mechanism works (the platform's knowledge base), why an agent or dialogue behaved as it did, prompts and playbooks, synthetic-customer tests, client feedback, research across dialogues, setting up one client's company through the platform API, operator tokens. Login, the knowledge tools, the API tools, which skill to use, rules for the tools that write. Start here.
---

# Sance operator — start here

This plugin is how a Sance staff member's Claude works on a company's agents through the
`sance-ai` MCP server: read how an agent is set up, find why it behaved as it did, prepare
changes. The server reads everything. It writes prompt and playbook versions, one node of a
dialogue tree, a knowledge file, synthetic-customer tests, replies on client feedback, and,
through `api_write`, one company's data in the platform API (below). What these cannot change
is the person's, in the dashboard.

**All judgment is yours.** Tools return facts and documents, never verdicts; numbers come
from tool results, never from memory.

## The knowledge base

The platform's own knowledge base, served by the same build that runs, is the source for how
anything works. The skills do not repeat it; where one disagrees with it, it wins. Start with
`knowledge_map` (the map and the catalog of units), find with `knowledge_search` (English or
Russian words; API operations and schemas too), read with `knowledge_get(id)` or one section,
`knowledge_get(id, section=<slug from the outline>)`, which the skills write as `id#section`.
A unit over 30,000 characters comes back as its outline: ask for sections. A section comes
with its own outline only (it and its subsections); the unit's whole outline comes with a
read of the unit. Developer content needs `audience="all"`.

- **The map** (`map`): entities, from an aim to the mechanisms that can serve it, build
  order, changing a live agent, and the symptom router (what to read and inspect for what is
  observed).
- **The possibilities page** (`possibilities`): every capability of every subsystem in two
  or three lines (what it achieves, the mechanism and its setting, its limit), one block per
  subsystem document. It always comes back whole: one read shows what the platform can do.
- **Subsystem documents** (`outreach`, `crm`, `state-tree`, `prompts`, …): what a mechanism
  makes possible, how it works, its settings, what a change does, and `Check it` (what
  inspection facts mean, failures without an error). `inspect_agent` names its area's document in `docs_ref`: read it
  once, not with every call.
- **Guides** (`guide/<slug>`): worked examples of whole jobs, not procedures to copy.
- **API and schema pages** (`api:<METHOD> <path>`, `schema:<Name>`): reference for what exists.

Guides and API pages are written as HTTP operations, and `api_read` and `api_write` call them
for one company (below). Where the API tools refuse, use the pages to tell the person exactly
what to change in the dashboard (which object, which field, from what to what) — never as if
you had made the change. A tree node and a knowledge file have their own tools:
`edit-tree-and-knowledge`.

The mechanisms combine in more ways than any guide shows. Before proposing a design, or
telling someone the platform cannot do a thing, read `possibilities` and choose from it:
do not invent a mechanism and then check whether it exists. A thing that is not on the page
is most likely not on the platform; confirm with `knowledge_search` before saying so. Then
read the document of each mechanism you chose, and the map's `from-an-aim-to-a-mechanism`
section for combinations.

## Login

The first tool call opens a browser: a consent page, Yandex login with the work
(`@ru.sance.ai`) account, then the "Connect as" page: choose **Admin** for your own work. The
connection refreshes silently for about 30 days (sooner after a week unused).

1. Auth/401 errors after weeks of working → the refresh token expired: `/mcp`, `sance-ai`,
   re-authenticate.
2. Browser flow completes but tools refuse → the account must be a `@ru.sance.ai` Yandex email
   AND an active admin user on the platform (one dashboard login with it creates the user).
3. Only the knowledge tools, `api_read` and `api_write` are listed → Operator was chosen on the
   "Connect as" page, which gave this connection an operator token for one company:
   re-authenticate and choose Admin. That token works until it is revoked: offer to (below).
4. The flow errors before or at Yandex → server-side: escalate to engineering, don't retry in
   a loop.
5. Never `claude mcp remove sance-ai` to fix auth: the registration comes from this plugin.

## The platform API

`api_read` and `api_write` call the platform's published HTTP API for one company. Every call
takes `company_id` and runs as you, limited to that company and with no admin rights. The
working order:

1. Read `possibilities`, then the document of each mechanism you choose.
2. Find the operation with `knowledge_search` (`kinds=["api"]`) and read it with
   `knowledge_get("api:<METHOD> <path>")`: parameters, body schema, response.
3. Read with `api_read`: `company_id`, the path with its ids filled in (`/v1/leads/123`),
   `query` by name. Everything is that company's; another company's object answers 403 or 404.
   A POST that its knowledge page marks "Reads only" (a search, a preview) is a read too:
   `api_read(path=..., method="POST", body={...})`, no approval needed.
4. Write with `api_write` (every other POST, and every PUT, PATCH and DELETE) only after
   reading the object (keep what you read, to put it back) and after the person approved the
   exact request: company, method, path and body. It is live at once and a delete keeps no
   copy. A timeout may still have written: read before retrying.

The API tools refuse admin-only operations (403), companies that mask personal data, and file
uploads (JSON only), and cut a body over 30,000 characters: narrow with filters or a smaller
page. What they refuse is the person's, in the dashboard.

## Operator tokens

An operator token is for an agent that works for one company only (the company's operator
agent, on our machine or a hosted one). It connects with the knowledge tools (no `audience="all"`) and `api_read`
and `api_write` for that company, as the company's operator account, and has no staff tools.
It has no expiry: it works until it is revoked.

- `create_operator_token(company_id, label)`: `label` names the installation that will hold it.
  The token is in the result this once: give it to the person with `how_to_use`, then do not
  keep or repeat it.
- `list_operator_tokens` (optionally `company_id`): label, who issued it, last use, revocation;
  never the token.
- `revoke_operator_token(token_id)`: ends it at once; the app that holds it needs a new one.

Issuing and revoking each need the person's go-ahead on the company and label, or the token.

## Which skill

Resolve ids first: agent, dialogue or lead id → `locate_entity` (one call; NEVER iterate
products); product id → `product_overview`; only a name → ask for the id or a dashboard URL.

| Situation | Skill |
|---|---|
| Is the agent configured coherently, does it match the client's requirements | `review-agent-config` |
| Why did the bot say/do that in THIS dialogue (no escalation, no ping, wrong stage) | `debug-dialogue` |
| Nothing works: channels, CRM sync, lead import, outreach | `check-agent-setup` |
| Change a tree node (routing, instructions, actions), add or replace a knowledge file | `edit-tree-and-knowledge` |
| Set up or change follow-ups, meeting reminders, stage messages, giving up on silent leads; move an agent from pings to time rules | `edit-time-rules` |
| Rewrite or fix one prompt | `rewrite-prompt` |
| Split a monolith prompt into a core and playbooks | `decompose-into-playbooks` |
| Test with simulated customers, compare a draft with live | `test-with-synthetic-customers` |
| The client's remarks, the feedback queue | `work-client-feedback` |
| What customers say, object to, why they refuse, across many dialogues | `speech-insights` |

Dialogues for a question about many: `find_dialogues` (ids with non-personal facts; filter ids
from `dialogue_filter_options`). "How does X work / can the platform do Y": the knowledge base.

What an agent does on its own as time passes (follow-ups, meeting reminders, stage messages,
giving up on a silent lead) is its time rules when it has them: `time_rules_revision` set on
the agent, inspection area `time_rules`, knowledge unit `time-rules`. Its ping configs,
stage-triggered messages, reminder settings and lead expiry are then stored, do nothing and
refuse changes (409). An agent without time rules runs on those old settings
(`schedules-and-follow-ups`, `calendar`, `leads-and-stages`). Check which before explaining or
changing any of it.

## Tool etiquette

- **Completeness.** A "which / where / all" question is about EVERY item. `search_agent_text`
  scans every live prompt, playbook catalog line, prepared message, tree node text and
  knowledge-base unit in one call: quote its `summary`. `export_prompts` gets every live prompt with a manifest
  (version, sha256): a `.sance/` copy not in it is not the live text. Say what you did not
  check at the START of the answer. Save context with files, `grep` and `jq`, never by
  covering less.
- **Big payloads travel as files.** The `export_*` tools return one-shot links (about 10
  minutes): `curl -sf -o .sance/<path> "<url>"`, `.sance/` in `.gitignore`, read selectively;
  on failure ask again. Inline variants (`debug_dialogue` with few `sections`, `prompt_text`,
  `llm_message_instructions`) are for small payloads. The person may allow
  `Bash(curl -sf *mcp-inspection.ru.sance.ai*)`: suggest it, never edit their settings.
- `inspect_agent`: one area at a time, only those the question needs, all when it is about all.
- The company's own knowledge base (what its agent answers from) is read with
  `export_knowledge_document`: the file as uploaded (`format="original"`), the extracted text
  (`"text"`) or its retrievable units (`"units"`). A file is added or replaced through
  `edit-tree-and-knowledge`; deleting one is `api_write` with
  `DELETE /v1/knowledge-documents/{document_id}` and keeps no copy.
- Masked companies (`pii` block): names and contacts are consistent stand-ins, never the real
  customer.

## Tools that write

Each needs the person's explicit go-ahead on the exact text, batch, run, change or request;
the tool's own permission prompt is not that go-ahead.

- **The platform API**: `api_write` — every call, live for the named company at once. Read the
  object first and keep it.
- **Operator tokens**: `create_operator_token` (the token is shown once) and
  `revoke_operator_token` (cannot be undone).
- **Prompts** (`rewrite-prompt`, `decompose-into-playbooks`): `create_prompt_version` (leave
  `enable` false unless told to make it live) and `create_prompt` (meant for playbooks; for
  another type it would shadow the live prompt: never pass `replace_live=true` on your own).
  Read `prompts` (and `playbooks`) first; the person reviews the COMPLETE text. A file goes
  back by `prepare_prompt_upload` → `curl -sf -T <file> "<url>"` → the write with `upload_id` +
  `content_sha256`, pinning the reviewed bytes (a repeat writes nothing). Relay content-check
  findings verbatim; acknowledge one only after the person agrees.
- **Tree nodes and knowledge files** (`edit-tree-and-knowledge`): `save_dialogue_node` and
  `save_knowledge_document` change the live agent AT ONCE and keep no earlier version. A new
  prompt version waits disabled; these do not. Keep what you read before the change.
- **Time rules** (`edit-time-rules`): the `PUT` and `DELETE` of an agent's rules go through
  `api_write` and are live at once; the first `PUT` moves the agent's whole timed work off its
  old settings and cancels their queued messages. The preview writes nothing (`api_read`).
- **Synthetic customers** (`test-with-synthetic-customers`): `create_sim_personas`,
  `update_sim_persona`, `draft_sim_persona`, `run_sim_personas` spend the company's tokens.
- **Client feedback** (`work-client-feedback`): `reply_feedback_comment`,
  `move_feedback_card`, `set_feedback_comment_state` — the CLIENT sees them, under the signed-in person's name.
