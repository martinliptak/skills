---
name: submit
description: Bring the branch up to date with its base, trim the comments it adds, push, open or update the pull request, watch the checks until they pass, then watch for the merge and run the project's after-merge steps, if it has any. Use when the branch is ready for review. It never merges.
---

Take a finished branch to a pull request. Never merge it, and never push to the base branch.

The base is the remote branch this one would merge into (`origin/main`), not the local copy, which is often behind. If you can't tell, ask. Where the project's instructions say how to do a step, follow them. Commit what belongs to the change first.

1. **Update.** Merge the remote base into the branch, or rebase if the project does, and then push with `--force-with-lease`, never `--force`. A clean merge can still be wrong: look where the base's changes meet the branch's code and fix what they now mean differently, at each conflicting commit when rebasing. Run any local step the incoming changes need, such as migrations.

2. **Trim comments.** You can't read your own comments as a stranger; a fresh subagent can. Give it only the diff, the standard below, and any comment rules the project sets, never the conversation. It checks every comment and docstring the diff adds or touches, except Markdown, LLM prompts, and comments a tool reads. For each, it writes the shortest comment a future reader needs, or nothing, and returns only the changes: `file:line` and the new text. Apply them, but skip a change that removes a real constraint. If you can't run a subagent, do this yourself from the diff alone.

   A comment says what the code cannot: why, a hidden constraint, a surprising edge case. It never mentions the session: what was tried, what changed, what was asked for.

3. **Check.** Run the project's check command once and fix what fails. Leave the tests to CI.

4. **Push**, then create the pull request, or rewrite the title and body of the open one.

   The pull request describes the net diff against the base branch, not the commit history. Use the repo's pull request template if it has one. If not, use these sections, and omit a section that does not apply:

   - `## Problem` — why the change exists. End with the ticket link if there is one.
   - `## Approach` — the walkthrough of the net diff, as the `walkthrough` skill describes it.
   - `## Test Plan` — a `- [ ]` list of manual checks. Nothing CI runs.
   - `## Release Notes` — two to four plain sentences for users.
   - `## Deploy Steps` — a `- [ ]` list of what someone must do by hand around the deploy: env vars to set, commands to run. Mark each step before or after deploy, and give the exact variable name or command. Nothing the deploy pipeline runs itself.

5. **Start watching the checks** in a background command that wakes you when it exits, such as `gh pr checks <number> --watch --fail-fast`, and go straight on to the report. Don't sleep or poll in the foreground: the user may ask you something while CI runs. If `gh` says no checks are reported yet, start the watch again. If your agent can't run background commands, watch in the foreground and report once the checks finish.

6. **Report** in exactly this shape, with nothing before or after it, then end your turn:

   ```
   Opened [#143](url).

   - **Update:** no changes in main.
   - **Comments:** 2 trimmed, 1 removed.
   - **Description:** updated Approach.
   - **Checks:** running.

   **Test Plan**
   - …

   **Deploy Steps**
   - …
   ```

   - The first line says `Opened` for a new pull request or `Updated` for an existing one, then the link.
   - **Update:** `no changes in <base>.`, or `merged N commits from <base>.` followed by a short clause for each place you fixed where they met the branch, and any local step you ran.
   - **Comments:** counts only, such as `2 trimmed, 1 removed.`, or `no changes.`
   - **Description:** only when updating an existing pull request: `updated <sections>.` or `unchanged.`
   - **Check:** only if the check command needed fixes: `fixed <what>.`
   - **Checks:** `running.`, or the outcome if you watched in the foreground.
   - **Test Plan** and **Deploy Steps**: copied in full from the pull request body as plain bullets, without the checkboxes. Leave out a section the pull request doesn't have.

7. **When the checks watch exits**, reply with one line and nothing else:

   - Passed: start the merge watch, then reply `Checks passed on [#143](url).`
   - Failed because of the branch: fix the cause, push, and start the checks watch again; never loosen a check. Say what failed and what you fixed.
   - Failed for another reason: start the merge watch, then reply `<check> fails because <cause>.`

8. **Watch for the merge** in a background command that exits when the pull request is merged or closed, such as `until gh pr view <number> --json state -q .state | grep -xE 'MERGED|CLOSED'; do sleep 60; done`, which prints the state it ends on. A failed `gh` call keeps it waiting instead of ending it. Give it the longest time limit your agent allows; when that runs out, stop watching. Run one merge watch per pull request; if one is already running, leave it. If your agent can't run background commands, skip this step.

   When it exits:

   - Merged: if the project's instructions say what to do after a pull request merges, do it and report as they say. Otherwise reply `Merged [#143](url).`
   - Closed: `[#143](url) was closed without merging.`
   - Stopped without printing a state, such as on a time limit: run `gh pr view <number> --json state` once. If it fails, say why in one line. If the pull request is still open, reply `Stopped watching [#143](url); it's still open.`

   If you learn of the merge another way first, stop the watch, so the after-merge work runs once.
