Every setting oc adds on top of [OpenCode's own settings](https://opencode.ai/docs/config/). Most
of these can also be changed from `ctrl+o`; you only need this page to edit files by hand.

Global files live in `%USERPROFILE%\.config\opencode\` (macOS: `~/.config/opencode/`). A default is
what happens when the key is left out.

| File | Holds |
|---|---|
| [`oc.json`](#ocjson) | Launcher, background server, revive, startup animation |
| [`opencode.jsonc`](#opencodejsonc-oc-additions) | Todos, context limit, images, agents, permissions, [model compatibility](#model-output-and-compatibility) |
| [`tui.json`](#tuijson-or-tuijsonc) | Editor, sidebar, sub-agent tabs, keys |
| `provider.claude-code.options` | See [Claude Code](Claude-Code#claude-provider-options) |
| `sidebar.json` | See [Sidebar](Sidebar#sidebar-settings) |

## `oc.json`

`oc config get` displays the stored object. `oc config set <key> <value>` writes supported CLI
keys; literal `true` and `false` become booleans, and other values are strings. Nested settings
may require editing the file directly.

| Key | Values | Default | What it does |
|---|---|---|---|
| `ocDir` | Directory path | OS home directory | Sets the directory opened by bare oc and the initial OC directory used by the picker. |
| `homeDir` | Directory path | OS home directory | Sets the parent directory for relative project names and the folder whose children appear in the project picker. |
| `homeDirSort` | `name` or `modified`; other strings fall back to `name` | `name` | Sorts picker folders alphabetically or by newest modification time. |
| `sessionModel` | `provider/model` string | Unset | Passes the selected model to the launched or attached TUI. |
| `sessionAgent` | Agent name string | Unset | Passes the selected agent to the launched or attached TUI. |
| `executable` | Executable path | Unset | Supplies the executable used by palette setting writes and project bootstrap actions. |
| `server.hostname` | `127.0.0.1`, `localhost`, or `::1` | `127.0.0.1` | Selects the resident server's loopback address. |
| `server.port` | Number | `4096` | Selects the resident server's port. |
| `server.startAtLogin` | Boolean | `false` | Stores the sign-in startup preference (Windows Run entry or macOS LaunchAgent). Use the palette or `oc config set serverStartAtLogin true/false` to register or remove startup, rather than editing this field alone. The old `server.startOnWindowsUserStart` is still read and is replaced on the next save. |
| `revive.launcher` | `oc` or `occ` | `occ` | Reopens Home with `oc` or the most recent session with `occ` after a resident revive. |
| `revive.build` | `false` or `{ "source": "<absolute-folder>" }` | Unset; first `/revive` asks for a source choice | Saves whether revive builds and installs from a source folder or only restarts. |
| `revive.build.source` | Absolute source directory | No default inside the object | Selects the oc checkout whose `src` workspace revive installs dependencies and builds. |
| `intro.background` | `terminal` or `black` | `terminal` | Uses the terminal background or a black background for the startup animation. |
| `claudeFailover` | `auto` or `ask` | `auto` | When a Claude turn hits a usage limit, `auto` continues on the account with the most 5-hour usage left; `ask` lets you choose the account each time. Set by **Claude account failover** in `ctrl+o`. |
| `claudeApiRollover` | `ask`, `always`, or `off` | `ask` | See [API credit rollover](Claude-Code#api-credit-rollover). |
| `claudeAccountNames` | Object mapping `accounts` entries to names | Unset | See [Claude Code](Claude-Code) (**Claude accounts** > **Rename**). |
| `sync.enabled` | Boolean | `false` | [Syncs](#sync-over-tailscale-beta) settings with your other machines on Tailscale. Set by **Sync settings**. |
| `sync.exclude` | Array of tree keys | `[]` | Items this machine leaves out of sync: a type or folder prefix (`skill:`, `opencode:mcp.`), one item id, or `tag:windows`, `tag:posix`, `tag:localMcp`. Set by **Sync settings**. |

Sign-in startup opens no TUI. Select on again if
you enabled the old inactive preference. Legacy `initModel`, `initAgent`, `initReasoningEffort`,
`defaultSubagent`, and `defaultSubagentModel` are no longer accepted CLI setting keys. Old saved
fields are preserved; sub-agent controls use native configuration below.

## `opencode.jsonc` oc additions

These settings may be in global or project `opencode.jsonc`.

| Key | Values | Default | What it does |
|---|---|---|---|
| `todos` | Boolean | `false` | Enables todo tools and the todo sidebar when true. |
| `compaction.limit.tokens` | Number | `200000` once a limit is set | Token count that triggers the context-limit action. |
| `compaction.limit.action` | `compact`, `handoff`, or `off` | `compact` once a limit is set | Compacts the session, hands off to a new session, or does nothing at the limit. |
| `compaction.limit.providers.<id>` | `{ "tokens": number, "action": ... }` | Unset | Overrides the limit for one provider. All Claude accounts share `claude-code`. |
| `attachment.image.save_dir` | Directory path | `%LOCALAPPDATA%\oc\images` on Windows; `~/.local/share/opencode/images` on macOS | Folder where pasted images are saved. |
| `command_palette.order` | Object mapping command names to finite numbers | `{}` | Moves numbered commands before unlisted commands within each category, with lower numbers first. Unlisted commands are sorted A-Z, and categories always appear in a fixed order. |
| `instructionsByModel` | Map of model glob patterns to path/URL arrays or `{ "base": string }` | `{}` | Adds matching model instructions and can replace the built-in model prompt with a matching base file. |
| `default_subagent` | Existing agent name | Unset | Chooses the child agent when a task does not specify `subagent_type`. |
| `subagent_depth` | Non-negative integer | `1` | How deep sub-agents may nest. `1` stops sub-agents from starting their own sub-agents. |
| `websearch.provider` | `exa`, `parallel`, `firecrawl`, `tavily`, or `random` | `random` | Web search backend for every session. `random` keeps one of Exa or Parallel per session. Setting a provider also turns the `websearch` tool on for every model. `OPENCODE_WEBSEARCH_PROVIDER` overrides it. |
| `websearch.apiKey` | String (`{env:NAME}` works) | Unset | Key for the configured provider. Otherwise oc reads `EXA_API_KEY`, `PARALLEL_API_KEY`, `FIRECRAWL_API_KEY`, or `TAVILY_API_KEY`. Firecrawl and Tavily also work without a key. |
| `websearch` | `false` | Unset | Hides the `websearch` tool. |
| `time.clock` | `24h` or `12h` | `24h` | Clock format for every time oc shows. Set it from **Time** in the oc palette. |
| `time.timezone` | `auto` or an IANA zone such as `America/Chicago` | `auto` | Time zone for displayed times, the agent `time` tool, the date in the system prompt, and warm-up schedules. `auto` uses the system zone. Read from global `opencode.jsonc` only. |
| `command.<name>.permission` | Permission action or tool rules using `allow`, `ask`, and `deny` | Unset | Applies permissions to this command's turn, and to plain messages while it is the active command, rather than changing the session permanently. |
| `command.<name>.whenBlank` | `ask` or `send` | `ask` | When this command runs as a later step of a multi-command message with no text: ask for a prompt, or send it blank. See [Agents and Skills](Agents-and-Skills). |
| `command.<name>.suggest` | Boolean | `false` | Lets the model propose switching to this command with `mode_switch` (you still approve). See [Agents and Skills](Agents-and-Skills). |
| `command.<name>.pushSession` | Boolean | `false` | Marks a commit-and-push command: as a session's first message it names the session after the command and the pushed commit and allows auto-delete. See [Sessions](Sessions#names). |
| `command.<name>.toolHost` | Map of tool names (or `*`) to `auto`, `oc`, or `harness` | `auto` for every tool | On Claude Code, chooses between Claude Code's own tool and oc's tool for this command's turn. See [Agents and Skills](Agents-and-Skills). |
| `agent.<name>.tab_order` | Finite number | Unset; alphabetical after numbered agents | Sets an agent's position in agent cycling (`shift+tab` in the oc layout, `tab` in opencode). The default agent stays first. |
| `agent.<name>.display_name` | String | Title-cased agent name | Sets the readable agent label shown in the TUI. |
| `agent.<name>.forceModel` or `agent.<name>.options.forceModel` | Claude model name | Unset | Overrides the Claude model for this agent unless it pins a full provider/model identifier. |
| `agent.<name>.reasoningEffort` or `agent.<name>.options.reasoningEffort` | `minimal`, `low`, `medium`, `high`, `xhigh`, `max` | Inherited effort | Gives a Claude agent its own reasoning effort instead of the caller's effort. |
| `permission.session_complete` | `allow`, `ask`, or `deny` | `deny` before user/agent overrides | Controls whether the session-complete tool may mark the current session complete. |
| `permission.session_failed` | `allow`, `ask`, or `deny` | `deny` before user/agent overrides | Controls whether the session-failed tool may mark the current session failed. |
| `permission.run_after_turn` | `allow`, `ask`, `deny`, or executable-path pattern rules | General wildcard `allow` before overrides | Controls permission to queue an executable or script after the agent finishes its turn. One command per turn; a second call in the same turn is refused. |

Claude Code provider options are on the [Claude Code](Claude-Code#claude-provider-options) page.

## Model output and compatibility

oc asks for as much output as the model's `limit.output` allows, up to 256,000 tokens, but never
more than what still fits in the context window after the prompt. Models with no output limit get
32,000. When a reply stops because it hit the output limit, oc asks the model to continue, up to
twice in a row. Claude Code and Cursor chats handle this themselves.

OpenAI-compatible models (`npm: "@ai-sdk/openai-compatible"`) that differ from the usual Chat
Completions shape can set `compatibility` on the model in `provider.<id>.models.<id>`:

| Key | Values | Default | What it does |
|---|---|---|---|
| `compatibility.reasoningField` | Field name, such as `reasoning_content` or `reasoning_text` | Unset | Reads streamed reasoning from this assistant-message field and sends it back in the same field. Same as `interleaved: { "field": ... }`, and wins over it. |
| `compatibility.maxTokensField` | `max_tokens` or `max_completion_tokens` | `max_tokens` | Request field that carries the output token limit. |
| `compatibility.requireFinishReason` | Boolean | `false` | Treats a reply that ends without a `finish_reason` as a dropped stream and retries it, instead of accepting it as finished. |

```jsonc
{
  "provider": {
    "local": {
      "npm": "@ai-sdk/openai-compatible",
      "options": { "baseURL": "http://localhost:8080/v1" },
      "models": {
        "reasoner": {
          "compatibility": { "reasoningField": "reasoning_text", "maxTokensField": "max_completion_tokens" }
        }
      }
    }
  }
}
```

## `tui.json` or `tui.jsonc`

| Key | Values | Default | What it does |
|---|---|---|---|
| `openEditedWith` | Editor command or extension-to-command object with optional `default` | `VISUAL`, then `EDITOR`, then Notepad on Windows or `open -t` (the default text editor) on macOS | Selects the editor for file-path clicks, optionally by lowercase extension such as `.md`. Put a path with spaces in double quotes: `"\"C:\\Program Files\\Notepad++\\notepad++.exe\" -multiInst"`. A batch-script editor such as VS Code's `code` cannot open a path containing `%`; point it at the editor's `.exe` instead. |
| `sidebar_button_style` | `minimal` or `outlined` | `minimal` | Shows sidebar buttons as compact text or outlined buttons. |
| `sidebar_buttons` | Array of palette command names | Switch Session, Command Palette, oc Palette, Subagents | Sidebar buttons in display order, set with `alt+p` in the command list. Remove the key to restore the defaults. |
| `keybind_preset` | `oc` or `opencode` | `oc` | Chooses oc shortcuts or stock OpenCode shortcuts plus oc-only commands. |
| `theme` | Theme name | Unset; `oc` uses `drac`, `opencode` uses `opencode` | Forces one theme in both `oc` and `opencode`, overriding the palette picks. See [Launching](Launching#opencode-no-background-server). |
| `subagent_tabs.click` | `inline` or `tab` | `inline` | Opens a clicked sub-agent in this view or in a new terminal tab. |
| `subagent_tabs.auto_open` | Boolean | `false` | Opens each new sub-agent in its own terminal tab. |
| `subagent_tabs.return_to_parent` | Boolean | `true` | Returns to the parent session when a sub-agent you are viewing finishes. |
| `prompt.max_width` | Positive integer or `auto` | `75` | Maximum width of the Home prompt. `auto` uses 70% of the terminal width, at least 75. |
| `smooth_streaming` **(beta)** | Boolean | `false` | Reveals streamed replies and reasoning at a steady pace instead of in bursts, about 130 ms behind arrival. A finished part shows its full text at once. Toggle it with **Smooth streaming** in `ctrl+o`. |
| `daily_theme` **(beta)** | Boolean | `false` | Uses a different built-in theme each day, changing at local midnight. Every oc user on the same version gets the same theme on the same date. While on, it overrides `theme` and your saved pick, which comes back when you turn it off. Picking a theme in **Themes** turns it off. Toggle it with **Daily theme** in `ctrl+o`. |
| `auto_confirm_updates` | Boolean | `false` | Third party updates install without the confirm prompt, so updating can close Claude Desktop, Cursor, and ChatGPT without asking. PowerShell and WezTerm still show their Windows admin prompt, and PowerShell the macOS password prompt for Microsoft's installer. Toggle it with **Auto confirm updates** in `ctrl+o`. |
| `palette_keys` | Object mapping command names to key chords | `{}` | Hotkeys for palette commands, set with **Set hotkey** (`ctrl+k`) in the command list. |
| `keybinds.<name>` | Binding | Depends on `keybind_preset` | Rebinds one command. Names and defaults for both layouts are in [docs/keybinds.md](https://github.com/fosterbarnes/oc/blob/main/docs/keybinds.md). |

A binding may be a shortcut string, keystroke object, binding object, or array of these. Use `false`
or `none` to disable it. User overrides take precedence over the selected preset. Some oc commands
have no default key (for example `selection_copy_mode`, `session_shell_output`, `transcript_view`,
`model_default`); bind them here. Key behavior that differs from OpenCode is on
[Keybinds](Keybinds).

## Moving settings between machines

oc treats these as items you can export, import, and sync:

- Files in `~/.config/opencode` (and `~/.opencode`): skills, `commands`, `agents`, `themes`,
  `prompts`, top-level `.md` instructions, and code in `tool`, `plugins`, and `scripts`.
- Settings, one key at a time: each `opencode.jsonc` key (each agent, command, MCP server, and
  provider separately), `tui.json` keys (including favorite and hidden models), and `oc.json`
  preferences. Comments in your files are kept.
- Paths under one machine's home folder become the other machine's (`C:\Users\you\...` becomes
  `/Users/you/...`).

Never included: sign-ins (`auth.json`), sessions, machine settings in `oc.json` (`homeDir`,
`ocDir`, `server`, `revive`, `executable`, `sync`, `allowImport`, `mirror`,
`claudeAccountNames`), recently used models (`model.json`), `.env`,
`.pem`, and `.key` files, and API keys or tokens in settings (inline or top-level; they are
redacted). Files are copied as they are, so keep secrets out of them. Each machine keeps its own
value for a hidden key. `{env:...}` and
`{file:...}` references are copied as written. Backup copies are skipped: files ending in `.bak`,
`.bak-<anything>`, `.orig`, or `~`.

The `local` folder (`~/.config/opencode/local`) belongs to one machine: it is never exported or
synced, and nothing imported or synced can write into it. Put per-machine files there, such as a
machine rules file that a shared `AGENTS.md` imports with a line like `@~/.config/opencode/local/machine.md`.

Pickers show items as a tree: type, then folder (or settings key), then item. `enter` toggles a
row and everything under it (`[x]` all, `[-]` some, `[ ]` none). **Tag** rows at the bottom group
items across types: **Windows-only** (`.ps1`, `.psm1`, `.bat`, `.cmd`, `.exe`, Windows paths),
**Mac/Linux-only** (`.sh`, `.bash`, `.zsh`), and **Local MCP servers**. Tags come from file
extensions and paths, so a script that only runs on one OS without such a sign is not tagged.

### Export and import (beta)

1. Palette (`ctrl+o`) **Export oc settings** (`/exportSettings`): everything starts selected;
   `enter` toggles, `ctrl+a` all, `ctrl+u` none, `ctrl+s` asks where to save. The default is
   `~/Downloads/oc-<machine>-<date>.ocpack`.
2. Move the file to the other machine.
3. There, palette **Import oc settings** (`/import`) asks for the file (the newest `.ocpack` in
   Downloads is filled in; a pasted or dragged path works). Items that differ from yours are
   listed, marked `new` or `changed`; nothing starts selected. `ctrl+s` imports.

An `.ocpack` is a gzip tar: `manifest.json` plus the files, readable with any archive tool. Import
never deletes anything. Every file it changes is backed up first: the toast's **Undo** or palette
**Undo last import** restores the newest import. Open projects reload after an import.

> [!WARNING]
> Rows marked `runs code` (tools, plugins, scripts, local MCP servers, skills with scripts) run on
> this machine once imported.

### Sync over Tailscale (beta)

Keeps every item the same on all your machines that run oc, over
[Tailscale](https://tailscale.com). All machines must be signed in to the same Tailscale account.

1. On each machine: palette **Sync settings** (`/sync`) > **Sync with my other machines: on**
   (`oc.json` `sync.enabled`).
2. Everything syncs, code included. To keep something to **this machine**, toggle its row (or a
   whole type, folder, or Tag row) to `[ ]` in the same dialog. An excluded item is neither
   taken from your other machines nor sent to them, even when you edit it here. Excluding a
   folder also excludes items added to it later. Each machine has its own exclusions.

How it works: every 20 seconds the oc server asks each of your other machines for its item list
and copies the items that changed there more recently. Both directions use port `4097` on the
Tailscale address only, and only answer your own Tailscale account. A change reaches the other
machines within about 20 seconds. Deleting an item deletes it on the other machines too, and
oc remembers the delete, so a machine that was offline for a long time cannot bring the item back
(recreating it here does). Open projects reload once no session is busy.

When two machines changed the same item, the later change wins. The overwritten version is
backed up and listed in **Sync settings** under **Overwritten local edits**; `enter` restores it
(and the restored version then syncs as a new change). Every file sync changes or deletes is
backed up (newest 200 changes, in `sync/backups` in the oc state folder). A change is applied
whole or not at all: if a file cannot be written (for example Windows reports it busy after a
few short retries), the files already changed are put back and that machine is retried 5
minutes later.

If a settings file cannot be read (for example a half-saved `opencode.jsonc`), sync leaves its
items alone instead of treating them as deleted. All machines need the same sync format; the
dialog names a machine that runs an incompatible oc.

> [!WARNING]
> With sync on, code (tools, plugins, scripts, local MCP servers) from your other machines runs
> here too. Exclude the Windows-only or Mac/Linux-only tag on machines that cannot run it.

## Reloading without a restart

`/reload` in the oc palette (`ctrl+o`, next to **Revive**) reloads the project's config, agents,
commands, skills, providers, MCP servers, and server plugins. It does not rebuild oc. It is refused
while a session in that project is working; sessions in other projects do not block it. While the
reload runs (usually about a second), a prompt sent in that project is refused as busy; send it
again. If the config is invalid, oc keeps the old settings and shows the error.

`/reload` does not reload plugin module code, process environment variables, launcher settings in
`oc.json`, or TUI plugins. Use **Revive** for those.

`tui.json` (or `tui.jsonc`) needs no `/reload`: saving it applies the change while oc runs, including
keybinds. `mouse` and the leader key still take effect only after a restart. While the file has a
syntax error, its settings fall back to defaults until the next valid save.

## Managing plugins

`oc plug` (alias of `oc plugin`) manages npm plugins from the command line:

- `oc plug <module>` installs a package and adds it to `opencode.jsonc` and/or `tui.json`
  (`-g` for global config, `-f` to replace a configured version).
- `oc plug list` lists every configured external plugin: spec, server and/or TUI, global or local
  scope, and the installed version.
- `oc plug remove <module>` removes it from every config file that lists it. Plugins loaded from a
  `plugin/` folder are reported; delete their file to remove them.
- `oc plug update [module] --check` reports plugins with a newer version on npm. Without `--check`
  it reinstalls those plugins (all of them when no module is given). Restart oc to load them.

Only plugins configured by name, tag (`pkg@next`), or range (`pkg@^1.2.0`) update. A range stays
inside its range. Exact versions (`pkg@1.2.0`) and path plugins are never updated. The registry
comes from your npm config, including `@scope:registry`.

The `/plugins` dialog runs the same check when it opens and marks External plugins that have a
newer version with "update X.Y.Z". It does not install anything; run `oc plug update`.

## Plugins and permission prompts

A server plugin can watch for permission prompts and answer them:

```ts
export const MyPlugin = async ({ client }) => ({
  event: async ({ event }) => {
    if (event.type !== "permission.asked") return
    const request = event.properties
    if (request.permission !== "bash" || !request.patterns.every((p) => p.startsWith("git status"))) return
    await client.postSessionIdPermissionsPermissionId({
      path: { id: request.sessionID, permissionID: request.id },
      body: { response: "once" },
    })
  },
})
```

- The event fires only when your permission rules would show a prompt. An `allow` or `deny` rule
  in `opencode.jsonc`, or an earlier "Allow always", decides first.
- The prompt is already open when the event arrives. The plugin's answer (`once`, `always`, or
  `reject`) closes it, the same as answering in oc. If you answer in oc first, the plugin's
  later answer gets a "not found" error.
- The plugin SDK's `Event` type does not list `permission.asked`, so cast `event` in TypeScript.
- The `permission.ask` hook is not called (the same as OpenCode 1.x), so a plugin can never hold
  a prompt back.
