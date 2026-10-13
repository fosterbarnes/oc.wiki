How oc extends OpenCode's slash commands, skills, agents, and agent tools.

## Commands and skills

- **Hot reload:** edit a command or skill file and the next `/` menu has the change. If a file
  breaks, oc keeps the last version that worked and shows a toast.
- **Labels:** the `/` menu marks where each entry comes from: `:(oc)`, `:(command)`, `:(mcp)`,
  `:(skill)`. A command wins over a skill with the same name.
- **Favorites:** `ctrl+f` in the `/` menu pins an entry to the top of the empty search.
- **Combining:** type several, like `/spit /think`, and they are sent as one turn with labeled
  instructions. The first command decides the agent and model.
- **Per-command permissions:** a `permission:` block in a command file's frontmatter (`allow` or
  `deny` per tool) applies only to that command's turn. For example, a planning command can allow
  writing plan files and nothing else, or a command can allow `session_complete`.

## Tools

- **Time:** the `time` tool gives agents the local date, time, and time zone in a few tokens.
- **Images:** in WezTerm, `ctrl+v` attaches a copied image file or image data. The image is saved
  to `%LOCALAPPDATA%\oc\images` and the agent gets its path. **Clear saved images** in `ctrl+o`
  empties that folder.
- **bgRun:** with the bgShell plugin installed, **bgRun** in `ctrl+o` shows or hides its
  background-job tools from agents.

## Agent settings

Set these in `opencode.jsonc`:

| Key | Values | Default | What it does |
|---|---|---|---|
| `agent.<name>.tab_order` | Finite number | Unset; alphabetical after numbered agents | Sets an agent's position in Tab cycling. The default agent stays first. |
| `agent.<name>.display_name` | String | Title-cased agent name | Sets the readable agent label shown in the TUI. |
| `default_subagent` | Existing agent name | Unset | Chooses the child agent when a task does not specify `subagent_type`. |
| `instructionsByModel` | Map of `provider/model` glob patterns to arrays of paths/URLs or `{ "base": "..." }` | `{}` | Adds matching model instructions and can replace the built-in model prompt with a matching base file. |
| `agent.<name>.forceModel` or `agent.<name>.options.forceModel` | Claude model name | Unset | Overrides the Claude model for this agent unless it pins a full provider/model identifier. |
| `agent.<name>.reasoningEffort` or `agent.<name>.options.reasoningEffort` | `minimal`, `low`, `medium`, `high`, `xhigh`, `max` | Inherited effort | Gives a Claude agent its own reasoning effort instead of the caller's effort. |

See [Configuration](Configuration) for the complete settings reference.
