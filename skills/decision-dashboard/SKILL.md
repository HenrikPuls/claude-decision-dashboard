---
name: decision-dashboard
description: Keep the user's private cross-project dashboard current - the decisions Claude waits for and the tasks that run - and set it up on a new installation. Use in a main session when you have a question only the user can answer, when longer work starts, changes state or ends, when the user says "Antworten übernehmen" or "take over my answers", when a message says that answers wait on the dashboard, or when the user asks to set up the decision dashboard.
---

# Decision dashboard

One private artifact for all projects: open questions with context, options and a recommendation, the user's answers, and the tasks that run. Its address stands in `~/.claude/decision-dashboard.json` (`{"slug": "…", "url": "…"}`).

- The file is there: use that slug for everything below.
- The file is missing: do not create a page on the side. Tell the user once that the dashboard is not set up yet. Run the set-up in [SETUP.md](SETUP.md) only when the user asks for it.

**Who:** main sessions only (the user started the session and talks to it). Subagents, sessions started by another session, headless and scheduled runs do not write here; they report to their parent.

**How:** the tools `db_list`, `db_get`, `db_write` of `claude-artifacts` (load them with ToolSearch if deferred). Without these tools, carry on as usual and ask in the chat. Change rows only. Do not republish the page or its declaration in daily use, and never touch a row of another session. Every write to a row that exists needs `ifVersion` from a fresh read.

## Fields every row carries

- `project`: the project's short, human name, the same in all its sessions (look at the names in use first; not a folder name).
- `session`: this session's id, `local_` plus the uuid (`mcp__ccd_session_mgmt__get_session` with `self`, in the desktop app). It makes the link to the chat. Leave it out if you cannot get it.
- `sessionTitle`: this session's title.

Row ids: `<project>-<topic>` in lower-case letters, digits and hyphens.

## `decisions/<id>`: a question for the user

`status` `open`, `order` (number, small = urgent), `title` (the question in one line), `context` (2 to 5 short sentences: what it is about, what happens if the user does nothing; a blank line between paragraphs), `question`, `options` (2 to 4 of `{id, label, why}`), `recommend` (an option's id); optional `ref`, `effort`, `urgent` (a short flag such as "Next up"), `images` (see Pictures).

- In the user's language, plain words, readable without the chat: no file paths, no internal ids without an explanation.
- Only decisions that are really the user's. Still ask in the chat too, in short.
- Never a password, key, token or other secret, and no private data of other people.

## Pictures

A decision or task row can carry pictures. `images` is a list of `{id, text}`: `id` is the `opaque_id` that `upload_asset` returns for the file, `text` a short caption in the user's language. The page shows them as small previews; a tap opens one large.

- **A picture that belongs to a question goes on its card, in the same step as the question**, even if you also show it in the chat: the user decides from the card, often on the phone, and does not find it again in the chat. Never write "the pictures are in the chat".
- Give them in the order they are to be read, and only those the decision needs. When the row is `done`, they stay with it.
- `upload_asset` takes files from the session's own folders only. If it refuses one, use the original in your scratch folder or ask the user for access to the folder; do not copy it around the refusal.
- Look at each picture first: no secrets and no private data of other people.

If the page does not show them, it is from before this feature: see "Update an older page" in [SETUP.md](SETUP.md), and run it only when the user asks.

## `answers/<id>`: what the user answered

Written by the page: `choice` (an option's id, may be empty), `note` (free words, may be a question back), `at`. Read them when the user hands them over, when a message tells you that answers wait, and at the start of a turn while you have open rows.

- Act on an answer only if the row is your session's and the answer fits the question as it stands. A `note` can change or limit the choice: follow it, or answer it in the chat.
- Then set the row to `status` `done` with `result` (one sentence on what came of it).
- The usual rules about confirmation still hold: a permanent deletion, a purchase, sending a message, publishing or anything else outward gets its explicit yes in the chat.

## `tasks/<id>`: what runs

`state` `running`, `testing` or `waiting`, `order`, `title`, `note` (one sentence: what it brings the user, or what it waits for), `at` (UTC, ISO 8601, from the clock and not guessed). Write it when the work starts, when its state changes and when it ends; delete the row when the work is done. Before your session ends for good, remove its rows.

## The hand-over button

The button on the page sends the answers as a comment to a session that receives the artifact's comments, one line per answer: `[project, session id] question answer`. Check them against `answers/`. If a line names another session, do not act on it: tell that session (`SendMessage` to the `local_…` id, if you have the tool) that answers wait for it on the dashboard, and let it read them itself. Reply in the comment's thread which session got which answer. If a session cannot be reached, say so there. The user can always write "Take over my answers" (German page: "Antworten übernehmen") in a session's chat instead.
