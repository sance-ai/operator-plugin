---
name: rewrite-prompt
description: Use when asked to rewrite, edit, improve, fix or update a Sance agent's prompt (main prompt, ping prompt, tree condition prompt, playbook, any prompt type) and save it to the platform. The file-based edit loop around export_prompt / prepare_prompt_upload / create_prompt_version; every save requires the user's explicit approval of the exact text.
---

# Rewrite a prompt and save it as a new version

Read first, once per session: `prompts` (types, versions and enabling, how the prompt of a
reply is chosen, variables, the cache breakpoint, save-time checks, writing method, anatomy,
capability alignment, the checklist before saving); for a playbook also `playbooks`; for a
prompt that already talks to customers `guide/change-a-live-agent`. `knowledge_get(id)`;
`id#section` is `knowledge_get(id, section=…)`.

Goal: a better version of an existing prompt, saved with the user in control of every byte
that goes live, without pushing 80k-character bodies through the conversation.

## The file loop (default)

Prompts travel as FILES, not tool results. Work in `.sance/` in the current directory;
make sure `.sance/` is listed in `.gitignore` (add it if not).

1. **Locate**: `locate_entity(agent_id=…)` if only an agent id is known; then
   `inspect_agent(…, area="prompts")` for the inventory: which prompt is live for the
   language/modality, what references it (tree conditions, pings, campaigns), whether
   a newer prompt shadows it. On an agent with time rules (`time_rules` area) the rules'
   steps name prompts too, which `referenced_by` does not list (its ping steps are inert
   there): look for the prompt's id in the rules document (`edit-time-rules`).
2. **Download**: `export_prompt(product_id, prompt_id)` returns a one-shot link, the
   sha256 and an outline (headings with character offsets). Then:
   `curl -sf -o .sance/<suggested_path> "<url>"`. The link works once and expires in
   minutes — if curl fails, call export_prompt again. Read the file by section using
   the outline; don't load a huge prompt whole unless you need all of it. Always edit a
   fresh export: a copy already in `.sance/` may be an older version — reuse it only
   if its sha256 equals the one export_prompt (or the `export_prompts` manifest) just
   returned.
3. **Understand the constraints**: what the agent can actually do (`agent_config` area,
   against `prompts#capability-alignment`), node names the prompt refers to (`dialogue_tree`
   area), and the client's requirements if the user gave them.
4. **Edit the file in place** with your edit tool — targeted edits, not a rewrite from
   memory. Keep the output language (`prompts#the-language-of-the-instructions`), the
   client's tone and every client-facing Russian string verbatim; variables and the marker
   as `prompts#the-cache-breakpoint` says. A monolith (`prompts#writing-method`) →
   propose `/decompose-into-playbooks` instead of polishing it.
5. **Review with the user**: point them at the file path, summarize what changed and
   why (a `diff` against a pristine copy is ideal — keep one, e.g.
   `.sance/<name>.orig.md`). Ask explicitly: create as a disabled version, or create
   and enable?
6. **Only after an explicit yes — upload and save**:
   - `prepare_prompt_upload(product_id, prompt_id=…)` → an `upload_id` and a PUT link;
   - `curl -sf -T .sance/<file> "<url>"` → the response carries the `sha256`;
   - `create_prompt_version(product_id, prompt_id, upload_id=…, content_sha256=…,
     description="<what changed>", enable=<as the user said>)`. Claude Code asks the
     user to permit this call — expected. The hash guarantees what is saved is exactly
     the file the user reviewed; if the file changed after review, re-confirm first.
7. **Handle findings** (`prompts#save-time-checks`): if the tool blocks on content checks,
   show them verbatim. Fix critical ones in the file and repeat step 6. For warnings/severe,
   ask whether to proceed; pass the codes in `acknowledged_checks` only with consent.
8. **Report**: version number, enabled or not, where to review it in the dashboard
   (the prompt's version history). If disabled, remind that nothing changed live.

## Small prompts and shell-less clients

For a short prompt (a ping prompt, a tree condition — a few hundred characters) the
inline path is fine: `prompt_text` to read, show the full new text in chat, then
`create_prompt_version(…, content=…)`. Same approval rules.

## Never

- Never save without the user having reviewed the full new text and said yes.
- Never set `enable=true` on your own initiative.
- Never rewrite a prompt you have not read — via the downloaded file or `prompt_text`.
- Never touch prompts the user did not name — "rewrite the prompts" means list
  candidates first and confirm which ones.
