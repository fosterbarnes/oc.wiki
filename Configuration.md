Every setting oc adds on top of [OpenCode's own settings](https://opencode.ai/docs/config/). Most
of these can also be changed from `ctrl+o`; you only need this page to edit files by hand.

Global files live in `%USERPROFILE%\.config\opencode\`. A default is what happens when the key is
left out.

| File | Holds |
|---|---|
| [`oc.json`](#ocjson) | Launcher, background server, revive, startup animation |
| [`opencode.jsonc`](#opencodejsonc-oc-additions) | Todos, context limit, images, agents, permissions, [model compatibility](#model-output-and-compatibility) |
| [`tui.json`](#tuijson-or-tuijsonc) | Editor, sidebar, sub-agent tabs, keys |
| `provider.claude-code.options` | See [Claude Code](Claude-Code#claude-provider-options) |
| `openSidebar\config.json` | See [Sidebar](Sidebar#sidebar-settings) |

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
| `server.port` | Number | `4096` production; `4097` debug | Selects the resident server's port. |
| `server.startAtLogin` | Boolean | `false` | Stores the sign-in startup preference (Windows Run entry or macOS LaunchAgent). Use the palette or `oc config set serverStartAtLogin true/false` to register or remove startup, rather than editing this field alone. The old `server.startOnWindowsUserStart` is still read and is replaced on the next save. |
| `revive.path` | Executable or `.ps1` path | Unset | Replaces the built-in `/revive-no-install` action with the configured program. |
| `revive.launcher` | `oc` or `occ` | `occ` | Reopens Home with `oc` or the most recent session with `occ` after a resident revive. |
| `revive.build` | `false` or `{ "source": "<folder>", "debug": false }` | Unset; first `/revive` asks for a source choice | Saves whether revive builds and installs from a source folder or only restarts. |
| `revive.build.source` | Absolute source directory | No default inside the object | Selects the oc checkout whose `src` workspace revive installs dependencies and builds. |
| `revive.build.debug` | Boolean | `false` | Also builds and installs the debug executable during a source-build revive. |
| `intro.background` | `terminal` or `black` | `terminal` | Uses the terminal background or a black background for the startup animation. |
| `sync.enabled` | Boolean | `false` | [Syncs](#sync-over-tailscale-beta) settings with your other machines on Tailscale. Set by **Sync settings**. |
| `sync.exclude` | Array of tree keys | `[]` | Items this machine leaves out of sync: a type or folder prefix (`skill:`, `opencode:mcp.`), one item id, or `tag:windows`, `tag:posix`, `tag:localMcp`. Set by **Sync settings**. |

Sign-in startup opens no TUI and has separate production/debug entries. Select on again if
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
| `attachment.image.save_dir` | Directory path | `%LOCALAPPDATA%\oc\images` | Folder where pasted images are saved. |
| `command_palette.order` | Object mapping command names to finite numbers | `{}` | Moves numbered commands before unlisted commands within each category, with lower numbers first. Unlisted commands are sorted A-Z, and categories always appear in a fixed order. |
| `instructionsByModel` | Map of model glob patterns to path/URL arrays or `{ "base": string }` | `{}` | Adds matching model instructions and can replace the built-in model prompt with a matching base file. |
| `default_subagent` | Existing agent name | Unset | Chooses the child agent when a task does not specify `subagent_type`. |
| `websearch.provider` | `exa`, `parallel`, `firecrawl`, `tavily`, or `random` | `random` | Web search backend for every session. `random` keeps one of Exa or Parallel per session. Setting a provider also turns the `websearch` tool on for every model. `OPENCODE_WEBSEARCH_PROVIDER` overrides it. |
| `websearch.apiKey` | String (`{env:NAME}` works) | Unset | Key for the configured provider. Otherwise oc reads `EXA_API_KEY`, `PARALLEL_API_KEY`, `FIRECRAWL_API_KEY`, or `TAVILY_API_KEY`. Firecrawl and Tavily also work without a key. |
| `websearch` | `false` | Unset | Hides the `websearch` tool. |
| `time.clock` | `24h` or `12h` | `24h` | Clock format for every time oc shows. Set it from **Time** in the oc palette. |
| `time.timezone` | `auto` or an IANA zone such as `America/Chicago` | `auto` | Time zone for displayed times, the agent `time` tool, the date in the system prompt, and warm-up schedules. `auto` uses the system zone. Read from global `opencode.jsonc` only. |
| `command.<name>.permission` | Permission action or tool rules using `allow`, `ask`, and `deny` | Unset | Applies permissions to this command's turn rather than changing the session permanently. |
| `command.<name>.toolHost` | Map of tool names (or `*`) to `auto`, `oc`, or `harness` | `auto` for every tool | On Claude Code, chooses between Claude Code's own tool and oc's tool for this command's turn. See [Agents and Skills](Agents-and-Skills). |
| `agent.<name>.tab_order` | Finite number | Unset; alphabetical after numbered agents | Sets an agent's position in agent cycling (`shift+tab` in the oc layout, `tab` in opencode). The default agent stays first. |
| `agent.<name>.display_name` | String | Title-cased agent name | Sets the readable agent label shown in the TUI. |
| `agent.<name>.forceModel` or `agent.<name>.options.forceModel` | Claude model name | Unset | Overrides the Claude model for this agent unless it pins a full provider/model identifier. |
| `agent.<name>.reasoningEffort` or `agent.<name>.options.reasoningEffort` | `minimal`, `low`, `medium`, `high`, `xhigh`, `max` | Inherited effort | Gives a Claude agent its own reasoning effort instead of the caller's effort. |
| `permission.session_complete` | `allow`, `ask`, or `deny` | `deny` before user/agent overrides | Controls whether the session-complete tool may mark the current session complete. |
| `permission.session_failed` | `allow`, `ask`, or `deny` | `deny` before user/agent overrides | Controls whether the session-failed tool may mark the current session failed. |
| `permission.run_after_turn` | `allow`, `ask`, `deny`, or executable-path pattern rules | General wildcard `allow` before overrides | Controls permission to queue an executable or script after the agent finishes its turn. |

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
| `openEditedWith` | Editor command or extension-to-command object with optional `default` | `VISUAL`, then `EDITOR`, then Notepad on Windows | Selects the editor for file-path clicks, optionally by lowercase extension such as `.md`. Put a path with spaces in double quotes: `"\"C:\\Program Files\\Notepad++\\notepad++.exe\" -multiInst"`. A batch-script editor such as VS Code's `code` cannot open a path containing `%`; point it at the editor's `.exe` instead. |
| `sidebar_button_style` | `minimal` or `outlined` | `minimal` | Shows sidebar buttons as compact text or outlined buttons. |
| `sidebar_buttons` | Array of palette command names | Switch Session, Command Palette, oc Palette, Subagents | Sidebar buttons in display order, set with `alt+p` in the command list. Remove the key to restore the defaults. |
| `keybind_preset` | `oc` or `opencode` | `oc` | Chooses oc shortcuts or stock OpenCode shortcuts plus oc-only commands. |
| `theme` | Theme name | Unset; `oc` uses `drac`, `opencode` uses `opencode` | Forces one theme in both `oc` and `opencode`, overriding the palette picks. See [Launching](Launching#opencode-no-background-server). |
| `subagent_tabs.click` | `inline` or `tab` | `inline` | Opens a clicked sub-agent in this view or in a new terminal tab. |
| `subagent_tabs.auto_open` | Boolean | `false` | Opens each new sub-agent in its own terminal tab. |
| `smooth_streaming` **(beta)** | Boolean | `false` | Reveals streamed replies and reasoning at a steady pace instead of in bursts, about 130 ms behind arrival. A finished part shows its full text at once. Toggle it with **Smooth streaming** in `ctrl+o`. |
| `daily_theme` **(beta)** | Boolean | `false` | Uses a different built-in theme each day, changing at local midnight. Every oc user on the same version gets the same theme on the same date. While on, it overrides `theme` and your saved pick, which comes back when you turn it off. Picking a theme in **Themes** turns it off. Toggle it with **Daily theme** in `ctrl+o`. |
| `auto_confirm_updates` | Boolean | `false` | Third party updates install without the confirm prompt, so updating can close Claude Desktop, Cursor, and ChatGPT without asking. PowerShell and WezTerm still show their Windows admin prompt, and PowerShell the macOS password prompt for Microsoft's installer. Toggle it with **Auto confirm updates** in `ctrl+o`. |
| `palette_keys` | Object mapping command names to key chords | `{}` | Hotkeys for palette commands, set with **Set hotkey** (`ctrl+k`) in the command list. |
| `keybinds.selection_copy_mode` | Binding | `none` | Binds the toggle between mouse-release copying and Ctrl+C copying. |
| `keybinds.oc_settings_palette` | Binding | `ctrl+o` | Opens the oc command palette. |
| `keybinds.debug_logging` | Binding | `none` | Toggles persistent debug logging. |
| `keybinds.session_new` | Binding | `ctrl+shift+h` | Goes to Home instead of using the upstream new-session shortcut. |
| `keybinds.oc_new_session` | Binding | `ctrl+n` | Starts the oc project-session picker. |
| `keybinds.model_default` | Binding | `<leader>d` | Opens the default-model setting. |
| `keybinds.oc_reasoning_effort` | Binding | `<leader>v` | Opens the stored default-reasoning preference. |
| `keybinds.agent_session` | Binding | `<leader>w` | Opens the default-agent setting. |
| `keybinds.agent_default_subagent` | Binding | `<leader>j` | Opens the default-child-agent setting. |
| `keybinds.agent_default_subagent_model` | Binding | `<leader>k` | Opens the default-child-model setting. |
| `keybinds.oc_home_dir` | Binding | `<leader>o` | Opens the home-directory setting. |
| `keybinds.oc_home_dir_sort` | Binding | `<leader>i` | Opens the picker sort-order setting. |
| `keybinds.session_complete_toggle` | Binding | `ctrl+shift+return` | Toggles the session's complete mark. |
| `keybinds.session_failed_toggle` | Binding | `ctrl+shift+backspace` | Toggles the session's failed mark. |
| `keybinds.session_in_progress_toggle` | Binding | `ctrl+shift+i` | Toggles the session's in-progress mark. |
| `keybinds.model_favorite_category` | Binding | `ctrl+g` | Opens the selected favorite's [category picker](Keybinds#favorite-model-categories). |
| `keybinds.model_favorite_move_up` | Binding | `shift+up` | Moves a favorite model upward; at the top of its category it joins the category above. |
| `keybinds.model_favorite_move_down` | Binding | `shift+down` | Moves a favorite model downward; at the bottom of its category it joins the category below. |
| `keybinds.model_hidden_toggle` | Binding | `ctrl+h` | Toggles a model's hidden status. |
| `keybinds.prompt_submit_background` | Binding | `ctrl+return,alt+q` | Sends a Home prompt to a new session while staying on Home. |
| `keybinds.prompt_queue` | Binding | `alt+q,alt+return` | Queues the prompt while the session is busy. |
| `keybinds["dialog.session.status.cycle"]` | Binding | `ctrl+s` | Cycles the session picker's status filter. |
| `keybinds["dialog.session_rename.copy"]` | Binding | `ctrl+c` | Copies the session's current name from the rename dialog. |
| `keybinds["dialog.close"]` | Binding | oc: none; opencode: `ctrl+c` | Closes the open dialog. Set to `ctrl+c` to restore stock behavior in the oc layout. `esc` always closes. |
| `keybinds["prompt.autocomplete.favorite"]` | Binding | `ctrl+f` | Toggles a slash-menu entry's favorite status. |
| `keybinds.app_exit` | Binding | oc: `<leader>q`; opencode: `ctrl+c`, `ctrl+d`, `<leader>q` | Changes the exit shortcut so Ctrl+C does not quit in the oc layout. |
| `keybinds.model_list` | Binding | oc: `ctrl+m`, `<leader>m`; opencode: `<leader>m` | Opens the model picker. |
| `keybinds.session_list` | Binding | oc: `ctrl+s`, `<leader>l`; opencode: `<leader>l` | Opens the session picker. |
| `keybinds.session_child_first` | Binding | oc: `ctrl+b`, `<leader>down`; opencode: `<leader>down` | Opens the first child session. |
| `keybinds.session_background` | Binding | oc: `ctrl+shift+b`; opencode: `ctrl+b` | Moves running subagents and `bash` commands to the background. |
| `keybinds.session_shell_output` | Binding | `none` | Opens the output dialog for the newest running shell command. |
| `keybinds.transcript_view` | Binding | `none` | Cycles the transcript view: full, grouped, summary. |
| `keybinds.variant_cycle` | Binding | oc: `ctrl+d`, `ctrl+t`; opencode: `ctrl+t` | Cycles the model's reasoning variant. |
| `keybinds.stash_delete` | Binding | oc: `none`; opencode: `ctrl+d` | Binds deletion of a stashed prompt. |
| `keybinds.input_delete` | Binding | oc: `delete`, `shift+delete`; opencode adds `ctrl+d` | Deletes the next input character. |
| `keybinds.input_line_home` | Binding | oc: `none`; opencode: `ctrl+a` | Binds movement to the start of the input line. |
| `keybinds.input_select_all` | Binding | oc: `ctrl+a`, `super+a`; opencode: `super+a` | Selects all prompt text. |
| `keybinds.input_move_left` | Binding | oc: `left`; opencode: `left`, `ctrl+b` | Moves the input cursor left. |
| `keybinds.input_move_up` | Binding | oc: `up`, `ctrl+shift+up`; opencode: `up` | Moves the input cursor up. |
| `keybinds.input_move_down` | Binding | oc: `down`, `ctrl+shift+down`; opencode: `down` | Moves the input cursor down. |

A binding may be a shortcut string, keystroke object, binding object, or array of these. Use `false`
or `none` to disable it. User overrides take precedence over the selected preset. For the full key
list, see [Keybinds](Keybinds).

## Moving settings between machines

oc treats these as items you can export, import, and sync:

- Files in `~/.config/opencode` (and `~/.opencode`): skills, `commands`, `agents`, `themes`,
  `prompts`, top-level `.md` instructions, and code in `tool`, `plugins`, and `scripts`.
- Settings, one key at a time: each `opencode.jsonc` key (each agent, command, MCP server, and
  provider separately), `tui.json` keys, and `oc.json` preferences. Comments in your files are kept.
- Paths under one machine's home folder become the other machine's (`C:\Users\you\...` becomes
  `/Users/you/...`).

Never included: sign-ins (`auth.json`), sessions, machine settings in `oc.json` (`homeDir`,
`ocDir`, `server`, `revive`, `executable`, `sync`), `.env`, `.pem`, and `.key` files, and inline
API keys or tokens in settings. Each machine keeps its own value for a hidden key. `{env:...}` and
`{file:...}` references are copied as written. Backup copies are skipped: files ending in `.bak`,
`.bak-<anything>`, `.orig`, or `~`.

Pickers show items as a tree: type, then folder (or settings key), then item. `enter` toggles a
row and everything under it (`[x]` all, `[-]` some, `[ ]` none). **Tag** rows at the bottom group
items across types: **Windows-only** (`.ps1`, `.bat`, `.cmd`, `.exe`, Windows paths),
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

## Plugin permission hook

A server plugin can decide permission prompts with the `permission.ask` hook:

```ts
export const MyPlugin = async () => ({
  "permission.ask": async (input, output) => {
    if (input.type === "bash" && [input.pattern ?? []].flat().every((p) => p.startsWith("git status")))
      output.status = "allow"
  },
})
```

- It runs only when your permission rules would show a prompt. An `allow` or `deny` rule in
  `opencode.jsonc`, or an earlier "Allow always", decides first, and the hook is not called.
- `output.status = "allow"` approves that one request with no prompt. `"deny"` refuses it like a
  deny rule: the agent sees the error and continues. Leaving `"ask"` shows the prompt as usual.
- `input.type` is the permission name (for example `bash` or `edit`), `input.pattern` the patterns
  being asked about, and `input.title`, `input.sessionID`, `input.callID`, and `input.metadata`
  describe the request.
- If the hook throws, that tool call fails.
