oc runs the Claude Code CLI installed on your machine, signed in with your own account. Claude
Code keeps its own system prompt, built-in tools, transcript, and `/compact`. oc streams the
replies into the session, and the context % updates while a turn is still running.

- **Instructions:** Claude Code loads `~/.claude/CLAUDE.md` and the project's `AGENTS.md` itself.
  oc adds the rest when Claude's process starts: its global `AGENTS.md`, other `instructions`
  files, and text from system-prompt plugins. Changes apply when that process next starts.
- **Permissions:** on Claude Code 2.1.317 or newer, oc checks each of Claude's built-in tool calls
  against the active agent and command rules, including patterns and `ask`. If oc cannot answer,
  the call is blocked. A rule checks the call itself, not what an allowed script does later, so a
  read-only command needs no shell or a short shell allowlist.
- **Skills:** oc's skills load as native Claude Code skills. If `~/.claude/skills` has a different
  skill with the same name, oc's stays available as `oc:<name>`. An agent or command that denies
  `skill` turns Claude's `Skill` off too.
- **oc tools:** oc offers some of its own tools to Claude through the `proxyTools` setting. The
  default is subagents (`Task`), `run_after_turn`, `time`, and `schedule`; add `Question` for
  oc's question prompts. Subagents started this way show up in oc's sidebar. A command or skill
  can pick Claude's own tool or oc's for its turn with `toolHost` (see
  [Agents and Skills](Agents-and-Skills)).
- **Messages during a turn:** a message sent while Claude works goes into the running turn after
  its current tool call. See [Steering a running turn](Sessions#steering-a-running-turn).
- **Forks:** forking a Claude chat keeps its Claude conversation; a fork from an earlier message
  rewinds it to that point.
- **Scheduling:** `schedule` lets Claude queue a prompt for later (`schedule_prompt`,
  `schedule_list`, `schedule_cancel`). It lands in the session's queue like a prompt you
  scheduled yourself, survives restarts, and fires once. Claude Code's own `CronCreate` and
  `ScheduleWakeup` are off, so its `/loop` skill does not work under oc.
- **Tools oc turns off:** `EnterWorktree` and `ExitWorktree` (they move Claude into another
  folder that oc does not track), and `Workflow` whenever oc runs Claude's subagents.
  Background Bash jobs and `Monitor` still work, but end when Claude's process restarts (oc
  restart, a usage-limit account switch, `/reload`). A switch you make by hand waits for them.
  `Monitor` and `TaskStop` follow Bash: an agent or command that denies `bash` turns them off.
- **Todos:** with todos on, Claude's task list fills oc's todo list at the end of each turn.
- **Start fresh:** a new Claude conversation in an existing chat gets your last exchange, so it
  isn't starting blind.
- **Update:** `ctrl+o` has an **Update Claude Code** entry under **Updates**,
  alongside **Update all**, the other harness updaters, and **Update PowerShell**
  (Windows: updates the PowerShell 7 MSI install after a UAC prompt; open PowerShell windows
  keep the old version until reopened, and Windows may ask for a restart; macOS: updates
  PowerShell the way it was installed, so Microsoft's installer asks for your Mac password,
  Homebrew runs `brew upgrade powershell`, and the .NET tool runs `dotnet tool update`, while a
  tar.gz or unknown install is only checked and listed under "Update by hand"), and **Update
  WezTerm** (the nightly build, since WezTerm's last stable release is from 2024: macOS
  reinstalls the Homebrew `wezterm@nightly` cask, Windows runs the nightly installer into
  `Program Files\WezTerm` after a UAC prompt; open WezTerm windows, including the one oc runs in,
  keep working on the old version until WezTerm restarts; other WezTerm installs are only
  checked and listed under "Update by hand"). Only programs found on your machine get an entry
  and a row in **Update all**; one installed later appears the next time you open the palette.
  A toast shows each
  item's progress: download percent, verifying, and installing time. **Auto confirm updates**
  installs without the confirm prompt, which can close Claude Desktop, Cursor, and ChatGPT
  without asking. Account switching, warm-up, and auto-resume stay under **Third party harness
  management**. Running chats keep the old CLI until their process restarts.

If Claude says your account isn't logged in, run `claude auth login` and resend your message.

## Models

Claude models come from the models.dev catalog, with effort levels as variants and a **Fast** twin
for each model the catalog prices a fast mode for. Claude Mythos models are added next to their
Claude Fable twins. Mythos only works on accounts Anthropic invited: on any other account the turn
fails with a note naming the account and the Fable model to pick instead. **Update model list**
under **Updates** in `ctrl+o` refreshes the catalog when no session is running.

## Several Claude accounts

List Claude config folders in `accounts` and oc treats them as one account:

```jsonc
"provider": { "claude-code": { "options": { "accounts": ["~/.claude", "~/.claude2"] } } }
```

A chat stays on one login until Claude rejects a request for usage, then continues the same turn on
the login with the most 5-hour usage left, as last read by the sidebar. Logins already at 100%
(5-hour or weekly) are skipped. **Claude account failover** in `ctrl+o` changes this: **Auto**
(the default) switches as above, and **Ask** asks in the running turn which login to continue on,
with a **Stop** answer that ends the turn so auto-resume can wake it after the reset. It is saved in `oc.json` as
`claudeFailover`. Subagents, and agents without the question tool, always switch automatically.

**Switch Claude account** in `ctrl+o` picks a login by hand for every chat, and **Switch Claude
account (this session)** for the open chat only; on Home it applies to the next chat you start from
the prompt. These, and **Claude account failover**, show only
with two or more `accounts`. When `accounts` is unset, the login is `CLAUDE_CONFIG_DIR` when set,
else `~/.claude`. The choice applies at once to new chats and subagents; a chat
that is mid-turn or has background jobs running finishes that work on its current login and moves
on its next turn. The sidebar shows a usage row per account with `«` on the one the chat is using
now. Your pick survives `/revive` and restarts: only a usage rejection or another pick changes it.

When every login shares `~/.claude`'s `projects` folder, a chat that moves to another login keeps
its Claude Code conversation: Claude resumes the same transcript there with its full memory of the
chat, also when it later moves back. Without sharing, the new login starts a new Claude
conversation that gets the last exchange and can read earlier turns. To share the folders of
logins you already have, close oc and every `claude` window, then run
`.scripts\shareClaudeProjects.ps1` from the oc repo (a dry run that lists what would move), and
again with `-Apply`. It merges each `~/.claudeN\projects` and `tasks` into `~/.claude` without
overwriting anything and links them back. The first reply after a move rebuilds Claude's prompt
cache on the new login, so it uses a bit more of that login's usage than a normal turn.

**Claude accounts** in `ctrl+o` manages the list. It shows each account with its signed-in email,
plan, and any usage limit, and lets you:

- **Add account**: creates the next free folder (`~/.claude`, then `~/.claude2`, `~/.claude3`, ...),
  links its `CLAUDE.md`, `settings.json`, `commands`, `skills`, `plans`, `projects`, and `tasks` to
  `~/.claude` (each one that exists there), adds it
  to `accounts`, then signs it in. On Windows, file links need Developer Mode.
- **Sign in** / **Sign in again**: runs `claude auth login` for that folder in this terminal. Use it to
  put a different login in the same slot; oc then forgets that slot's old usage limit.
- **Rename**: sets the name shown everywhere (sidebar, switch dialogs, failover). Without a name an
  account shows as `claude1` (`~/.claude`) or `claudeN` (`~/.claudeN`). Names are saved in `oc.json`
  as `claudeAccountNames`, keyed by the `accounts` entry, for example
  `"claudeAccountNames": { "~/.claude2": "Pro" }`.
- **Sign out**: runs `claude auth logout` for that folder.
- **Remove from pool**: takes it out of `accounts`. The folder and its login stay on disk.

Adding or removing an account saves `opencode.jsonc`, which reloads oc's config the same way
changing an agent's model does.

An agent can prefer one login with the `claudeAccount` key, set to a folder from `accounts`
(`claudeAccount: "~/.claude4"`). Each new chat or subagent for that agent starts on that login and
stays there. If it is already at its limit, the chat starts on the usual login instead; if it hits
the limit later, the chat moves on like any other. A folder not in `accounts` is ignored. When you
add a Claude subagent from the **Subagents** dialog with two or more accounts, a **Claude account**
step sets this key (**No preference** leaves it out).

### API credit rollover

A Claude Console API key, such as the monthly API credit that comes with Max, Ultra, and Team
plans, can be one more Claude account. It runs the same Claude Code with the same tools, settings,
and skills as your logins; only the billing differs. Add `apiAccount` to the `claude-code`
provider options and run `/revive`. The simplest way keeps the key in the OS keychain (macOS
Keychain, Windows Credential Manager):

```jsonc
"apiAccount": { "keychain": true }
```

Then run **Set Claude API key** in `ctrl+o` and paste the key. Or keep it in a file of its own
(never in the config file itself): `"apiAccount": { "apiKey": "{file:~/.config/opencode/secrets/claudeCredit.key}" }`.
`{env:NAME}` works too, but oc only sees a variable set after every oc process and terminal has
been closed. Name it like a login in `oc.json` `claudeAccountNames` (`"~/.claudeApi": "Team API"`).

The key gets its own folder, `~/.claudeApi` (`dir` sets another), linked to `~/.claude` like an
added account. Don't list that folder in `accounts`. You can use it in these places; every picker
marks it **bills API credits**:

- **Switch Claude account**: every new or unpinned chat uses it, after a confirm. When the credit
  runs out, oc goes back to your best login.
- **Switch Claude account (this session)**: this chat only. On Home it picks the account for the
  next chat.
- An agent's `claudeAccount: "~/.claudeApi"`.
- As a last resort: when a turn hits the limit and every login is limited, oc asks
  **Continue on API credits?** in that turn. **Use API credits** keeps that chat on the key until
  any login resets. **Stop** waits for the reset. Subagents never use the key on their own.

**Claude API credit rollover** in `ctrl+o` (shown only with `apiAccount` set) changes the last
resort: **Ask** (the default), **Always** (no question), or **Off**. It is saved in `oc.json` as
`claudeApiRollover`.

When a login refuses only one model (for example a model that needs extra usage your organization
turned off), oc sets that model aside on that login and tries your other logins, then the
rollover. Other models keep using the login.

Credits expire monthly. Turn off auto-reload, or set a spend limit, in the Console if you never
want to pay past the included credit.

## Schedule Claude warm-up (beta)

oc can send a tiny scheduled Haiku greeting for each connected Claude subscription login so an
idle five-hour usage window may start before your main work. Greetings are separate from ordinary
chats and do not appear in the session list.

Requires Claude Code 2.1.293 or later and a stored Claude subscription login. API-key and
third-party-provider logins are not eligible. An unsupported CLI reports an update requirement.
If the CLI is missing, no connected-account warm-up entries appear.

### Palette entries

`ctrl+o` under **Claude** lists one entry per account:

```text
Schedule Claude warm-up: Pro
Schedule Claude warm-up: you@example.com
```

Each label is the account's saved name, else its email. Accounts signed in on this machine come
first, then other accounts in your shared settings, so an account with no login here can still
have an entry.

Esc in the schedule editor returns to the menu that opened it. Esc from a times or preset
screen returns to the schedule editor first. Returning restores the highlighted item and
search text, so you land on the row that opened the screen you just left.

Signing out keeps the account's entry and schedule. Its editor shows **Not signed in here:
another machine sends it**, and only a machine where the account is signed in sends its greetings;
if several are, one of them sends each slot. A temporary status-probe error keeps the last known
account list and displays the error.

Schedules sync with the rest of `oc.json`. Which logins count as signed in here comes from the
global `accounts` list in `opencode.jsonc` only. A project file that overrides
`provider.claude-code` for that project does **not** schedule background warm-ups for that
override.

### Defaults and schedule shape

| Setting | Default |
|---|---|
| Enabled | Off until you save a nonempty schedule |
| Times per day | Up to 24 distinct `HH:mm` values |
| Time format | Typed as 24-hour `HH:mm` (for example `07:00`, `12:00`, `22:00`); shown in the **Time** clock format |
| Time zone | The **Time** zone in the oc palette (shown on the dialog) |
| Modes | **Every day** (one list) or **By weekday** (seven day rows) |
| Empty day | No warm-up that day |
| Pause | Keeps all times; only sending stops |
| Clear everything | Saving an entirely empty schedule turns warm-up off |

Shipped builds start with no enabled times. Switching between **Every day** and **By weekday**
in the editor only applies when you **Save** (weekday mode starts with seven identical rows;
daily mode takes Monday's times from weekday mode).

### Schedule presets

**Save preset…** saves the schedule currently shown under a name, including edits you have
not applied yet. You can keep multiple presets for **Every day** or **By weekday** schedules,
including days with no times. Reusing a name asks before replacing it; names ignore case and
surrounding spaces.

**Load preset…** opens a searchable list and copies the selected schedule into the editor.
Review or adjust the times, then press **Save** to apply them to that account. Saving or loading
a preset does not start or pause warm-ups. Esc returns from either preset dialog without
discarding your schedule edits.

Presets survive restarts and are shared across accounts and projects using the same local
state directory, including oc and native opencode. Each preset is an independent copy of the
times: it uses the current **Time** zone and clock format. Replacing a preset does not change
accounts that previously loaded it.

### While you edit times

For each complete valid `HH:mm` while typing or pasting, the dialog shows an **Est. reset** time
five hours later, including next-day rollover (for example `22:00` → `03:00` the next day).
Incomplete tokens such as `07:` have no preview yet.

> [!NOTE]
> Previews are labeled **If this starts a new 5-hour window.** They are estimates for ordinary
> days, not Claude's live reset clock and not a promise that an already-active window will move.
> Previewing never sends a message or reads usage.

The saved view also shows the next scheduled attempt (with the server time zone) and the **latest**
attempt only: time plus outcome, or **No attempts yet**. There is no run history.

### If the schedule file is damaged

Schedules are stored in `oc.json` under `claudeAccounts`, keyed by account email. If one
account's schedule there is invalid, that account shows as not configured with no warning, and
the other accounts keep running; saving a valid schedule replaces it. If `oc.json` cannot be
read, fix that file first. The last attempt and claimed slots are kept in
`~/.local/share/opencode/claude-code/warmup-state.json`; if that file is damaged, only that
record is lost, not your schedules.

### When greetings run and what they skip

The server listener fires each due time while the server is running. You do not need a TUI window open.

| Host | Background warm-ups |
|---|---|
| Resident `oc` (`oc` / `occ`) | Continue after you close every TUI while the server stays up |
| Native `opencode` | Only while that `opencode` process is alive |

If the PC sleeps, the server stops, or a tick is late by more than about a minute, oc catches up
only the latest missed slot per account from the last five hours. It does not send a burst of
back-to-back greetings.

Each greeting is one small CLI call (Haiku, low effort, no tools, not stored as an oc session).
A greeting can still run when a TUI is already open.

### What success means (and does not)

Paid Claude plans share **five-hour session** limits and **weekly** limits across Claude.ai,
Claude Code, and Desktop for the same account. Model, effort, context, and tools affect
consumption. Warm-up aligns timing when the account is idle; it does **not** add weekly
allowance or reserve usage.

> [!WARNING]
> First-message anchoring after idle is reported by third-party tools but **not** guaranteed by
> Anthropic. Treat **Claude Settings → Usage** as the source of truth. A greeting during an
> already-active window cannot move that window's reset. A warm-up more than five hours before
> work may expire before it helps.

When a send completes successfully, the outcome is **Prompt sent**, not “window started” or
“reset scheduled.” A rate-limited or failed attempt is a failed warm-up, not proof that a window
was anchored.

If the account has **extra usage** (or similar paid overflow) enabled, a warm-up at the limit may
still bill. oc does not promise free requests. See [When usage runs out](#when-usage-runs-out) for
auto-resume and context-limit behavior during normal chats.

## When usage runs out

- **Auto-resume:** when every account hits its limit, oc can continue the session by itself after
  the reset. Open **Claude auto-resume** under **Claude** in `ctrl+o` to turn
  it on using the **Auto-resume: on/off** toggle and to see or cancel scheduled resumes.
  Turning it off also cancels every queued wake (parent and subagents). Esc on a session drops that
  session's queued wake. It stops after 5 automatic resumes in a row, or
  when you send a message yourself. Off by default.
- **Context limit:** see [Sessions](Sessions#context-limit).

The footer (`resumes at 13:01` or `resumes at 1:01 PM`) and the scheduled resume list follow
**Time** in the oc palette, like every other time oc shows.

## Claude provider options

Set these under `provider.claude-code.options` in `opencode.jsonc`.

| Key | Values | Default | What it does |
|---|---|---|---|
| `cliPath` | Executable path or command | `claude` | Selects the Claude Code executable. |
| `cwd` | Directory path | Session directory, then live process directory, then captured project directory | Overrides the working directory for Claude child processes. |
| `accounts` | Array of Claude config directories, in order | Unset; the CLI's normal login | Pools several Claude logins as one account. |
| `defaultSubagentModel` | Model identifier | Unset | Supplies a fallback Claude model for discovered subagents without a full provider/model pin. |
| `skipPermissions` | Boolean | `true`, unless a permission preset overrides it | Enables Claude CLI permission bypass for ordinary tool-enabled turns. |
| `permissionMode` | `acceptEdits`, `auto`, `bypassPermissions`, `default`, `dontAsk`, `plan` | Unset | Selects Claude Code's permission mode. |
| `permissionPreset` | `read-only` | Unset | Applies a read-only bundle that overrides bypass, permission mode, proxy selection, and tool restrictions. |
| `mcpConfig` | String or array of strings | Unset | Supplies additional MCP configuration to the Claude provider. |
| `strictMcpConfig` | Boolean | Unset for ordinary turns; forced true for command and text-only turns | Restricts Claude to the supplied MCP configuration. |
| `proxyTools` | Case-insensitive names: `task`, `task_batch`, `task_cancel`, `question`, `session_tail`, `run_after_turn`, `time`, `schedule_prompt`, `schedule_list`, `schedule_cancel`, `schedule` | `Task`, `run_after_turn`, `time`, `schedule` | Exposes selected oc tools through Claude's proxy. `Task` also adds `task_batch` and `task_cancel`; `schedule` adds `schedule_prompt`, `schedule_list`, and `schedule_cancel`. |
| `apiAccount` | Object: `apiKey` or `keychain: true`, `dir` | Unset; `dir` defaults to `~/.claudeApi` | Adds a Claude Console API key as an account you can pick globally, per chat, or per agent, and as a last resort. See [API credit rollover](#api-credit-rollover). |
| `claudeSettings` | Object of Claude Code `settings.json` keys | Unset | Applies these settings to every Claude process, whichever pooled account runs it (for example `{ "autoCompactEnabled": true }`). Takes effect when Claude's process next starts. oc logs a warning at startup when pooled accounts disagree on a key this does not pin. |
| `proxyOpencodeTools` | Array of oc registry tool names, matched case-insensitively | Empty/unset | Forwards additional named oc tools (for example `clipboard`) through the proxy using the calling agent's permissions. `jev_*` entries are skipped quietly while no Jev key is set, and `cua_*` entries while cua-driver is not installed. |
| `stripContextReminders` | Boolean | `false` | Removes DCP reminder blocks when no reachable compress proxy needs them. |
| `extraDisallowedTools` | Array of Claude built-in tool names | Empty/unset | Disables additional Claude tools by name. |
| `proxyToolTimeoutMs` | Object mapping tool names to nonnegative milliseconds; `0` removes a deadline | Task, task_batch, and question have no deadline; other tools: `600000` | Overrides proxy tool deadlines. Values are capped at `2147483647`. |
| `ignoreAnthropicApiKey` | Boolean | `false` | Removes Anthropic API credentials from Claude child environments so stored subscription login can be used. |
| `idleProcessTimeoutMs` | Milliseconds; omit or use `0` to disable | Disabled | Stops an idle retained Claude worker while keeping its session available for resume. |
| `turnStats` | Boolean | `false` | Adds cost, duration, and token summary beneath finished Claude replies. |
| `webSearch` | `claude`, `disabled`, or an oc tool name | `claude` | Uses Claude's own search, disables it, or routes it through the selected oc search tool. |
| `hotReloadMcp` | Boolean | `true` | Reopens the retained Claude process between turns when oc MCP configuration changes. |
| `multiStepContinuation` | Boolean | `true` | Adds a prompt hint encouraging Claude to continue multi-step work within one turn. |
| `autoContinueIncompleteTurns` | Boolean or `smart` | `smart` | Continues incomplete Claude results within the same oc turn when enabled. |
| `logging.file` | Boolean | `false` | Enables the Claude provider's file log. |
| `logging.dir` | Directory path | `~/.local/share/opencode-claude-code/` | Sets the provider's file-log directory when file logging is enabled. |
| `logging.mode` | `silent` or `debug` | `silent` | Chooses whether lower-level provider log messages are also echoed to the TUI. |
| `logging.level` | `debug`, `info`, `notice`, `warn`, `error` | `info` | Sets the minimum provider log level. |
