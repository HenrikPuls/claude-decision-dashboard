# Decision dashboard for Claude Code

One private page that collects every question your Claude Code sessions are waiting on, across all your projects, the work that is running right now, and the ideas and open work you do not want to lose. You answer when it suits you, on the computer or on the phone, and the session carries on.

![The dashboard with an open decision, running tasks, open work and ideas; made-up example data](docs/dashboard-light.png)

It is a [skill](https://code.claude.com/docs/en/skills): a set of instructions for Claude, plus a page template. There is no server to run and nothing to build.

## Why

With several sessions open, Claude's questions end up scattered over as many chats. Three things go wrong:

- **You miss them.** A session waits for hours because its question is the last line of a long message.
- **You lack the context.** "Should I use option B?" means little when you come back to it the next day.
- **You get asked too much.** Every session decides for itself what is worth a question.

A page alone does not solve this. Most of the work is in the agreement between the sessions, and that is what the skill contains:

- **Who writes.** Only the sessions you started yourself. Subagents and helper sessions report to their parent, so the page stays short.
- **What counts as a question.** Only decisions that are really yours, not things Claude can look up or decide sensibly.
- **How a question is written.** In plain words and readable without the chat: what it is about, what happens if you do nothing, two to four options with a reason each, and a recommendation.
- **Where a reply goes.** If you ask something back, the reply comes on the same card, not somewhere in a chat.
- **What an answer allows.** Your note can limit or change the option you chose. Deleting, buying, sending or publishing still needs your explicit yes in the chat.

## How it works

1. A session meets a question only you can answer. It asks in the chat and adds a row to the page.
2. You open the page, pick an option and add a note if you like. Answers are saved as you click.
3. You press the hand-over button. The page sends your answers to Claude as a comment, each with its project and session. You can also write "Take over my answers" in a session's chat.
4. The session checks that the answer fits the question, acts on it and moves the row to "Done" with one sentence about the result.

The page is a [Claude artifact](https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them) with a small database: `decisions`, `answers`, `tasks`, `ideas`, `backlog` and `removed`. Sessions read and write its rows; your browser shows them live. A row can carry pictures, such as drafts to choose from: the card shows previews, and a tap opens one large.

## What is on the page

- **Open decisions**, per project, sorted by importance, with pictures where they help.
- **Running now**, with the state of each task: working, testing, waiting or failed.
- **Open work** of your projects, searchable. Mark what is to be built next and hand it over.
- **Ideas** that are not finished. Those nobody looked at for two weeks come back, three at a time. You can note new ones, go on with one, set it aside or drop it.
- **Done**, with one sentence about each result.

You can delete any entry. The sessions then do not list it again.

## What you need

- Claude Code, signed in with a Claude account.
- The `claude-artifacts` tools in your sessions, including their database functions. Ask Claude "Do you have the claude-artifacts tools with db_write?" if you are not sure. Without them the skill does nothing.

It was made and used with the Claude desktop app on Windows. A page cannot open a chat directly, so each entry has a button that copies the link to it. On Windows, press Win+R and paste it to open the chat in the desktop app. It may not work on a computer other than the one the session runs on.

## Install

1. Copy the folder `skills/decision-dashboard` from this repository to `.claude/skills/` in your home folder. `SKILL.md` must end up at `~/.claude/skills/decision-dashboard/SKILL.md`.
2. Restart Claude Code.
3. Write: **"Set up the decision dashboard."**

Claude then creates your own private page, saves its address in `~/.claude/decision-dashboard.json` and asks whether it may add a short paragraph to your global `~/.claude/CLAUDE.md`. That paragraph is what makes every session think of the page. At the end it adds an example question so you can try the hand-over.

On a second computer with the same account, the set-up looks for your existing page first and offers to use it.

The page comes in English and German. Claude can translate it into other languages during the set-up.

## Privacy

- The page starts private to your account, and its database rule keeps the rows closed to anyone who cannot edit it.
- The rows and pictures are stored with the artifact on claude.ai, not on your computer. The skill tells Claude never to write passwords, keys or other people's private data there. That is an instruction, not a technical barrier.
- The page loads the typeface IBM Plex Sans from Google Fonts. Remove the `<link rel="stylesheet">` line from the template to avoid that; it then uses a font on your device.

## Limits

- **New and lightly tested.** It grew out of one person's daily use. The set-up has not been tried on a fresh installation yet. Please open an issue if it gets stuck.
- **It relies on Claude following instructions.** A session can forget to add or remove a row.
- **The hand-over button needs a session that receives the page's comments.** If none does, your answers are still saved, and "Take over my answers" in the chat does the same job.

## What is in here

| File | What it is |
|---|---|
| `skills/decision-dashboard/SKILL.md` | The agreement: who writes, what, and how answers are used |
| `skills/decision-dashboard/SETUP.md` | The one-time set-up that Claude follows |
| `skills/decision-dashboard/assets/page.en.html` | The page, English |
| `skills/decision-dashboard/assets/page.de.html` | The page, German |

## Uninstall

Delete the folder `~/.claude/skills/decision-dashboard`, the file `~/.claude/decision-dashboard.json` and the "Decision dashboard" paragraph in `~/.claude/CLAUDE.md`. Delete the page itself on claude.ai if you no longer need your answers.

## Licence

[MIT](LICENSE). This is a personal project, not an Anthropic product.
