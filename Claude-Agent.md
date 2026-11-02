Claude Agent runs Claude models from your own Claude Code login as an ordinary oc model. It is OpenCode's
official Claude Agent provider, ported to oc. It sits next to oc's [Claude Code](Claude-Code) provider; you can use
either or both.

## Claude Agent or Claude Code

| | Claude Agent (`claude-agent`) | [Claude Code](Claude-Code) (`claude-code`) |
|---|---|---|
| Tools | oc's tools only, with oc's permission prompts | Claude Code's own tools, plus oc tools through `proxyTools` |
| Prompt and settings | Claude Code's prompt plus your oc agent, AGENTS.md and skills. Your `~/.claude` settings, CLAUDE.md, hooks, MCP servers, memory and Claude skills are not used | Claude Code's prompt, settings, skills and CLAUDE.md |
| Compaction | oc's | Claude's `/compact` |
| Switching models mid-chat | Works: Claude gets what the other model said as a recap | See [Claude Code](Claude-Code) |
| Several accounts, usage meters, auto-resume, warm-up | No | Yes |

## Connect

1. Install [Claude Code](https://code.claude.com/docs/en/setup) and run `claude auth login` in a terminal.
2. In oc, run `/connect` and pick **Claude Agent**. oc waits until Claude Code reports a signed-in account, then
   saves its model list (no prompt is sent).
3. Pick a Claude Agent model with `/models`. Effort levels show as variants.

Any login Claude Code accepts works: a subscription, an API key, or a cloud account. oc never reads the login
itself. To use a different `claude` than the one on `PATH`, set `OPENCODE_CLAUDE_PATH`.

> [!NOTE]
> Requires Claude Code 2.1.248 or later. Run `claude update` if a chat says your version is too old.

## How chats work

- Each chat keeps one `claude` process. It stops after 5 minutes idle; the next message picks the conversation up
  again.
- oc's history is the record. After you switch away from Claude and back, Claude gets what it missed. After an
  edit, undo or fork, Claude continues from a copy of its conversation up to the last point both agree on.
- Claude Code retries failed requests itself, so oc does not retry them. A plan limit shows once.
- Cost shows $0 on a subscription or a custom base URL. API keys and cloud accounts show that provider's prices.
- Temperature and similar sampling settings do not apply.

## Settings

Set these under `provider.claude-agent.options` (or per model) in `opencode.jsonc`:

| oc setting | Claude Code gets |
|---|---|
| `baseURL` | `ANTHROPIC_BASE_URL` |
| `apiKey` | `ANTHROPIC_API_KEY` |
| `authToken` | `ANTHROPIC_AUTH_TOKEN` |
| `headerTimeout` | `API_TIMEOUT_MS` |
| `chunkTimeout` | `CLAUDE_STREAM_IDLE_TIMEOUT_MS` |
| `headers` | `ANTHROPIC_CUSTOM_HEADERS` |
| `body` | `CLAUDE_CODE_EXTRA_BODY` |

A model's `limit.output` sets Claude's output limit; without it Claude picks its own. Changing any of these
restarts the chat's `claude` process.

## Not supported

Claude plan usage and limit options, Claude cloud features, agent teams, `/loop`, auto mode, Claude's memory and
away summaries, computer use, sandboxed Bash, notebook editing, and Claude Code's bundled skills. A model list that
changes after you connect (a new Claude Code version) shows after oc restarts.
