# Configuration

oc reads stock OpenCode settings as usual. These are the verified oc-specific settings. Global
configuration files live in `%USERPROFILE%\.config\opencode\`. Defaults describe behavior when a
key is omitted.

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
| `server.startOnWindowsUserStart` | Boolean | `false` | Stores Windows sign-in startup preference. Use the palette or `oc config set serverStartOnWindowsUserStart true/false` to register or remove startup, rather than editing this field alone. |
| `revive.path` | Executable or `.ps1` path | Unset | Replaces the built-in `/revive-no-install` action with the configured program. |
| `revive.launcher` | `oc` or `occ` | `occ` | Reopens Home with `oc` or the most recent session with `occ` after a resident revive. |
| `revive.build` | `false` or `{ "source": "<folder>", "debug": false }` | Unset; first `/revive` asks for a source choice | Saves whether revive builds and installs from a source folder or only restarts. |
| `revive.build.source` | Absolute source directory | No default inside the object | Selects the oc checkout whose `src` workspace revive installs dependencies and builds. |
| `revive.build.debug` | Boolean | `false` | Also builds and installs the debug executable during a source-build revive. |
| `intro.background` | `terminal` or `black` | `terminal` | Uses the terminal background or a black background for the startup animation. |

Sign-in startup opens no TUI and has separate production/debug entries. Select on again if
you enabled the old inactive preference. Legacy `initModel`, `initAgent`, `initReasoningEffort`,
`defaultSubagent`, and `defaultSubagentModel` are no longer accepted CLI setting keys. Old saved
fields are preserved; sub-agent controls use native configuration below.

## `opencode.jsonc` oc additions

These settings may be in global or project `opencode.jsonc`. `provider.claude-code.options.*`
settings are nested under `provider.claude-code.options`.

| Key | Values | Default | What it does |
|---|---|---|---|
| `todos` | Boolean | `false` | Enables todo tools and the todo sidebar when true. |
| `compaction.limit.tokens` | Number | `200000` once a limit is set | Token count that triggers the context-limit action. |
| `compaction.limit.action` | `compact`, `handoff`, or `off` | `compact` once a limit is set | Compacts the session, hands off to a new session, or does nothing at the limit. |
| `compaction.limit.providers.<id>` | `{ "tokens": number, "action": ... }` | Unset | Overrides the limit for one provider. All Claude accounts share `claude-code`. |
| `attachment.image.save_dir` | Directory path | `%LOCALAPPDATA%\oc\images` | Folder where pasted images are saved. |
| `command_palette.order` | Object mapping command names to finite numbers | `{}` | Moves numbered commands before unlisted commands within each category, with lower numbers first. |
| `instructionsByModel` | Map of model glob patterns to path/URL arrays or `{ "base": string }` | `{}` | Adds matching model instructions and can replace the built-in model prompt with a matching base file. |
| `default_subagent` | Existing agent name | Unset | Chooses the child agent when a task does not specify `subagent_type`. |
| `command.<name>.permission` | Permission action or tool rules using `allow`, `ask`, and `deny` | Unset | Applies permissions to this command's turn rather than changing the session permanently. |
| `agent.<name>.tab_order` | Finite number | Unset; alphabetical after numbered agents | Sets an agent's position in Tab cycling. The default agent stays first. |
| `agent.<name>.display_name` | String | Title-cased agent name | Sets the readable agent label shown in the TUI. |
| `agent.<name>.forceModel` or `agent.<name>.options.forceModel` | Claude model name | Unset | Overrides the Claude model for this agent unless it pins a full provider/model identifier. |
| `agent.<name>.reasoningEffort` or `agent.<name>.options.reasoningEffort` | `minimal`, `low`, `medium`, `high`, `xhigh`, `max` | Inherited effort | Gives a Claude agent its own reasoning effort instead of the caller's effort. |
| `permission.session_complete` | `allow`, `ask`, or `deny` | `deny` before user/agent overrides | Controls whether the session-complete tool may mark the current session complete. |
| `permission.session_failed` | `allow`, `ask`, or `deny` | `deny` before user/agent overrides | Controls whether the session-failed tool may mark the current session failed. |
| `permission.run_after_turn` | `allow`, `ask`, `deny`, or executable-path pattern rules | General wildcard `allow` before overrides | Controls permission to queue an executable or script after the agent finishes its turn. |
| `permission.plan_execute` | `allow`, `ask`, `deny`, or pattern rules | `deny` before overrides | Controls availability of the tool that asks how to execute a completed plan. |
| `permission.plan_next_phase` | `allow`, `ask`, `deny`, or pattern rules | `deny` before overrides | Controls availability of the tool that starts the next plan phase in a new Go session. |
| `permission.plan_closeout` | `allow`, `ask`, `deny`, or pattern rules | `deny` before overrides | Controls availability of the tool that archives a completed plan. |
| `provider.claude-code.options.cliPath` | Executable path or command | `claude` | Selects the Claude Code executable. |
| `provider.claude-code.options.cwd` | Directory path | Session directory, then live process directory, then captured project directory | Overrides the working directory for Claude child processes. |
| `provider.claude-code.options.accounts` | Array of Claude config directories, in order | Unset; the CLI's normal login | Pools several Claude logins as one account. |
| `provider.claude-code.options.defaultSubagentModel` | Model identifier | Unset | Supplies a fallback Claude model for discovered subagents without a full provider/model pin. |
| `provider.claude-code.options.skipPermissions` | Boolean | `true`, unless a permission preset overrides it | Enables Claude CLI permission bypass for ordinary tool-enabled turns. |
| `provider.claude-code.options.permissionMode` | `acceptEdits`, `auto`, `bypassPermissions`, `default`, `dontAsk`, `plan` | Unset | Selects Claude Code's permission mode. |
| `provider.claude-code.options.permissionPreset` | `read-only` | Unset | Applies a read-only bundle that overrides bypass, permission mode, proxy selection, and tool restrictions. |
| `provider.claude-code.options.mcpConfig` | String or array of strings | Unset | Supplies additional MCP configuration to the Claude provider. |
| `provider.claude-code.options.strictMcpConfig` | Boolean | Unset for ordinary turns; forced true for command and text-only turns | Restricts Claude to the supplied MCP configuration. |
| `provider.claude-code.options.proxyTools` | `task`, `task_batch`, `question`, `session_tail`, `run_after_turn`, `time` | `Task`, `run_after_turn`, `time` | Exposes selected oc tools through Claude's proxy. `Task` also adds `task_batch`. |
| `provider.claude-code.options.proxyOpencodeTools` | Array of oc registry tool names, case-insensitive | Empty/unset | Forwards named oc tools through the proxy using the calling agent's permissions. |
| `provider.claude-code.options.stripContextReminders` | Boolean | `false` | Removes DCP reminder blocks when no reachable compress proxy needs them. |
| `provider.claude-code.options.extraDisallowedTools` | Array of Claude built-in tool names | Empty/unset | Disables additional Claude tools by name. |
| `provider.claude-code.options.proxyToolTimeoutMs` | Map of tool names to nonnegative milliseconds; `0` removes deadline; maximum `2147483647` | Task, task_batch, and question have no deadline; other tools: `600000` | Overrides proxy tool deadlines. |
| `provider.claude-code.options.ignoreAnthropicApiKey` | Boolean | `false` | Removes Anthropic API credentials from Claude child environments so stored subscription login can be used. |
| `provider.claude-code.options.idleProcessTimeoutMs` | Milliseconds; omit or use `0` to disable | Disabled | Stops an idle retained Claude worker while keeping its session available for resume. |
| `provider.claude-code.options.turnStats` | Boolean | `false` | Adds cost, duration, and token summary beneath finished Claude replies. |
| `provider.claude-code.options.webSearch` | `claude`, `disabled`, or an oc tool name | `claude` | Uses Claude's own search, disables it, or routes it through the selected oc search tool. |
| `provider.claude-code.options.hotReloadMcp` | Boolean | `true` | Reopens the retained Claude process between turns when oc MCP configuration changes. |
| `provider.claude-code.options.multiStepContinuation` | Boolean | `true` | Adds a prompt hint encouraging Claude to continue multi-step work within one turn. |
| `provider.claude-code.options.autoContinueIncompleteTurns` | Boolean or `smart` | `smart` | Continues incomplete Claude results within the same oc turn when enabled. |
| `provider.claude-code.options.logging.file` | Boolean | `false` | Enables the Claude provider's file log. |
| `provider.claude-code.options.logging.dir` | Directory path | `~/.local/share/opencode-claude-code/` | Sets the provider's file-log directory when file logging is enabled. |
| `provider.claude-code.options.logging.mode` | `silent` or `debug` | `silent` | Chooses whether lower-level provider log messages are echoed to the TUI. |
| `provider.claude-code.options.logging.level` | `debug`, `info`, `notice`, `warn`, `error` | `info` | Sets the minimum provider log level. |

For Claude usage notes, see [Claude Code](Claude-Code).

## `tui.json` or `tui.jsonc`

| Key | Values | Default | What it does |
|---|---|---|---|
| `openEditedWith` | Editor command or extension-to-command object with optional `default` | `VISUAL`, then `EDITOR`; no editor if both are unset | Selects the editor for file-path clicks, optionally by lowercase extension such as `.md`. |
| `sidebar_button_style` | `minimal` or `outlined` | `minimal` | Shows sidebar buttons as compact text or outlined buttons. |
| `keybind_preset` | `oc` or `opencode` | `oc` | Chooses oc shortcuts or stock OpenCode shortcuts plus oc-only commands. |
| `subagent_tabs.click` | `inline` or `tab` | `inline` | Opens a clicked sub-agent in this view or in a new terminal tab. |
| `subagent_tabs.auto_open` | Boolean | `false` | Opens each new sub-agent in its own terminal tab. |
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
| `keybinds.model_favorite_move_up` | Binding | `shift+up` | Moves a favorite model upward. |
| `keybinds.model_favorite_move_down` | Binding | `shift+down` | Moves a favorite model downward. |
| `keybinds.model_hidden_toggle` | Binding | `ctrl+h` | Toggles a model's hidden status. |
| `keybinds.prompt_submit_background` | Binding | `ctrl+return` | Sends a Home prompt to a new session while staying on Home. |
| `keybinds["dialog.session.status.cycle"]` | Binding | `ctrl+s` | Cycles the session picker's status filter. |
| `keybinds["prompt.autocomplete.favorite"]` | Binding | `ctrl+f` | Toggles a slash-menu entry's favorite status. |
| `keybinds.app_exit` | Binding | oc: `<leader>q`; opencode: `ctrl+c`, `ctrl+d`, `<leader>q` | Changes the exit shortcut so Ctrl+C does not quit in the oc layout. |
| `keybinds.model_list` | Binding | oc: `ctrl+m`, `<leader>m`; opencode: `<leader>m` | Opens the model picker. |
| `keybinds.session_list` | Binding | oc: `ctrl+s`, `<leader>l`; opencode: `<leader>l` | Opens the session picker. |
| `keybinds.session_child_first` | Binding | oc: `ctrl+b`, `<leader>down`; opencode: `<leader>down` | Opens the first child session. |
| `keybinds.session_background` | Binding | oc: `ctrl+shift+b`; opencode: `ctrl+b` | Backgrounds a synchronous subagent. |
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
