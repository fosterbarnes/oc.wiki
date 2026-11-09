Keys oc adds or changes, and other behavior that differs from stock OpenCode. `ctrl+x` is the
leader key: press it, then the next key.

## Behavior changes

- **Quitting:** `ctrl+c` clears the prompt and never quits. Quit with `ctrl+x q` or `/exit`.
- **Dialogs:** `ctrl+c` does not close menus and dialogs; `esc` does. To restore stock behavior,
  set `"dialog.close": "ctrl+c"` under `keybinds` ([Configuration](Configuration)).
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
| `ctrl+return` or `alt+q` | Home | Send the prompt to a new session and stay on Home |
| `alt+q` or `alt+return` | Session prompt | Queue the prompt while the session is busy ([Sessions](Sessions#queued-prompts)). Windows terminals use `alt+return` for fullscreen, so use `alt+q` there |
| `alt+s` | Session prompt | Schedule the prompt for later ([Sessions](Sessions#scheduled-prompts)) |
| `ctrl+d` | Queue manager | Cancel the selected queued prompt |
| `ctrl+n` | Anywhere | Pick a folder in your home directory and start a session there; from a session, the list starts on that session's folder |
| `ctrl+o` | Anywhere | List oc commands |
| `ctrl+x d` / `v` / `w` | Anywhere | Set the default model / reasoning effort / agent |
| `ctrl+x j` / `k` | Anywhere | Set the default sub-agent / sub-agent model |
| `ctrl+x o` / `i` | Anywhere | Set the home directory / how its folders are sorted in the `ctrl+n` list |
| `ctrl+s`, `ctrl+f`, `ctrl+shift+return` / `backspace` / `i` | Session list | Filter, pin, and mark sessions ([Sessions](Sessions)) |
| `shift+up` / `shift+down` | Model list | Move a favorite model up or down; past the edge of its category it joins the next one |
| `ctrl+g` | Model list | Choose a category for the highlighted favorite |
| `ctrl+h` | Model list | Hide or show a model |
| `ctrl+shift+up` / `ctrl+shift+down` | Prompt | Move the cursor up or down a line |
| `ctrl+m` / `ctrl+s` / `ctrl+b` | Anywhere | Model list / session list / first child session |
| `ctrl+d` | Prompt | Cycle the model variant |
| `tab` | Prompt | Type a tab, or switch agent, reasoning effort, or favorite model: pick with **Tab key** in `ctrl+o` (`/tabKey`). Completes the highlighted item while the `@` or `/` list is open |
| `shift+tab` | Anywhere | Next agent |
| `alt+up` / `alt+down` | Session | Jump to the previous / next message (some terminals use these keys first) |
| `ctrl+shift+h` | Anywhere | Go to Home |
| `ctrl+c` | Rename session | Copy the session's current name |
| `ctrl+r` | MCP servers dialog | Reconnect the highlighted server (`dialog.mcp.reconnect`); `space` still toggles it |
| `ctrl+r` | Notices | Run the highlighted notice's action (`dialog.notices.action`) |
| `i` / `c` | Error details | Investigate the error in a new session / copy the details |
| `esc` | Menu opened from another menu | Go back to the previous menu, on the item and search you left; menus without a back step close |

The `ctrl+x` leader works in two steps: press and release `ctrl+x`, then press the next key. In the
oc layout, `ctrl+c` clears the prompt and never quits. Quit with `ctrl+x q` or `/exit`. Switch to
stock OpenCode keys with **Keybind layout** in `ctrl+o`.

## macOS

On a Mac the oc layout uses `cmd` instead of `ctrl` for its shortcuts: `cmd+o` oc commands,
`cmd+p` all commands, `cmd+m` models, `cmd+s` sessions, `cmd+n` new session, `cmd+d` variant, and
the list and dialog keys on this page (`cmd+f` pin, `cmd+r` rename, `cmd+g`, `cmd+h`, and so on).
Terminal and typing keys stay on `ctrl`: the `ctrl+x` leader, `ctrl+c`, `ctrl+z`, prompt editing
(`ctrl+a`, `ctrl+e`, `ctrl+k`, `ctrl+w`), `ctrl+p` / `ctrl+n` in lists, and message scrolling. Key
hints in oc show `cmd`. `cmd+q` quits the terminal, so queueing (and send-and-stay on Home) uses
`cmd+alt+q` (Cmd+Option+Q, left Option); `alt+q` still works. Your own `keybinds` entries still win ([Configuration](Configuration)).

The terminal has to pass `cmd` keys to oc. In WezTerm, turn on the kitty keyboard protocol (below)
and send WezTerm's own `cmd` keys (`cmd+m`, `cmd+n`, `cmd+t`, `cmd+r`, `cmd+h`, `cmd+k`, `cmd+f`)
to oc panes
([docs/wezterm.md](https://github.com/fosterbarnes/oc/blob/main/docs/wezterm.md#macos-cmd-keys)).
Terminal.app cannot send them.

## Terminals that send the wrong key

Some combos need the terminal's kitty keyboard protocol. Without it, `ctrl+m` arrives as `return`
(sends the prompt), `ctrl+shift+h` as `backspace`, `ctrl+shift+b` as `ctrl+b`, and `shift+return`
as `return`. oc shows a one-time **Keyboard** notice when this happens.

- **WezTerm:** add `config.enable_kitty_keyboard = true` to `wezterm.lua` and restart WezTerm
  ([docs/wezterm.md](https://github.com/fosterbarnes/oc/blob/main/docs/wezterm.md)).
- **Windows Terminal:** update to 1.25 or newer.
- **Classic console (conhost):** not supported; use `ctrl+x m` for models and `ctrl+j` for a
  newline.

For **every key**, including the full oc and stock OpenCode layouts, see
[docs/keybinds.md](https://github.com/fosterbarnes/oc/blob/main/docs/keybinds.md).

## Favorite model categories

In `/models`, highlight a model and use **Favorite** to add or remove it. Categories are
optional: Favorites works with no categories, one category, or several. Uncategorized favorites
appear first. Named category headings follow inside **Favorites**, flush with it, before Recent
and providers. The **Favorites** heading itself shows only while at least one favorite has no
category. Typing a search lists matching favorites first.

Highlight a favorite and press `ctrl+g` (**Category…** in the footer). The picker is titled
**Category for** the model and lists **None** and every category with its model count and heading
color. Press **Enter** on a row to assign the favorite and return to the model list. To create a
category, type its name in the search box and press **Enter** on **Create "name"**. A model
belongs to at most one category. Moving it to another category keeps it favorited.

The picker's footer keys act on the highlighted category without leaving the picker:

| Key | Action |
|---|---|
| `ctrl+r` | Rename |
| `ctrl+l` | Heading color: theme colors (Primary, Secondary, Accent, Success, Warning, Error, Info), **Custom hex…** (`#rrggbb` or `#rgb`), or **Default** (the accent color) |
| `shift+up` / `shift+down` | Reorder categories |
| `ctrl+d` | Delete; the row turns red, press `ctrl+d` again to confirm |

Deleting a category leaves its models in Favorites without a category. Empty categories remain
in the picker but have no heading in the model list. In the model list, `shift+up` / `shift+down`
reorder favorites inside their category; at the top or bottom edge the favorite moves into the
neighboring category (or out to uncategorized), so you can also fill a category without the
picker. **Esc** returns to the previous menu.

Names, category order, colors, assignments, and favorite order are saved in the TUI state's `model.json`.
Existing favorites start without a category. Removing or hiding a favorite clears its category
assignment. Favorite cycling keeps following the saved favorite list; categories group the menu
without changing the current model or selecting one.
