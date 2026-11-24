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

Every key in the oc and stock OpenCode layouts, with its `keybinds` name, is in
[docs/keybinds.md](https://github.com/fosterbarnes/oc/blob/main/docs/keybinds.md) (generated from
source). Notes on the oc-only ones:

- **Send and stay:** on Home, `ctrl+return` or `alt+q` sends the prompt to a new session and stays
  on Home.
- **Queue:** in a busy session, `alt+q` or `alt+return` queues the prompt
  ([Sessions](Sessions#queued-prompts)). Windows terminals use `alt+return` for fullscreen, so use
  `alt+q` there. `alt+s` schedules it ([Sessions](Sessions#scheduled-prompts)).
- **New session:** `ctrl+n` picks a folder in your home directory and starts a session there; from
  a session, the list starts on that session's folder.
- **Defaults:** **Model**, **Agent**, **Subagent agent**, **Subagent model**, **Home folder**, and
  **Home sort order** in `ctrl+o` set the defaults. They have no key unless you bind one.
- **Tab:** types a tab, or switches agent, reasoning effort, or favorite model: pick with **Tab
  key** in `ctrl+o` (`/tabKey`). It completes the highlighted item while the `@` or `/` list is
  open. `shift+tab` switches agent.
- **Message jumps:** `alt+up` / `alt+down` jump to the previous / next message (some terminals use
  these keys first).
- **MCP servers dialog:** `ctrl+r` reconnects the highlighted server; `space` still toggles it.
- **Back:** `esc` in a menu opened from another menu goes back to the previous menu, on the item
  and search you left; menus without a back step close.

The `ctrl+x` leader works in two steps: press and release `ctrl+x`, then press the next key. In the
oc layout, `ctrl+c` clears the prompt and never quits. Quit with `ctrl+x q` or `/exit`. Switch to
stock OpenCode keys with **Keybind layout** in `ctrl+o`.

## macOS

On a Mac the oc layout uses `cmd` instead of `ctrl` for its shortcuts: `cmd+o` oc commands,
`cmd+p` all commands, `cmd+m` models, `cmd+s` sessions, `cmd+n` new session, `cmd+d` variant, and
the list and dialog keys on this page (`cmd+f` pin, `cmd+r` rename, `cmd+g`, `cmd+h`, and so on).
Terminal and typing keys stay on `ctrl`: the `ctrl+x` leader, `ctrl+c`, `ctrl+z`, prompt editing
(`ctrl+e`, `ctrl+k`, `ctrl+w`), `ctrl+a` select-all (`cmd+a` too), `ctrl+p` / `ctrl+n` in lists, and message scrolling. Key
hints in oc show `cmd`. `cmd+q` quits the terminal, so queueing (and send-and-stay on Home) uses
`cmd+alt+q` (Cmd+Option+Q, left Option); `alt+q` still works. Every macOS key is in the "oc (macOS)"
column of [docs/keybinds.md](https://github.com/fosterbarnes/oc/blob/main/docs/keybinds.md). Your
own `keybinds` entries still win ([Configuration](Configuration)).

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

Names, category order, colors, assignments, favorite order, and hidden models are saved in `tui.json`
(keys `model_favorites`, `model_favorite_categories`, `model_favorite_category_colors`, `model_hidden`),
so they export and sync with your other settings ([Configuration](Configuration#moving-settings-between-machines)).
Recently used models and reasoning levels stay per machine in the TUI state's `model.json`.
Favorites you had in `model.json` move to `tui.json` the first time oc starts. Existing favorites start without a category. Removing or hiding a favorite clears its category
assignment. Favorite cycling keeps following the saved favorite list; categories group the menu
without changing the current model or selecting one.
