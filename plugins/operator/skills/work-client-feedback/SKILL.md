---
name: work-client-feedback
description: "Use when asked to work through client feedback on Sance dialogues — the comments and ratings a company's people leave in the markup interface (frontend-client) and its kanban board: review the open remarks, find what caused each one, fix it, reply to the client, move the card, resolve the remark. Every reply, move or resolve is visible to the client and needs the user's go-ahead."
---

# Work through client feedback

Read first, once per session before the first write: `feedback` (the data, the board's rules,
who is who, the MCP tools' repeat and error behaviour, personal data) with
`knowledge_get("feedback", audience="all")` — it is listed for developers only — and `results`,
sections `step-5-read-client-feedback` and `feedback-states`.

Goal: take the client's open remarks about dialogues, find the cause of each with evidence, get
it fixed, and close the loop with the client — without ever writing to the client on your own.

## The method

1. **The queue**: `list_feedback(product_id)` — the product's open comments with their threads, in
   board order, then the comments without a card. Narrow with `agent_id`, `columns`, `since`; page
   with `page` / `next_page` until `has_more` is false when the user asks for "all". If the
   product id is unknown, use `locate_entity` with a known dialogue / agent / lead id; otherwise
   ask for the product id or dashboard URL — never iterate products.
2. **Group before digging.** Several remarks often share one cause (the same prompt rule, the same
   tree node). Group them by what they complain about and by agent; present the groups to the user
   and agree which to take first.
3. **One remark, one dialogue**: `debug_dialogue(product_id, dialogue_id,
   sections=["events", "feedback"])` (or `export_dialogue` + `jq` for big dialogues). The
   `feedback` section ties each comment to its `message_id` in the transcript and lists every
   author's ratings. Then follow the `debug-dialogue` method for the turn the comment is about.
4. **Name the cause with evidence** (run id, prompt version, node, rule quoted) — or say plainly
   that the data cannot show it (see the bundle legend's `not_persisted`). A remark can also be
   a client preference, not a bug: say so instead of inventing a fix.
5. **Fix through the usual workflows**, each with its own approvals: `rewrite-prompt` (a new prompt
   version), `decompose-into-playbooks` / `create_prompt` (a playbook), `edit-tree-and-knowledge`
   (one tree node, a knowledge file), `edit-time-rules` (follow-ups, reminders, stage messages,
   a give-up), dashboard changes for anything the MCP cannot write (settings, deleting a node) —
   describe them exactly for the user. Where useful, check the fix
   with `test-with-synthetic-customers` (the client's dialogue makes a good persona:
   `draft_sim_persona`).
6. **Close the loop with the client** — only after the user approves each step:
   - **Reply**: draft the reply in chat (short, in the client's language, what was wrong and what
     changed — no internal ids, model names or prompt text), get an explicit "yes, send it", then
     `reply_feedback_comment(product_id, comment_id, text)` with exactly that text.
   - **Take into work / park**: `move_feedback_card(product_id, card_id, column, notes?)` —
     usually `in_progress` while a fix is pending; notes are visible on the board.
   - **Resolve**: `set_feedback_comment_state(product_id, comment_id, "resolved")` once the fix is
     live (or the user decides it needs none).

## Hard rules

- **The client sees every write.** A reply appears in the client's interface under the name of
  the CSM signed in to the MCP; moves and resolves change the client's board. Never call a write
  tool without the user's explicit go-ahead on the exact reply text or change. The tool's own
  permission prompt is not that go-ahead — some clients skip it.
- **State, not column**: whether a remark is handled is the comment's `state`, never the card's
  column (`feedback`, section `rules`).
- **Retries and "WAS SAVED"**: what a repeated or reworded call does, and why a "WAS SAVED"
  error must not be repeated, is in `feedback`, section `the-mcp-tools`. After such an error,
  check later with `list_feedback` / `debug_dialogue`.
- **Pseudonyms**: a `pii_note` in a result means names and contacts are stand-ins. Never copy
  one into a reply to the client as if it were real; refer to people by role ("the customer",
  "the manager").
- The queue includes remarks from both clients and our team (`author.side`): our own replies are
  `team`; do not mistake them for a new client complaint.

## Report format

Per remark (or group): what the client said (quote), where (dialogue id, message id), the cause
with evidence, the fix (done / proposed / not needed, with ids), and the client-facing step taken
(reply sent / card moved / resolved) or still waiting for the user's approval. End with what is
left open in the queue.
