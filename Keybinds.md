Keys oc adds or changes, and other behavior that differs from stock OpenCode. `ctrl+x` is the
leader key: press it, then the next key.

## Behavior changes

- **Quitting:** `ctrl+c` clears the prompt and never quits. Quit with `ctrl+x q` or `/exit`.
- **Closing the last window doesn't stop oc:** the background server keeps running, so the next
  launch opens where you left off. Stop it with `oc --kill-server` or from `ctrl+o`
  ([Launching](Launching#background-server)).
- **The session list shows every project,** not just the folder you're in. Picking a session opens
  it in its own folder.
- **oc sessions are named `<folder> - <task>`** after your first prompt, using `/rename`'s model.
- **Sending a prompt marks the session in progress.** Agents can't mark it complete or failed
  unless you allow it ([Sessions](Sessions#session-list-and-marks)).

## Keys

| Key | Where | Action |
|---|---|---|
| `ctrl+return` | Home | Send the prompt to a new session and stay on Home |
| `ctrl+n` | Anywhere | Pick a folder in your home directory and start a session there |
| `ctrl+o` | Anywhere | List oc commands |
| `ctrl+x d` / `v` / `w` | Anywhere | Set the default model / reasoning effort / agent |
| `ctrl+x j` / `k` | Anywhere | Set the default sub-agent / sub-agent model |
| `ctrl+x o` / `i` | Anywhere | Set the home directory / how its folders are sorted in the `ctrl+n` list |
| `ctrl+s`, `ctrl+f`, `ctrl+shift+return` / `backspace` / `i` | Session list | Filter, pin, and mark sessions ([Sessions](Sessions)) |
| `shift+up` / `shift+down` | Model list | Move a favorite model up or down |
| `ctrl+h` | Model list | Hide or show a model |
| `ctrl+shift+up` / `ctrl+shift+down` | Prompt | Move the cursor up or down a line |
| `ctrl+m` / `ctrl+s` / `ctrl+b` | Anywhere | Model list / session list / first child session |
| `ctrl+d` | Prompt | Cycle the model variant |
| `ctrl+shift+h` | Anywhere | Go to Home |

The `ctrl+x` leader works in two steps: press and release `ctrl+x`, then press the next key. In the
oc layout, `ctrl+c` clears the prompt and never quits. Quit with `ctrl+x q` or `/exit`. Switch to
stock OpenCode keys with **Keybind layout** in `ctrl+o`.

For **every key**, including the full oc and stock OpenCode layouts, see
[docs/keybinds.md](https://github.com/fosterbarnes/oc/blob/main/docs/keybinds.md).
