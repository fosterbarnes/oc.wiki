# Claude Code

oc runs the Claude Code CLI installed on your machine, signed in with your own account. Claude
Code keeps its own system prompt, built-in tools, transcript, and `/compact`. oc streams the
replies into the session, and the context % updates while a turn is still running.

- **Skills:** oc's skills load as native Claude Code skills.
- **oc tools:** oc offers some of its own tools to Claude through the `proxyTools` setting. The
  default is subagents (`Task`), `run_after_turn`, and `time`; add `Question` for oc's question
  prompts. Subagents started this way show up in oc's sidebar.
- **Todos:** with todos on, Claude's task list fills oc's todo list at the end of each turn.
- **Start fresh:** a new Claude conversation in an existing chat gets your last exchange, so it
  isn't starting blind.
- **Update:** `ctrl+o` has an **Update Claude Code** entry under **Third party harness
  management**. Running chats keep the old CLI until their process restarts.

If Claude says your account isn't logged in, run `claude auth login` and resend your message.

## Several Claude accounts

List Claude config folders in `accounts` and oc treats them as one account:

```jsonc
"provider": { "claude-code": { "options": { "accounts": ["~/.claude", "~/.claudeSecond"] } } }
```

A chat stays on one login until Claude rejects a request for usage, then continues the same turn on
the next login. Logins already at 100% are skipped. **Switch Claude account** in `ctrl+o` picks one
by hand, and the sidebar shows a usage row per account with `«` on the active one. Sign each folder
in once with `$env:CLAUDE_CONFIG_DIR = '<folder>'; claude auth login`.

## When usage runs out

- **Auto-resume:** when every account hits its limit, oc can continue the session by itself after
  the reset. Turn it on with **Enable auto-resume after usage reset** in `ctrl+o`. It stops after 5
  automatic resumes in a row, or when you send a message yourself. Off by default.
- **Context limit:** see [Sessions](Sessions#context-limit).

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
| `proxyTools` | Case-insensitive names: `task`, `task_batch`, `question`, `session_tail`, `run_after_turn`, `time` | `Task`, `run_after_turn`, `time` | Exposes selected oc tools through Claude's proxy. `Task` also adds `task_batch`. |
| `proxyOpencodeTools` | Array of oc registry tool names, matched case-insensitively | Empty/unset | Forwards additional named oc tools through the proxy using the calling agent's permissions. |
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
