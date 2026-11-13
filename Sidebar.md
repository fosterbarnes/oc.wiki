The panel next to the chat: usage, plugins, sub-agents, scripts, files, and changes.

## Sections

**Sidebar position** in `ctrl+o` puts the sidebar on the left, right, top, or bottom. Top and
bottom size to their content, up to half the terminal height.

**Sidebar visibility** in `ctrl+o` (`/sidebarVisibility`): `auto` docks the sidebar only on
terminals wider than 120 columns and otherwise opens it as an overlay; `always` keeps it docked at
any width.

**Sidebar width** in `ctrl+o` (`/sidebarWidth`) opens a `- 42 +` control. Arrow to `-` or `+` and
press `enter` to shrink or grow the sidebar by one column (hold to repeat), or arrow to the number,
type a width, and press `enter`. The range is 30 to 80 columns; on narrow terminals it shrinks so
the chat keeps at least 60 columns. Width does not apply at the top or bottom position.

Top to bottom:

- **Buttons:** Switch Session, Command Palette, oc Palette, and Subagents by default. In either palette (`ctrl+p` or `ctrl+o`), highlight any entry and press `alt+p` to add it as a button or remove it; pinned entries show `◆`. Right-click a button to remove it. **Reset sidebar buttons** in `ctrl+o` (`/sidebarReset`) brings back the defaults. New buttons go at the end; to reorder, edit `sidebar_buttons` in [Configuration](Configuration).
- **Model and reasoning:** click to change model or cycle reasoning level. These follow the current session.
- **Usage:** hour and week usage for Codex, Claude, Cursor, Go, and OpenRouter, with one row per Claude account, labeled with the name set under **Claude accounts** in the oc palette (it reads each account's saved login token to fetch the numbers: `.credentials.json` in its Claude config folder, or on macOS the login Keychain entry Claude Code keeps; it never refreshes or stores the token). Until you pick providers, the sidebar shows only the ones you are signed in to. Stale numbers are dimmed; hover for their age. Click **Usage** (or **Show usage** in `ctrl+o`) for used and remaining percent and full reset dates. Pick providers with `Configure usage providers`; picking any saves your own list, and **Show connected providers** there goes back to the automatic list. Codex, each Claude account, and Cursor also get a plan line (see [Plan renewal lines](#plan-renewal-lines)). See [Usage calendar](#usage-calendar).
- **Context, MCP, and LSP** (from stock OpenCode). An MCP server shows **Connecting** while it
  connects or reconnects after startup, then its result.
- **Plugins:** every configured server and TUI plugin with its version and any load error. Opens by itself when a plugin failed. A failed plugin or MCP server also shows an error toast; see [Troubleshooting](Troubleshooting). (beta)
- **Sub-agents:** the session's running and recently finished sub-agents. Click `[all]` beside the heading to show only running or only idle (done or failed) ones. Click one to open it, in this view or in a new WezTerm or Windows Terminal tab (**Subagent tabs** in `ctrl+o`, or `subagent_tabs` in [Configuration](Configuration)).
- **Todos** (from stock OpenCode). Off by default; turn on with **Enable todos** in `ctrl+o`.
- **Scripts:** see [Script runner](#script-runner).
- **Files:** a tree of the project, or any folder you set as the file root. Click a file to put its path in your prompt; right-click to also copy it. Search uses [Everything](https://www.voidtools.com/) (needs `es.exe` on PATH and Everything running).
- **Changed files:** click to open in your editor (`openEditedWith`, set per file extension).
- **Footer:** project path and git branch.

Choices you make in the sidebar are saved for you; see [Sidebar settings](#sidebar-settings) to edit
them by hand.

In a session, open `ctrl+o` and choose **Show usage** under **Claude**
to open the same Usage menu without clicking the sidebar.

## Plan renewal lines

Under its usage rows, Codex, each Claude account, and Cursor show when the plan renews, such as
`Renews ~11/14 (18d)`. Click the line to open that provider's billing page. The line turns
yellow once a plan has ended.

Where the date comes from:

- **Codex:** your ChatGPT login. oc saves the plan dates when you sign in with `/connect` or when the
  login refreshes, so an older login reads `Renewal date unknown` until then.
- **Claude:** the subscription start date in that account's Claude Code profile (`.claude.json`),
  assumed monthly. It is marked `~` because an annual plan or a plan change makes it wrong.
- **Cursor:** the end of the billing cycle Cursor reports.

To fix a wrong or missing date, select the provider's **Plan** row in the Usage menu, then **Set
renewal date**: a day of the month, or an end date as `YYYY-MM-DD` for a cancelled plan. Your date
replaces the automatic one until you choose **Clear renewal date** there.

## Usage calendar

**Usage calendar** in the Usage menu lists upcoming resets
for every shown provider and Claude account, grouped by day, with a count per day for the next week
at the top. Each window shows only its next known reset: a 5-hour window that has not started has
none. Cursor's billing cycle end is listed as its renewal, and Codex and Claude plan renewals are
listed too.

For any other subscription, add it under **Subscription dates**: a name, then either a day of the
month (renews monthly; short months use their last day) or an end date as `YYYY-MM-DD`. An ended
subscription stays listed for a week. Select an entry to remove it.

## Script runner

The sidebar lists two kinds of scripts:

- `package.json` scripts, run with the project's package manager (bun, pnpm, yarn, or npm, from the lock file).
- Files in the project's `.scripts` folder, run by extension: PowerShell, sh, Bash, Zsh, Python, Node, TypeScript, cmd, Ruby, and PHP by default.

Click a script to run it. Right-click to paste it into your prompt and copy it. Pinned scripts (`*`)
sort first.

`Configure project scripts` sets the shell, which languages and extensions count (add your own), and
where scripts open. In WezTerm or Windows Terminal they can open in a new tab, a new window, or a
split; elsewhere they open in their own window. A new WezTerm pane runs WezTerm's default shell; on
macOS and Linux oc waits for its prompt and types the command in that shell's syntax (PowerShell or
zsh/bash), so either default works.

## Sidebar settings

Global settings are in `%USERPROFILE%\.config\openSidebar\config.json`. A project can override
settings in `.config/openSidebar.json`, which oc only reads. Pins, favorites, and file roots are
saved per project in `%USERPROFILE%\.local\state\opencode\sidebar`, never in the project.

| Key | Values | Default | What it does |
|---|---|---|---|
| `projectDirectory` | Existing directory path | Current project/config root | Selects the directory shown in the sidebar. |
| `visibility.showMcp` | Boolean | `true` | Controls MCP visibility. Legacy top-level `showMcp` is also read. |
| `visibility.showLsp` | Boolean | `true` | Controls LSP visibility. Legacy top-level `showLsp` is also read. |
| `usageProviders` | `openai`, `cursor`, `opencode-go`, `openrouter`, `claude-code`; `[]` disables all | Unset: every provider with a login | Selects the provider usage meters shown. |
| `usageSubscriptions` | Array of `{ "label", "renewDay": 1..31 }` or `{ "label", "endsOn": "YYYY-MM-DD" }`, optionally with `"provider"` (`openai`, `claude-code`, `cursor`) and `"account"` (Claude config folder) | `[]` | Subscription dates shown in the usage calendar. With `provider`, the date overrides that plan line. |
| `scripts.shell.executable` | Command or path | `pwsh` | Selects the shell for package scripts. |
| `scripts.shell.args` | Array of strings | `-NoLogo`, `-NoExit`, `-Command` | Sets shell arguments before a package-script command. |
| `scripts.terminal` | `native`, `wezterm-tab`, `wezterm-window`, `wezterm-horizontal`, `wezterm-vertical` | `native` | Chooses where scripts open. |
| `scripts.wezterm.horizontal` | `{ "Percent": 1..99 }` or `{ "Cells": positive integer }` | `{ "Percent": 50 }` | Sets the size of a side-by-side script split. |
| `scripts.wezterm.vertical` | `{ "Percent": 1..99 }` or `{ "Cells": positive integer }` | `{ "Percent": 50 }` | Sets the size of a stacked script split. |
| `scripts.languages[]` | Objects with `id`, `title`, `enabled`, `launcher`, and `extensions` | Built-ins: PowerShell, sh, Bash, Zsh, Python, Node, TypeScript, cmd, Ruby, PHP | Adds or changes runnable script languages, launchers, and extensions. |
| `scripts.languages[].id` | Nonempty string | Built-in language IDs | Identifies a script language to add or override. |
| `scripts.languages[].title` | Nonempty string | Built-in display title | Sets the language name in script settings. |
| `scripts.languages[].enabled` | Boolean | Built-in value; otherwise `true` | Enables discovery of scripts with the language's extensions. |
| `scripts.languages[].launcher.executable` | Nonempty command or path | Existing launcher; new language uses `pwsh` | Selects the executable used for matching script files. |
| `scripts.languages[].launcher.args` | Array of strings | Existing arguments; new language uses `[]` | Sets launcher arguments before the script file. |
| `scripts.languages[].extensions` | Array of extensions | Existing extensions; new language uses `[]` | Selects file extensions recognized as runnable scripts. Extensions are normalized to lowercase with a leading dot. |
| `scriptPins` | Array of strings | `[]` | Stores pinned script identifiers. |
| `favoriteFileRoots` | Array of existing directories | `[]` | Stores favorite file-browser roots. |
| `fileRootPins` | Legacy array of existing directories | Unset | Supplies favorites only when `favoriteFileRoots` is not an array. |
| `recentFileRoots` | Array of existing directories | `[]` | Stores recently used file-browser roots. |
| `fileRoots.<sessionID>.customRoots` | Array of existing directories | `[]` per session | Stores additional file-browser roots for a session. |
| `fileRoots.<sessionID>.activeRoot` | Existing directory path | Unset; project directory is used | Chooses the active file-browser root for a session. |
| `cursorSessionToken` | Nonempty token string; legacy migration input | Unset | Migrates an old Cursor usage token to a separate file and removes this JSON key. |

The project file accepts the same settings over global defaults. Script and usage settings are
normally configured globally through the sidebar.
Valid nested visibility flags take precedence over legacy top-level flags, independently for
MCP and LSP. Saved visibility choices survive reopening the project.

The project file records its owning folder in `configDirectory` automatically so saved paths
follow a copied or moved checkout. You do not need to set it by hand.
