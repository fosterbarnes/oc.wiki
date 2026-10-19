What oc needs, how to install it, and how to remove it.

## Requirements

| Feature | Needs |
|---|---|
| oc | Windows 10 or 11, x64; PowerShell 7 (`pwsh`) on PATH |
| Claude Code models | Claude Code CLI (`claude`), installed and signed in |
| Cursor models | Node.js on PATH and a Cursor account |
| Sidebar file search | [Everything](https://www.voidtools.com/) running, with `es.exe` on PATH |
| Scripts or sub-agents opening in a new tab | WezTerm or Windows Terminal |
| Pasting images with `ctrl+v` | WezTerm |
| Changing the terminal font (`/font`) | WezTerm with the `oc_font` handler from [docs/wezterm.md](https://github.com/fosterbarnes/oc/blob/main/docs/wezterm.md) |
| `/revive` rebuilding oc | Bun (not 1.4.0) and a copy of oc's source |

## Install

> [!WARNING]
> There is no public installer yet. The release zip does not include `oc.exe` or `occ.exe`, so
> these steps describe the intended flow. <!-- TODO(release): update when installers are portable. -->

1. Download the latest `windows-x64` zip from [Releases](https://github.com/fosterbarnes/oc/releases).
2. Extract it to a folder you keep, for example `%LOCALAPPDATA%\oc`.
3. Add that folder to your PATH.
4. Open a new PowerShell 7 window and run `oc`.

The first launch starts the background server. Later launches connect to it, so they open faster.

To use Claude Code models, install and sign in to the Claude Code CLI first. To use Cursor models,
pick a Cursor model in `/models` and sign in through your browser.

## Windows integration

- **Terminal tab:** the title starts with `■` in the active agent's color, and busy, idle, and
  error states show as tab progress where the terminal supports it. WezTerm colors the square
  through the tab-title snippet in
  [docs/wezterm.md](https://github.com/fosterbarnes/oc/blob/main/docs/wezterm.md).
- **WezTerm and Windows Terminal:** scripts and sub-agents can open in a new tab, window, or split.
- **WezTerm font:** palette **Font** (`/font`) sets a monospace family, weight, and size for the
  whole WezTerm window. oc restores it on start; **Reset to terminal default** returns to your
  WezTerm config. **Size** opens with the saved size ready to edit. Type a number (decimals are
  accepted), or use Up/Down to add/subtract 1, within 4 to 48 pt. An arrow from a blank or invalid
  value starts at 4. The footer shows **↑ +1** and **↓ -1** beside Enter. Enter applies the size;
  Esc cancels without applying it.
- **File search:** the sidebar uses [Everything](https://www.voidtools.com/) through `es.exe`.
- **No flashing consoles:** the background server and its child processes run hidden.
- **PowerShell 7:** the launcher uses `pwsh` to start the server.

## Running next to stock OpenCode

oc and stock OpenCode use the same data and config folders by default: `%USERPROFILE%\.local\share\opencode`
and `%USERPROFILE%\.config\opencode`. To keep them apart, start one with different
`XDG_DATA_HOME`, `XDG_CONFIG_HOME`, and `XDG_STATE_HOME` values, and make sure `OPENCODE_DB` is not
set to a shared path. If both resident servers run at the same time, use different server ports.

## Uninstall

Delete the install folder and remove it from PATH. To also remove oc's stored data, config, and
state, optionally delete:

- `%USERPROFILE%\.local\share\opencode`
- `%USERPROFILE%\.config\opencode`
- `%USERPROFILE%\.local\state\opencode`

> [!CAUTION]
> These folders are shared with stock OpenCode by default. Deleting them also removes stock
> OpenCode data and settings stored there.
