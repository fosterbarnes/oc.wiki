What oc needs, how to install it, and how to remove it.

## Requirements

| Feature | Needs |
|---|---|
| oc | Windows 10 or 11, x64; PowerShell 7 (`pwsh`) on PATH. macOS (Apple Silicon) is newer and less tested, with no installer yet: see [macOS](#macos). Linux is not supported yet. Full Windows, macOS, and Linux support ships on or before 0.3.0. |
| Claude Code models | Claude Code CLI (`claude`), installed and signed in |
| Cursor models | Node.js on PATH and a Cursor account |
| Sidebar file search | [Everything](https://www.voidtools.com/) running, with `es.exe` on PATH |
| Scripts or sub-agents opening in a new tab | WezTerm or Windows Terminal |
| Pasting images with `ctrl+v` | WezTerm |
| Changing the terminal font (`/font`) | WezTerm with the `oc_font` handler from [docs/wezterm.md](https://github.com/fosterbarnes/oc/blob/main/docs/wezterm.md) |
| `/revive` rebuilding oc | Bun (not 1.4.0) and a copy of oc's source |

## Install

> [!WARNING]
> No release has been published yet, so neither the setup exe nor the zip is on Releases. The
> zip will include `oc.exe` but not `occ.exe`. These steps describe the intended flow. <!-- TODO(release): update when the first setup exe is published. -->

### Setup exe

1. Download `oc_v<version>_windows-x64-setup.exe` from [Releases](https://github.com/fosterbarnes/oc/releases).
   It needs nothing preinstalled.
2. Run it. oc installs for your user only into `%LOCALAPPDATA%\Programs\oc` and adds that folder
   to your PATH. Upgrading over a running oc closes its windows first.
3. Leave **Set up dependencies** checked on the last page. The **oc Dependency Installer** window lists
   what oc can use, shows what is already installed, and installs the checked items. PowerShell 7
   is required (filled purple dot); Git, Node.js, Everything + `es.exe`, WezTerm, and the Claude
   Code and Codex CLIs start checked (purple ring, **Default**); the Cursor CLI and the desktop apps
   are optional. Hover a header icon or dot for its meaning. Once WezTerm is installed, the oc
   shortcuts open oc inside it. Machine-wide installers (PowerShell, Git, Node.js, Everything,
   WezTerm) and the Claude and Codex desktop apps each ask for admin approval. The second checkbox column (monitor
   icon) adds a desktop shortcut for any installed or ticked item (none by default); CLI shortcuts
   open the CLI in a terminal, and an existing icon with the same name is left alone.
   The list has three sections, each with its own **Select all** box: **oc Runtime
   Dependencies** (the items above), **oc Dev. Work Dependencies** (Bun, .NET 10 SDK, .NET 8 and
   10 Desktop Runtimes, Inno Setup 6, GitHub CLI: what building oc needs) and **Basic Coding Tools** (Notepad++, GitHub
   Desktop, VS Code). Nothing in the last two is checked by default; click a section name to
   collapse or expand it.
4. Open a new terminal so the PATH changes apply, then run `oc`.

Reopen **oc Dependency Installer** from the Start menu any time to check or add dependencies.

### Zip

1. Download `opencode-v<version>-<tag>-windows-x64.zip` from [Releases](https://github.com/fosterbarnes/oc/releases).
   (The `-native-windows-x64` zip holds stock `opencode.exe` only.)
2. Extract it to a folder you keep, for example `%LOCALAPPDATA%\oc`.
3. Add that folder to your PATH.
4. Open a new PowerShell 7 window and run `oc`.

The first launch starts the background server. Later launches connect to it, so they open faster.

To use Claude Code models, install and sign in to the Claude Code CLI first. To use Cursor models,
pick a Cursor model in `/models` and sign in through your browser.

### macOS

macOS (Apple Silicon) has no installer or dependency window yet. Build and install from a clone of
the source with Bun (not 1.4.0), git, and PowerShell 7 (`brew install powershell`):

```sh
pwsh -NoProfile -File ./.scripts/build.ps1
pwsh -NoProfile -File ./.scripts/install.ps1 -NoBuild
```

`oc` and `occ` install to `~/.local/bin`; keep that folder on PATH. See
[docs/dev/macos.md](https://github.com/fosterbarnes/oc/blob/main/docs/dev/macos.md).

**One-time signing setup (macOS only, once per Mac):** without it, each new build asks for your
Keychain password again (for example for the Claude API credit key), even after **Always
Allow**. Create a code signing certificate named `oc local signing` and trust it; builds then sign
with it and keep that permission. Windows needs nothing. Steps:
[docs/dev/macos.md, Stable signing](https://github.com/fosterbarnes/oc/blob/main/docs/dev/macos.md).

## Windows integration

- **Terminal tab:** the title starts with `■` (`⦿` in native `opencode`) in the active agent's color, and busy, idle, and
  error states show as tab progress where the terminal supports it. WezTerm colors the square
  through the tab-title snippet in
  [docs/wezterm.md](https://github.com/fosterbarnes/oc/blob/main/docs/wezterm.md).
- **WezTerm and Windows Terminal:** scripts and sub-agents can open in a new tab, window, or split.
- **WezTerm font:** palette **Font** (`/font`) sets a monospace family, weight, and size for the
  whole WezTerm window. oc restores it on start; **Reset to terminal default** returns to your
  WezTerm config. Once a size is saved, **Size +0.5** and **Size -0.5** step it within 4 to 48 pt.
  **Size** opens with the saved size ready to edit. Type a number (decimals are
  accepted), or use Up/Down to add/subtract 1, within 4 to 48 pt. An arrow from a blank or invalid
  value starts at 4. The footer shows **↑ +1** and **↓ -1** beside Enter. Enter applies the size;
  Esc cancels without applying it.
- **File search:** the sidebar uses [Everything](https://www.voidtools.com/) through `es.exe`.
- **No flashing consoles:** the background server and its child processes run hidden.
- **PowerShell 7:** the launcher uses `pwsh` to start the server.

## Running next to stock OpenCode

oc and stock OpenCode use the same data and config folders by default: `%USERPROFILE%\.local\share\opencode`
and `%USERPROFILE%\.config\opencode`. Logins and config are shared, so a provider you sign in to in
one works in the other. Sessions are not: oc keeps them in `oc.db` and stock OpenCode in
`opencode.db`, both in the data folder, so neither can change the other's database. Leave
`OPENCODE_DB` unset; it overrides the file name for both. `oc debug paths db` prints the file oc
uses. If both resident servers run at the same time, use different server ports.

## Dev and stable on one PC

For oc development you can keep a dev install (built from source with `install.ps1` or `/revive`)
next to the setup exe's stable install in `%LOCALAPPDATA%\Programs\oc`.

- On a first install the setup exe picks the folder of the first `occ.exe` on PATH. If that is
  your dev folder, change the folder to `%LOCALAPPDATA%\Programs\oc` on the wizard's folder page.
  Setup adds its folder to the end of PATH, so `oc` in a terminal still runs the dev install.
- `/revive` rebuilds into the install it runs from. `/update` does the same after resetting the
  saved source folder to GitHub `main`, so do not point a stable install at your dev folder.
- Both share sessions (`oc.db`) and `oc.json`. If a dev build adds a database change, stable
  refuses to open the database until you update it.
- Only one install's background server runs at a time. Starting the other one stops with
  "The background server is running from another oc install" and the command that closes it.
  Run that command, then start oc again.

## Uninstall

Setup exe installs: uninstall **oc** from Windows **Apps & features**. It closes oc, removes the
install folder and its PATH entry, and leaves the dependencies installed. Zip installs: delete the
install folder and remove it from PATH. To also remove oc's stored data, config, and state,
optionally delete:

- `%USERPROFILE%\.local\share\opencode`
- `%USERPROFILE%\.config\opencode`
- `%USERPROFILE%\.local\state\opencode`

> [!CAUTION]
> These folders are shared with stock OpenCode by default. Deleting them also removes stock
> OpenCode data and settings stored there.
