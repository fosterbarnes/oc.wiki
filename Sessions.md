Finding, marking, naming, and handing off sessions.

## Session list and marks

The session list shows sessions from every project. Picking one opens it in its own project folder.

In the session list, keys mark a session complete, failed, or in progress (the same key clears the
mark), pin it to the top of the list or unpin it, and filter the list by unmarked, in progress,
pinned, complete, or failed. The keys are in the
[keybind list](https://github.com/fosterbarnes/oc/blob/main/docs/keybinds.md).

**Delete this session** in the palette (or `/delete`) deletes the session you are in, with its
subagent sessions, after a confirmation, and goes to Home.

**Clean up completed sessions** in the oc palette archives or deletes completed sessions in the
current folder, another folder you pick, or all folders. It skips the session you are in, busy and
pinned sessions, and sessions on a workspace that is not connected. Deleting asks first.

A session holds one mark at a time. Sending a prompt marks it in progress, including a session that
was complete or failed. Agents cannot mark a session complete or failed unless you allow the
`session_complete` or `session_failed` permission, for example for one command (see
[Agents and Skills](Agents-and-Skills)).

A `●` beside a session means its work finished while you were not looking at it. Opening the
session, or returning to the oc window while it is open, clears the dot. Subagent sessions never
show it; their parent does when its own work finishes.

## Names

Sessions opened with `oc <folder>`, the `ctrl+n` picker, or Home in an oc window are named
`<folder> - <task>` after your first prompt, using `/rename`'s model. Names you set yourself are
kept. `/rename` tries again at any time. Agents can rename a session with the `session_rename`
tool; that counts as a name you set (see [Agents and Skills](Agents-and-Skills#tools)). While a
folder starts up, the `ctrl+n` picker shows `Creating session in <folder>` and ignores input.

A command you define for committing and pushing can set `pushSession: true` in its frontmatter
([Agents and Skills](Agents-and-Skills#commands-and-skills)). When such a command, say `/ship`, is
the session's first message, oc renames the session to `<folder> - ship:`; run later in a session,
it keeps the name. When the agent marks the session complete and the commit has reached its
upstream branch, the 7-character hash is appended, for example `oc - ship:#b5e4f26`. A name without
a hash means the push did not finish.

**Push session auto-delete** in `ctrl+o` (`/pushAutoDelete`, off by default) deletes a session after
a successful push once you leave it. Only sessions whose first message was a push command qualify;
running one in the middle of other work keeps the session. oc flags the session only when its commit reached the upstream
branch and the push command is still its only prompt. Pinned
sessions, sessions open in another oc window, and sessions you prompted again after the push are
kept. Sessions left by closing oc are deleted the next time oc starts with the setting on, or when
you turn it on.

## Questions

If an agent asks a question and you close the window or the server restarts, reopen the session and
answer. The agent carries on. Stopping a session clears an open question.

`esc` dismisses a question and stops the agent's turn. To dismiss it but tell the agent what to do
instead, press `m`, type a message, and press Enter: the agent reads the message and keeps working.
A question reopened after a restart has no `m` option; answer it or type in the prompt instead.

A typed answer can be a slash command, such as `/reExplain` or `/greet bob`. The agent gets the
command's instructions and follows them once for that answer. The command does not stay active the
way it does when sent from the prompt. Commands that need a turn of their own are not run: subtask
commands, commands with their own agent, model, permissions, or tool host, push commands, and
commands with shell output (`` !`...` ``). The agent is told to ask you to send those from the
prompt. A question reopened after a restart sends the command as plain text.

## Long tool blocks

When an edit, write, patch, or other titled tool block is taller than the screen, its title (for
example `← Patched src/app.ts`) stays pinned on the top row while you scroll through it. Click the
pinned title to jump back to the top of the block.

Read rows show the line range they read, for example `Read src/app.ts:10-60`. While the model is
still writing a tool call, its row already shows the path or command as it arrives.

## Transcript views

Palette **Switch to … transcript view** (`transcript_view`, unbound) cycles three views. The choice
is saved.

- **full** (default): every thinking and tool row, as set by tool details and thinking mode.
- **grouped**: each run of two or more thinking and tool rows becomes one row such as
  `+ 3 commands, 1 edit, 2 thoughts`. Click it to expand or collapse the rows. Text, subagent and
  question calls, and errors end a run.
- **summary**: the same count rows, without expanding.

A spinner on the row means work in that run is still going.

## Links

Left click a link in a message (a bare URL or a `[label](url)` link) to open it. Dragging over a
link still selects text. URLs inside code blocks and tool output are not clickable. **Disable click
to open links** in `ctrl+o` (`/linkClick`) turns this off. **Link browser** (`/linkBrowser`) picks
which installed browser opens links, including links in dialogs; the list is rescanned each time it
opens, and **System default** resets it. If the picked browser is no longer installed, clicking a
link shows an error; pick another browser or **System default**.

## Pasting

Long pastes go into the prompt as plain text. **Enable paste summary** in `ctrl+o`
(`/pasteSummary`) collapses them to a `[Pasted ~N lines]` placeholder instead; the text is still
sent in full. Backspace at the end of a placeholder turns it back into editable text. The upstream
`experimental.disable_paste_summary` setting is ignored.

## Copying

`/copy` copies the last assistant reply. `/copy-all` copies the whole transcript. Messages sent with
slash commands copy as you typed them (`/review main`), both from a message's Copy action and in
`/copy-all` and `/export`; the expanded command text is left out. In a session,
click the folder path in the prompt footer to copy it; right click it to open the folder in your
file manager (Explorer on Windows).

## Context limit

**Context limit** in `ctrl+o` sets a token count, for all providers or one provider, and what
happens when a session reaches it: **Compact** (summarize in place), **Handoff** (start a follow-up
session with a summary and the same permissions), or **Off**. Changing the setting does not
interrupt running agents.

## Side questions

`/btw <question>` asks the current model one side question, using this session's history. The
answer shows in a dialog. It is not added to the conversation or the prompt history. Type `/btw`
alone to open an input box. It works while the session is busy, and Esc cancels it. Answers are
text only and stop after 120 seconds.

Only API providers support `/btw`. Claude Code and Cursor show "/btw is not available on
<provider> yet".

## Queued prompts

While the agent is busy, press `alt+q` (or `alt+return`, which Windows terminals take for
fullscreen; `cmd+alt+q` on a Mac) to queue your next prompt. Plain Enter still steers the running turn. These keys only
queue; for a newline use `shift+return`, `ctrl+return`, or `ctrl+j`.

Each waiting prompt shows above the prompt box with a `QUEUED` badge, up to three rows and then
`+N more`, until it is sent. The prompt border flashes when a prompt is queued (not when animations
are off). Click the rows to open Queued prompts. Scheduled prompts are not shown in these rows.

Queued prompts are saved in the database and send in order after each successful turn. An error
or a confirmed Esc interrupt pauses the queue. So does a server restart or `/revive`: the queue
stays paused until you resume it. The prompt footer shows how many prompts are queued and why the
queue is paused.

Slash commands queue too: `/review main` waits in the queue and runs as that command when its turn
comes, and a scheduled prompt can be a command as well. TUI commands such as `/btw` cannot be
queued. An editor selection attached to the prompt stays with it. A message with several commands
becomes one queued step per command ([Agents and Skills](Agents-and-Skills)); a later step with no
text asks for a prompt when its turn comes, and the queue waits for your answer.

Revive chains queue as well (`/revive` with commands around it, such as `/test /revive /ship`,
where `/test` and `/ship` are commands you define), but cannot be scheduled. When a
chain reaches the front, the oc window that has the session open runs it, and the queue reads
"Paused by a revive chain" until the chain finishes. Prompts queued behind it then run, even after
its revive. If no oc window has the session open, the chain and everything behind it wait.

The queue manager edits, cancels, and resumes entries. `ctrl+d` marks the selected entry red, and
`ctrl+d` again cancels it. The
manager has no key by default; see [Keybinds](Keybinds#keys). A due auto-resume waits while the
queue has unscheduled entries.

**Edit last queued prompt** in the command palette takes the newest waiting prompt out of the queue
and puts its text back in the input. Prompts with attachments stay queued; edit those in the
manager. It has no key by default (`session_queued_prompt_undo`).

## Scheduled prompts

In a session, type a prompt and press `alt+s` (or run **Schedule prompt** from the command
palette). Pick where it goes, then when:

- **This session**: sends here at that time, once the session is idle.
- **Fork of this session**: forks the session when the time comes, so the fork has everything up
  to then, and sends there.
- **New session**: starts a new session in the same project when the time comes.

Set the time with the segmented clock: `HH:MM:SS`, with AM/PM when **Time** in the oc palette
uses a 12-hour clock. There are no time presets or relative-time inputs.

- Left/right selects hours, minutes, seconds, or AM/PM.
- Up/down changes hours by 1, or minutes and seconds by 10. Hold Shift for 1-minute or
  1-second changes.
- Type digits to replace a section. Every two digits moves to the next section: typing
  `044530` from hours gives `04:45:30`.
- Change AM/PM in its section, then press Enter to schedule.

The time means its next occurrence: today, or tomorrow if it has passed. The picker shows the
date and time before you confirm. The agent, model, and reasoning setting are the ones selected
when you schedule.

Scheduled prompts sit in the queue manager with their time. They do not hold up ordinary queued
prompts, and a paused queue does not hold them. If a scheduled prompt fails to send, it becomes an
ordinary queued prompt in its session and the queue pauses, so you can edit, resume, or cancel it.

While oc runs, its server waits until the next due time and wakes early when the queue changes;
changes made by another oc server are picked up within a minute. A prompt that came due while oc
was closed sends when oc next starts. Native `opencode` has no resident server, so its schedules
only fire while it is open. Deleting the session deletes its scheduled prompts, including ones
meant for a fork or a new session.

Agents can schedule prompts too, with the `schedule_prompt`, `schedule_list`, and
`schedule_cancel` tools. Their prompts land in the same queue and use the agent and model of your
last message. Each fires once; to repeat, the scheduled prompt schedules the next one. Deny
`schedule_prompt` in your permissions to turn this off.

## Steering a running turn

A message sent with plain Enter while the agent is busy shows `QUEUED`. On Claude Code, a
plain-text message goes into the running turn: Claude reads it after its current tool call and
the badge changes to `SENT`. The reply then splits there: what Claude did before reading it stays
above your message, and the rest of the turn continues in a new reply below it, as with other
models. The message keeps a `read mid-turn` label to show it went into a running turn. To get a
separate answer after the turn, queue the question with `alt+q` instead. If an
oc tool such as a subagent batch is running, the message is delivered when that tool returns.
Background subagent and shell results go into the running turn the same way, so Claude keeps
working instead of being stopped.

A plain message keeps the running turn's settings: sent during a command's turn, it
stays under that command's rules until the turn ends. To leave those rules mid-turn, send a new
command or press Esc first. Some messages need their own step instead: messages with files or
agent mentions, messages on other providers, a different model, agent, or reasoning setting, and
commands or messages with their own different permissions, tool, system, or output-format
settings. For these, Claude's turn stops after its current tool call (or when the running oc
tool returns), and the message runs next under its own settings.

Click a `QUEUED` message for **Edit** (take it back and put it in the prompt) or **Delete**. During
a running Claude turn, oc holds the message until Claude's next tool call (or until a running oc
tool returns), so these work while Claude is thinking. Once it has been written to Claude, taking
it back is refused ("Too late to take back"), even if its read receipt has not arrived yet.
A message waiting to stop the turn can also be taken back until the turn stops; the turn then
carries on. On other models, the message waits until the model's current call (and any tools it
runs) finishes; Edit and Delete work until the next call starts and reads it, then they are
refused the same way.

Stopping the turn preserves genuinely pending messages for the next prompt. If unread messages
are already in Claude's input, oc stops that CLI process so they cannot start unattended work.
The next send may ask to start a fresh Claude conversation. A failed delivery-receipt save ends
the turn with an error instead of treating the message as successfully answered.

For a delivered message, **Revert whole turn** undoes the original prompt, the shared reply,
its file changes, and the messages sent into that reply. Revert while busy shows an error and
leaves the prompt alone. After a successful revert, the original turn's prompt is restored.

## Background shell

`bash` takes `background: true`. The job starts, and the call returns a job id at once. stdout and
stderr are logged under `shellJobs\<session>\<job>` in oc's state folder. The TUI shows each job's
status and a live tail.

- `bgStatus` lists jobs with their tails.
- `bgKill` stops a job's whole process tree.
- When a job ends, oc adds a notice to the session and wakes it, whether the session is busy or idle.
  The notice shows the end of the output and the log paths, so the agent can read the full log.
- Closing the server kills running jobs and keeps their logs. Deleting a session removes its logs.
  A restart marks running jobs as interrupted. Logs older than 7 days are removed.
- Background runs use the normal `bash` approval; there is no separate switch.
- `ctrl+shift+b` (`session_background`; `ctrl+b` in the opencode layout) moves a running `bash`
  call to the background without restarting it. The agent gets the job id and log paths at once,
  and the usual notice when the command ends. A moved command has no timeout; `bgKill` stops it.
- **Full output** under a running or background shell row opens a dialog that follows the command.
  Background jobs show the end of their log files; other calls show the output streamed so far (up
  to the last 30,000 characters). `↑`/`↓`, `pageup`/`pagedown` scroll, `end` follows new output.
  Palette **View shell output** (`session_shell_output`, unbound) opens it for the newest running
  command.

Retired bgShell plugin users: see [Companion Tools](Companion-Tools#bgshell-retired).
