Finding, marking, naming, and handing off sessions, and working in a copy of your repo.

## Session list and marks

The session list shows sessions from every project. Picking one opens it in its own project folder.

| Key in the session list | Action |
|---|---|
| `ctrl+shift+return` | Mark complete or clear the mark |
| `ctrl+shift+backspace` | Mark failed or clear the mark |
| `ctrl+shift+i` | Mark in progress or clear the mark |
| `ctrl+f` | Pin to the top of the list, or unpin |
| `ctrl+s` | Filter by unmarked, in progress, pinned, complete, or failed |

A session holds one mark at a time. Sending a prompt marks it in progress, including a session that
was complete or failed. Agents cannot mark a session complete or failed unless you allow the
`session_complete` or `session_failed` permission, for example for one command (see
[Agents and Skills](Agents-and-Skills)).

## Names

Sessions opened with `oc <folder>`, the `ctrl+n` picker, or Home in an oc window are named
`<folder> - <task>` after your first prompt, using `/rename`'s model. Names you set yourself are
kept. `/rename` tries again at any time.

## Questions

If an agent asks a question and you close the window or the server restarts, reopen the session and
answer. The agent carries on. Stopping a session clears an open question.

## Context limit

**Context limit** in `ctrl+o` sets a token count, for all providers or one provider, and what
happens when a session reaches it: **Compact** (summarize in place), **Handoff** (start a follow-up
session with a summary and the same permissions), or **Off**. **Hand off session** does a handoff
right away. Changing the setting does not interrupt running agents.

## `/work` and `/done`

`/work` copies the project into a git worktree next to it and moves the session there. The copy
includes your staged, unstaged, and untracked changes; your own folder and git index are not
touched. Ignored regular root `.env*` files are copied; other ignored files are not. If the
project has a `package.json`, the copy gets a `bun install`. `/work` waits until the current turn
is idle, and only you can run it. The agent is told it is in a copy: its changes merge back
unstaged, it must not commit, and it should call `work_done` when finished (or you run `/done`).

`/done` waits for the current turn to succeed, then brings the copy's changes back into the
original folder as unstaged edits, leaves your own work there alone, moves the session back, and
deletes the copy. It never commits. Differences in whitespace or line endings alone are ignored.

If both sides changed the same lines, your folder is left untouched, the copy gets conflict markers
(binaries, deletions, and renames have none), and the agent is asked to resolve every listed path
and call `work_done` with those paths. The server retries after that turn, at most two rounds. A
bare `/done` does not mark pending conflicts as resolved.

A copy made from a copy returns to the copy it came from; finish nested copies before their parent.
If cleanup fails after a successful merge, run `/done` again from the parent. After a server
restart, run `/done` again to resume.
