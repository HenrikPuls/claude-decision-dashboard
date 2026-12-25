# Set-up (once per account, then once per computer)

Needs the `claude-artifacts` tools. If they are missing, say so and stop.

1. **Already there?** If `~/.claude/decision-dashboard.json` exists, check it with `get_artifact` and stop if the page opens. Otherwise look for an existing page of the user's own with `list_artifacts`, queries "Open decisions" and "Offene Entscheidungen" (count only entries marked `mine`). Found one: confirm with the user that it is the dashboard, then go to step 4. This is the case on a second computer with the same account.
2. **Create the page.** Pick the page in the user's language: [assets/page.en.html](assets/page.en.html) (title "Open decisions") or [assets/page.de.html](assets/page.de.html) (title "Offene Entscheidungen"). Read the server's `guide` (topic `pages`) and the file, then publish it unchanged as `index.html` with that title and the icon "checklist". It starts private to the user and stays so: the rows hold the user's questions and answers. For another language, offer a translation of the English page and change only the visible strings.
3. **Give it its database, comments and pictures.** Read `describe_capabilities` for `db`, `comments` and `assets`, then call `declare_capabilities` with the live version and
   `{"comments": {}, "db": {"rules": [{"path": "", "read": "admin", "write": "admin"}]}, "assets": {}}`.
   Check with `read_declaration`. The rule keeps the rows closed to anyone below an editor, even if the page is shared later.
4. **Save the address** in `~/.claude/decision-dashboard.json`: `{"slug": "<slug>", "url": "<url>"}`.
5. **Tell every session.** Show the user the paragraph below and ask whether to add it to `~/.claude/CLAUDE.md`, which Claude Code reads in every project. Add it only on a yes, at the end, without changing the rest of the file. Without it the dashboard is used only when someone thinks of it.

   ```markdown
   ## Decision dashboard

   The user keeps one private page with the decisions you wait for, the tasks that run and unfinished ideas, across all projects. If you are a **main session** (the user started and talks to this session directly) and you have a question that blocks or steers work, or work that runs longer than a few minutes, keep your rows there: use the `decision-dashboard` skill.

   Not for you if you are a subagent, a session another session started (report to that session instead), a headless or scheduled run, or if the `claude-artifacts` tools are missing: then just carry on as usual.
   ```

6. **Try it.** Write one harmless example decision, give the user the link, and let them answer it and press the hand-over button. Read the answer, set the row to `done`, and say whether the button reached this session. If it did not, the fallback is to write "Take over my answers" in the chat. Sessions that were already open may need a restart to know the dashboard.

## Update an older page

Only when the user asks. The rows stay as they are.

1. Read the live page and its declaration (`read_artifact`, `read_declaration`). If the user changed the page, keep the changes: add the new parts to it instead of replacing it.
2. Call `declare_capabilities` with everything it declares today plus `"assets": {}`.
3. Publish the current template of the page's language with `base_version` set to the version from step 2. Open rows and answers are not touched.
