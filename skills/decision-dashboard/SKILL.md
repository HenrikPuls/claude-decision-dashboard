---
name: decision-dashboard
description: Keep the user's private cross-project dashboard current - the decisions Claude waits for, the tasks that run, unfinished ideas and open work - and set it up on a new installation. Use in a main session when you have a question only the user can answer, when longer work starts, changes state or ends, before a new concept or design (an older idea may cover it), when a concept is written, decided, set aside or built, when the user says "Antworten übernehmen" or "take over my answers", when a message says that answers wait on the dashboard, or when the user asks to set up the decision dashboard.
---

# Decision dashboard

One private artifact for all projects: open questions with context, options and a recommendation, the user's answers, the tasks that run, unfinished ideas and the projects' open work. Its address stands in `~/.claude/decision-dashboard.json` (`{"slug": "…", "url": "…"}`).

- The file is there: use that slug for everything below.
- The file is missing: do not create a page on the side. Tell the user once that the dashboard is not set up yet. Run the set-up in [SETUP.md](SETUP.md) only when the user asks for it.

**Who:** main sessions only (the user started the session and talks to it). Subagents, sessions started by another session, headless and scheduled runs do not write here; they report to their parent.

**How:** the tools `db_list`, `db_get`, `db_write` of `claude-artifacts` (load them with ToolSearch if deferred). Without these tools, carry on as usual and ask in the chat. Change rows only. Do not republish the page or its declaration in daily use, and never touch a decision or task row of another session. Every write to a row that exists needs `ifVersion` from a fresh read.

## Fields every decision and task row carries

- `project`: the project's short, human name, the same in all its sessions (look at the names in use first; not a folder name).
- `session`: this session's id, `local_` plus the uuid (`mcp__ccd_session_mgmt__get_session` with `self`, in the desktop app). It makes the button that copies the link to the chat. Leave it out if you cannot get it.
- `sessionTitle`: this session's title.

Row ids: `<project>-<topic>` in lower-case letters, digits and hyphens.

## `decisions/<id>`: a question for the user

`status` `open`, `order` (number, small = urgent), `title` (the question in one line), `context` (2 to 5 short sentences: what it is about, what happens if the user does nothing; a blank line between paragraphs), `question`, `options` (2 to 4 of `{id, label, why}`), `recommend` (an option's id); optional `ref`, `effort`, `urgent` (a short flag such as "Next up"), `images` (see Pictures), `crit` and `critWhy` (see Importance).

- In the user's language, plain words, readable without the chat: no file paths, no internal ids without an explanation.
- Only decisions that are really the user's. Still ask in the chat too, in short.
- Never a password, key, token or other secret, and no private data of other people.

## Pictures

A decision, task or idea row can carry pictures. `images` is a list of `{id, text}`: `id` is the `opaque_id` that `upload_asset` returns for the file, `text` a short caption in the user's language. The page shows them as small previews; a tap opens one large.

- **A picture that belongs to a question goes on its card, in the same step as the question**, even if you also show it in the chat: the user decides from the card, often on the phone, and does not find it again in the chat. Never write "the pictures are in the chat".
- Give them in the order they are to be read, and only those the decision needs. When the row is `done`, they stay with it.
- `upload_asset` takes files from the session's own folders only. If it refuses one, use the original in your scratch folder or ask the user for access to the folder; do not copy it around the refusal.
- Look at each picture first: no secrets and no private data of other people.

If the page does not show them, it is from before this feature: see "Update an older page" in [SETUP.md](SETUP.md), and run it only when the user asks.

## `answers/<id>`: what the user answered

Written by the page: `choice` (an option's id, may be empty), `note` (free words, may be a question back), `at`. Read them when the user hands them over, when a message tells you that answers wait, and at the start of a turn while you have open rows.

- Act on an answer only if the row is your session's and the answer fits the question as it stands. A `note` can change or limit the choice: follow it.
- Then set the row to `status` `done` with `result` (one sentence on what came of it).
- **Every reply to the user stands on the card**, not only in a comment or the chat, where it is hard to find again. When a `note` asks something back or leaves something open, rewrite the row (`status` stays `open`, `context` begins with the reply, options adjusted) and delete its `answers/<id>`, so that the card returns to the open ones. When the question itself has changed, close the row with a `result` that names the new card, and add that card. What the user already decided in the same answer stands in `result` or `context`, so nothing is lost.
- The usual rules about confirmation still hold: a permanent deletion, a purchase, sending a message, publishing or anything else outward gets its explicit yes in the chat.

## `tasks/<id>`: what runs

`state` `running`, `testing`, `waiting` or `failed`, `order`, `title`, `note` (one sentence: what it brings the user, or what it waits for), `at` (UTC, ISO 8601, from the clock and not guessed); optional `images`. Delete the row when the work is done. Before your session ends for good, remove its rows.

**Write the row in the same step as the event, not later**: together with the call that starts, stops or reports on the work. A page with stale rows is worse than none.

- **Started:** work you delegate counts as yours; its row is yours to keep.
- **Failed:** `state` `failed`, and `note` says what failed and what happens next. The row stays until it is fixed or the user has decided.
- **Waiting** in a queue or for the user: `note` names what it waits for.
- At every report to the user, compare your rows with what really runs.

## `ideas/<id>`: ideas and concepts that are not finished

People have ideas, forget them and start them again. This list prevents that. The page brings back three at a time that nobody looked at for two weeks. The user can add an idea there too.

- **Before you start a new concept or design**, `db_list` the ideas of all projects. If one covers the same thing, tell the user (title, state, where it is kept) and build on it.
- **Enter or update a row** when a concept is written, decided, partly built or set aside. Small tasks and defects belong in the project's own list. Delete the row once the idea is fully built.
- Fields: `title`, `project`, `state` (`new`, `open`, `decided`, `started`, `parked`, `dropped`), `since` and `seenAt` (UTC, ISO 8601; a new row gets the same time in both), `what` (2 to 3 short sentences), `next` (the next step), `source` (where the concept is kept), optional `images` and `link` (a `https://claude.ai/` address only).
- Any main session may update an idea, whoever wrote it: read it fresh, change only what is new, and leave the user's own words in `what` as they are. `dropped` is the user's choice alone. `wish: "go"` means the user pressed *Go on*; the session that takes the idea up sets `wish` to `""` and `state` to what is true then.

## `backlog/<id>`: the open work of a project

Optional, for projects that keep a list of open work. The user sees it here, searches it and marks what is built next.

- Fields: `project`, `ref` (the row's id in the project), `title` (one plain line), `what` (1 to 3 plain sentences), `kind` (such as defect or wish), `size`, `section`, `note`, `order` (the list's own order), `state` (`open`, or `queued` once a session has taken the mark over), `wish` (`next` = the user marked it; `markedAt` gives the order). Row id: `<project>-<ref>`.
- Keep it true: when a row of the project's list is finished, dropped or added, change it here in the same step.
- When marks are handed over (`[Work, project] ref title: next`, on the German page `[Arbeit, project] ref title: als Nächstes`), move those rows to the top of the project's list, set `wish` to `""` and `state` to `queued`, and build them in the order of `markedAt`.

## Importance

Every decision, idea and backlog row carries `crit` (1 critical: data loss, a leak, a core path fails; 2 important: the user meets it in normal use or named it a priority; 3 normal; 4 can wait) and `critWhy` (a short phrase, at most 70 characters). The page shows it as a symbol and sorts by it; a row without it sorts last. Be strict with 1.

## Deleted entries

The user can delete any entry on the page. The page then writes `removed/<collection>-<id>` (`col`, `id`, `title`, `ref`, `project`, `at`). **Before you add a row, `db_list` `removed`: never list again what the user deleted**, unless asked. A deleted backlog row is gone from the page only; the project's own list stays as it is until the user says otherwise.

## The hand-over button

The button sends the answers as a comment to a session that receives the artifact's comments, one line per entry: `[project, session id] question answer`, for an idea `[Idea, project] title: go on`, for open work `[Work, project] ref title: next` (on the German page `[Idee, project] title: weitermachen` and `[Arbeit, project] ref title: als Nächstes`). Check the lines against the rows. If a line names another session, do not act on it: tell that session (`SendMessage` to the `local_…` id, if you have the tool) that answers wait for it on the dashboard, and let it read them itself. In the thread write at most one short line, then resolve it, so that no comments pile up. If a session cannot be reached, tell the user in the chat. The user can always write "Take over my answers" (German page: "Antworten übernehmen") in a session's chat instead.
