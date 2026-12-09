How oc extends OpenCode's slash commands, skills, agents, and agent tools.

## Commands and skills

- **Built-in commands:** `/init` (guided `AGENTS.md` setup), `/review` (review changes), and
  `/prompt` (below).
- **Your own commands:** add Markdown files to `~/.config/opencode/commands` (or a project's
  `.opencode/commands`; a `command` folder also loads). Command names such as `/test` or `/ship` in
  these pages are examples of commands you define. A file with a built-in command's name replaces
  the built-in.
- **Handoff prompt (`/prompt`):** the agent writes a prompt you can paste into a new session to
  carry on this session's work: goal, files, decisions, what is done, remaining steps, and how to
  check the result. `/prompt <focus>` limits it to part of the session. The turn cannot edit files.
  When it finishes, oc copies the prompt (only the text inside its code block) to the clipboard and
  shows "Prompt copied to clipboard". The copy happens when the run ends while the tab shows that
  session, even with the terminal in the background, or the first time you open the session after.
  If the reply has no prompt block, a toast says so; `/copy` then copies the whole reply.
- **Hot reload:** add or edit a command or skill file, including in a new `.opencode` folder,
  and the next `/` menu has the change. If a file breaks, oc keeps the last version that worked
  and shows a toast.
- **Other harnesses' skills:** oc palette (`ctrl+o`) **Claude Code skills** and **Codex / Agents
  skills** turn loading of `~/.claude/skills` and `~/.agents/skills` on or off. Claude Code's
  folder is off by default, because it holds Claude's own claude.ai skills, which need
  Claude-only tools; `~/.agents/skills` is on. When on, oc reads `~/.claude/skills` the way
  Claude Code does: only `~/.claude/skills/<name>/SKILL.md`, never the deeper `synced` or `.trash`
  copies. The change applies at once, without a restart, and
  is saved as `skills.claude_code` / `skills.agents` in `opencode.jsonc`. A project's own
  `.claude/skills` and `.agents/skills` folders always load.
- **Labels:** the `/` menu marks where each entry comes from: `:(oc)`, `:(command)`, `:(mcp)`,
  `:(skill)`. A command wins over a skill with the same name.
- **Favorites:** `ctrl+f` in the `/` menu pins an entry to the top of the empty search.
- **Menu order while typing:** an exact command name comes first, then an exact alias, then the
  entry you last picked for the same text (pick `/revive` after typing `/re` once and `/re` keeps
  offering it first), then fuzzy matches. When entries appear or vanish while you type nothing new,
  the highlight stays on the same entry.
- **Aliases:** `aliases: [push]` in a command file's frontmatter puts that command first when you
  type `/push` in the menu, and a typed `/push` anywhere in a message runs it like its real name,
  including queued prompts (`alt+enter`) and messages with several commands. Aliases match exactly.
  A real command name wins over another command's alias, and two commands sharing an alias give it
  to the first one listed. `oc run` and ACP editors still need the real name.
- **One command:** put it anywhere in the message; all your text is its request.
- **Several commands run in order:** a message with two or more commands is split into steps that
  go through the queue, one turn each, each under its own rules only (rules never merge). Text
  before the first command is its own plain message; each command gets the text after it. Back to
  back commands give the following text to the first one: `fix the typo /imp in app.tsx /verify`
  runs "fix the typo", then `/imp in app.tsx`, then `/verify`; `/spit /think plan X` runs
  `/spit plan X`, then `/think`. When a later command reaches its turn with no text, oc asks: type a
  prompt, **Send blank**, or **Skip**. `whenBlank: send` in a command file's frontmatter sends it
  blank without asking. Several commands cannot be scheduled. Commands are read only from text
  you type: a pasted block that mentions `/test` never runs it. Drafts with commands can be queued
  (see [Sessions](Sessions#queued-prompts)); shell drafts and TUI-only commands such as `/btw`
  cannot.
- **The last command stays active:** after a command, your plain messages keep running under its
  rules and role until you send another command, and the prompt bar shows it (`/spit` beside the
  agent). The model sees one line saying which command is active and that a plain message is not a
  new run of it. While a command is active the model can ask to switch with the `mode_switch` tool:
  oc shows a form, and nothing switches unless you pick **Switch**. It can only propose commands
  with `suggest: true` in their frontmatter, or none. A command that denies unlisted tools
  (`"*": deny`) must allow `mode_switch` for the model to ask. To keep work in the right command,
  deny it by path: for example, an implementation command that denies edits to your mockups folder
  makes the model ask to switch to your planning command instead of editing mockups itself.
- **Sent command messages:** show the command names in gray and your request below. Click a
  command name to expand or collapse the full text sent to the model. Revert, edit, and fork put
  the commands and request back in the prompt.
- **Per-command permissions:** a `permission:` block in a command file's frontmatter (`allow` or
  `deny` per tool) applies to that command's turn and to plain messages while it stays active.
  For example, a planning command can allow
  writing plan files and nothing else, or a command can allow `session_complete`.
- **Which tools a command uses on Claude Code:** commands keep Claude Code's own tools (Bash,
  Read, Edit, Skill, ...). A tool switches to oc's version only when the command limits it, for example
  edits allowed only in a plans folder, because only oc can check those limits. Override this per
  tool with `toolHost:` in a command or skill file's frontmatter:

  ```yaml
  toolHost:
    "*": auto      # default for every tool
    bash: harness  # always Claude Code's own Bash
    edit: oc       # always oc's edit tool
  ```

  `auto` picks as described above, `oc` always uses oc's tool, and `harness` always uses Claude
  Code's own tool, even if the command limits it. A tool the command denies stays off either way.
- **Push commands:** `pushSession: true` in a command file's frontmatter marks a commit-and-push
  command. Started as a session's first message, it names the session after the command and the
  pushed commit, and lets the session auto-delete
  ([Sessions](Sessions#names)).
  Claude Code's WebSearch has no oc version, so it follows the command's `websearch` permission,
  and `websearch: oc` turns it off. Normal oc models always use oc's tools.

## Agent files

- Agent files load from `agents/` or `agent/`; primary modes also load from `modes/` or `mode/`.
- **Hot reload:** add, edit, or remove an agent file in `agents/` (for example a new entry in
  `agents/sub/general.md`) and the next task call can use it, without a restart. If a file breaks,
  oc keeps the last version that worked and shows a toast. A Claude Code chat sees new names in its
  task tool's list after its Claude process restarts, but it can already call them by name.
- Plugin changes to agents remain applied after hot reload. Fields the plugin did not change
  still follow your agent-file edits.
- Not hot reloaded: files a `{file:...}` prompt points to, `agent` blocks in `opencode.jsonc`, and
  a config folder that did not exist when oc started. Use `/reload` for those.

### Reasoning levels

One subagent entry can offer several reasoning levels (the model's variants) instead of one entry
per level. List them under `reasoning`, each `on`, `off`, or `manual`:

```yaml
---
mode: subagent
agents:
  reviewer:
    model: openai/gpt-6.1-sol
    reasoning: { low: on, medium: on, high: manual }
    description: Code review.
---
```

- Agents see `- reviewer: reasoning low|medium. Code review.` and call it as
  `subagent_type: "reviewer:low"`. A level is required; calling `reviewer` alone fails with the
  list of valid calls.
- `manual` levels are not listed to agents but work when named, for example when you ask for
  `reviewer:high`. `off` (or leaving the level out) refuses it.
- A level the model does not publish is refused. An entry with `reasoning` needs a `model` and
  cannot also set `variant`; a name cannot contain `:`. Either mistake rejects the file, and oc keeps
  serving its last good version.
- The same `<agent>:<level>` form works in a command's `agent:` (with `subtask: true`), in
  `default_subagent`, and in a typed `@reviewer:high` mention. The level sets that call's variant; it
  cannot be combined with the task tool's `model` override.
- Session switches, `task` permission rules, and `task_id` resumes go by the agent name, so
  switching `reviewer` off blocks every level. A resume may use a different level.
- The older `variants:` list in agent files is no longer supported.

## Managing subagents

Open `/viewSub` to list subagents, grouped by provider, then model. An entry with reasoning levels
shows its `on` levels on the right, `manual` ones and a pinned Claude login dimmed. The built-in
`general` and `explore` agents come first under **Native**: **Enter** on one picks a new model,
then a reasoning effort (**Auto** lets each task call choose). **Enter** on an entry with reasoning
levels lists the model's levels; **Enter** on a level cycles it off → on → manual and saves at
once. **Enter** on any other entry copies its name. Choose **Add subagent…** or press **Ctrl+A**,
select a model, and select its levels; this creates one entry with those levels on (`xhigh` and
`max` start as manual). For a Claude Code model with two or more Claude logins, pick the login the
entry prefers, or **No preference**. Then edit the suggested name.

Press **Ctrl+D** twice on a selected entry to delete it. This shortcut works only in the
Subagents dialog and only for entries in an editable agent file. The list refreshes after
adding or deleting. Keys are in the
[keybind list](https://github.com/fosterbarnes/oc/blob/main/docs/keybinds.md).

**Subagent agent** (`/defaultSubagent`) in the oc palette sets `default_subagent` (one choice per
`on` level for entries with reasoning levels), and
**Subagent model** (`/defaultSubagentModel`) changes that agent's model.

New entries go to `~/.config/opencode/agents/sub/general.md`; the `subagentFile` setting in
`opencode.jsonc` can select another existing agent file. Toggling or deleting edits whichever agent
file defines the entry. Keep that file under a loaded
`agents/` directory so its entries are discovered and hot reloaded. Edits preserve comments and
the Markdown body; malformed YAML or unsupported mapping layouts are rejected without writing.

### Per-session on/off

**Session subagents** (`/sessionSub`, or the **Subagents** button in the sidebar) switches subagents
on or off for the current chat only. Agent files and config are untouched. **All subagents** removes
the task tool from that chat. Switched-off subagents leave the task tool's list and their calls are
refused. The sidebar button shows how many are off. A change applies from the next message. Naming an
agent yourself with `@agent` still runs it. A Claude Code chat keeps its old list until its Claude
process restarts, but calls to switched-off subagents are still refused.

That switch does not stop subagents that are already running. **Stop session subagents** (`/stopSub`)
aborts every child of the current chat and keeps the parent and its history. Esc on the parent chat
works in stages: while the main turn runs, an interrupt (Esc twice) stops only that turn and
background subagents keep running; another interrupt with the turn stopped stops the running
subagents. In a subagent's view,
Esc stops only that subagent. None of these deletes the session. Agents can stop one background
subagent they started with the `task_cancel` tool; its session keeps the work so far.

### Subagent usage in the prompt bar

The bar under the prompt shows each subagent's context use next to the chat's own tokens and cost,
for example `Explore 45%, General-2 12%, General-1 30% +2`. Entries are the chat's running
subagents, newest first, three at most with `+N` for the rest. Running subagents with the same name
are numbered oldest first and renumber when one finishes. A single running subagent shows its
model, effort, and tokens instead, for example `↳General-gpt-5.6-sol-Low 10.3K (10%)`. A subagent
leaves the bar when it finishes. **Hide subagent usage** / **Show subagent usage** (`/subagentUsage`) toggles this; it is on
by default and the choice is kept.

### Live subagent cards

While a `task` subagent runs, its line in the transcript becomes a panel: a header with the agent,
task, model, and context use, over its newest tool calls, thinking, and output. It goes back to one
line when the subagent finishes. **Subagent live rows** (`/subagentRows`) sets the panel height:
off, or 2 to 10 rows (default 4).

## Tools

- **Time:** the `time` tool gives agents the local date, time, and time zone in a few tokens.
- **Jev:** `jev_classify`, `jev_check`, `jev_score`, `jev_rank`, and `jev_ask` call TypeSafe's Jev
  classifier directly, with no MCP server. They appear only once a Jev key is set: ctrl+o, **Jev key**
  (or `/jevKey`) saves one, no restart needed. `TYPESAFE_API_KEY`, if set where oc runs, takes
  precedence. Without a key oc stays quiet; no warning appears. One `jev` permission covers all five. For Claude models, add the five names to the Claude provider's
  `proxyOpencodeTools`.
- **GUI apps (cua-driver):** when [cua-driver](https://cua.ai/docs/cua-driver) is installed, agents
  get `cua_windows`, `cua_launch`, `cua_observe`, `cua_act`, `cua_verify`, `cua_close`,
  `cua_takeover`, and `cua_raw`, with no MCP server entry. oc starts one driver process when an agent
  first uses them and stops it after 10 idle minutes. Input goes to app windows in the background
  without stealing focus. The `cua` permission asks before foreground input, closing an app oc did
  not launch, file uploads and downloads, or capturing the whole screen. Reading the clipboard is
  blocked: oc reads it only when you paste.
  `cua_takeover` asks once to allow foreground input for a set number of minutes, for when you step
  away. Set `CUA_DRIVER_PATH` if the driver is not on PATH or in its default install folder. For
  Claude models, add the eight names to `proxyOpencodeTools`.
- **Skill hint for subagents:** while a Jev key is set, Jev reads each new subagent's
  task and adds one line naming the skill that fits it, or saying none does. The subagent decides
  whether to load it. The task text is sent to TypeSafe; clear the key to turn this off.
- **Images:** in WezTerm, `ctrl+v` attaches a copied image file or image data. The image is saved
  to `%LOCALAPPDATA%\oc\images` (on macOS, `images` in oc's data folder; set
  `attachment.image.save_dir` in [Configuration](Configuration) to change it) and the agent gets
  its path. Clicking an `[Image N]` chip in the prompt opens a preview dialog with the image's name, size, and dimensions, and the image itself
  in terminals that support Kitty graphics or Sixel. **Enable image paste preview** in `ctrl+o`
  (`/imagePreview`) also opens it on every paste. **Clear saved images** in `ctrl+o` empties that
  folder. Images also paste into a question's **Type your own answer** and **dismiss with message**
  fields: the field shows `[Image N]`, and the agent gets the saved path with your answer. Other
  text fields show a toast instead.
- **Background shell:** `bash` takes `background: true` to start a job that keeps running.
  `bgStatus` and `bgKill` manage it. It uses the normal `bash` approval. Details are on
  [Sessions](Sessions#background-shell).
- **Sub-agent model:** the `task` tool takes an optional `model`: `provider/model`, or
  `provider/model#variant` for a variant. It applies to that one call. This picks the model only;
  the child agent's permissions and prompt do not change, and the parent's reasoning effort is not
  passed down. On Claude, an explicit model overrides an agent's `forceModel` and
  `defaultSubagentModel` for that turn. The task row shows the `provider/model#variant` in use.
- **Background subagents:** the `task` tool takes `background: true` to start a subagent and
  return at once; the agent is told when it finishes. While a subagent runs in the foreground,
  `session_background` (oc: `ctrl+shift+b`) moves it to the background. This is always on, in
  both `oc` and `opencode`; no environment variable is needed.
- **Models:** the `models` tool searches the models oc can use (by name, id, or provider) and
  returns exact `provider/model` ids with their variants, so an agent can turn "use sonnet" into a
  valid `task` `model`. Only the newest model in each family is listed unless it asks for all.
- **Session rename:** the `session_rename` tool lets an agent rename the current session (or one
  by id). It counts as a manual rename, so automatic names do not overwrite it. Deny the
  `session_rename` permission to turn it off.
- **Clipboard:** the `clipboard` tool lets an agent put text on your clipboard ("copy that for
  me") instead of asking you to copy it. It can only write, never read. oc copies the text itself,
  even with no oc window open, and the agent is told if the copy failed. A code fence around the
  whole text and trailing newlines are dropped, so a pasted command does not run on its own. The oc
  window showing the session shows a "Copied to clipboard" toast and, over SSH, also copies to your
  local terminal (if it supports OSC 52). The `⧉ Copied ...` row stays visible even with tool
  details hidden; click it to copy the text again. Limit 64 KB. Set the `clipboard` permission to `ask` or `deny` to confirm or block it. Claude
  Code sessions see it only when `clipboard` is in the provider's `proxyOpencodeTools` list.
- **Search and file paths:** `grep` takes `literal: true` to match the pattern as plain text and
  `caseSensitive: false` to ignore case. `glob` takes `hidden: true` to include dot files and dot
  folders. `edit`, `write`, and `apply_patch` expand `~` to your home folder.
- **Shell environment:** commands run by `bash` see `AGENT=1`, `OPENCODE=1`, `AI_AGENT`
  (`opencode` unless already set), and `OPENCODE_SESSION_ID`, so scripts can tell they run under
  an agent.

## Agent settings

Set these in `opencode.jsonc`:

| Key | Values | Default | What it does |
|---|---|---|---|
| `agent.<name>.tab_order` | Finite number | Unset; alphabetical after numbered agents | Sets an agent's position in agent cycling (`shift+tab` in the oc layout, `tab` in opencode). The default agent stays first. |
| `agent.<name>.display_name` | String | Title-cased agent name | Sets the readable agent label shown in the TUI. |
| `default_subagent` | Existing agent name, or `<agent>:<level>` for an agent with reasoning levels | Unset | Chooses the child agent when a task does not specify `subagent_type`. |
| `instructionsByModel` | Map of `provider/model` glob patterns to arrays of paths/URLs or `{ "base": "..." }` | `{}` | Adds matching model instructions and can replace the built-in model prompt with a matching base file. |
| `agent.<name>.forceModel` or `agent.<name>.options.forceModel` | Claude model name | Unset | Overrides the Claude model for this agent unless it pins a full provider/model identifier. |
| `agent.<name>.reasoningEffort` or `agent.<name>.options.reasoningEffort` | `minimal`, `low`, `medium`, `high`, `xhigh`, `max` | Inherited effort | Gives a Claude agent its own reasoning effort instead of the caller's effort. |

See [Configuration](Configuration) for the complete settings reference.
