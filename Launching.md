How to open oc, what keeps running in the background, and how to restart or update oc in place.

## oc and occ

- `oc` opens oc in your OC directory, your home folder by default.
- `oc <folder>` opens a project using an absolute path or a folder name under your home folder. The
  session is ready before the window appears.
- `occ` reopens your most recent session from any project.
- `oc previous --depth <n>` goes further back. `--depth 2` selects the session before the previous
  one, up to 50.

## Background server

The first `oc` starts one background OpenCode server on port 4096. It listens on loopback only and
uses HTTP Basic authentication with username `opencode`. Its secret is stored in
`~/.local/state/opencode/oc-server.secret` (`~` is `%USERPROFILE%` on Windows). Other oc windows connect to this server.
It keeps running after you close the last window.

- `oc --restart-server` restarts it and keeps your windows open.
- `oc --kill-server` stops it and closes this instance's oc windows.
- `oc --shutdown-all` closes this instance's oc windows and terminal panes, then stops the server.
  Other programs and native `opencode` windows are left alone.
- Shut down and restart are also in `ctrl+o`.

Change the port with `server.port` in `~/.config/opencode/oc.json`.

`opencode attach <url>` checks that the server answers before opening the TUI. An unreachable
server, a missing or wrong password, or an error status stops it with that message instead of
reconnecting in a loop.

To start the server when you sign in, turn on **Start server at sign-in** in `ctrl+o`. Windows
registers it as a sign-in Run entry, macOS as a LaunchAgent in `~/Library/LaunchAgents`.

## `opencode` (no background server)

oc also installs `opencode.exe`, which runs a whole session inside one window, like stock OpenCode:
same sessions and every other oc feature, but no background server and no `oc` command. Closing the
window stops its running work. It shows a `⦿` instead of a square in the terminal tab, and server
shut down and restart are hidden. `oc --shutdown-all` leaves `opencode` windows running. (beta)

`oc` and `opencode` keep separate themes: `oc` starts on `drac`, `opencode` on stock `opencode`.
**Switch theme** (the **Themes** dialog) changes the window you are in; in `oc`, **Switch opencode
theme** (the **opencode theme** dialog) sets the one `opencode` uses. A `theme` in `tui.json` overrides both.

A session can only run in one window at a time. Another window gets "Session is running in another
oc process".

## `opencode run`

`opencode run "<message>"` runs one prompt without the TUI. Nobody can answer a permission prompt
there, so it rejects each one and tells the agent why; the agent continues without that action.
`--dangerously-skip-permissions` approves them instead. Agent questions are turned off in these
runs.

## Revive

`/revive` restarts this oc instance and its terminal window, then reopens `occ` (your last session)
or `oc` (set `revive.launcher`). The first time, it asks where oc's source is: an existing folder,
a fresh download of this repo, or no source (restart only). With a source, it runs `bun install` and
builds oc in the background while you keep working; if the source has not changed since the
installed build, it skips the build and only restarts. The window closes only for the swap, which
installs the new files with rollback if anything fails, then restarts. A reply started during the
build finishes first. A failed build shows the last lines of its log in an error notice and leaves
the window open. `/revive-no-install` only restarts. Build output goes to `revive-build.log`, the
restart to `revive.log`.

In a WezTerm window with several tabs, `/revive` moves this instance's oc tabs, in order, to a new
window, each back on its session, then closes only those tabs in the old window. Shells,
native `opencode`, and other oc instances keep running in the old window, which stays open if
anything is left in it.

On macOS in WezTerm, the reopened window comes to the front at the old window's position and size.
By default the size rounds to whole terminal cells, so a window snapped by a tool such as Rectangle
can come back slightly off. Your `wezterm.lua` can restore the exact frame and full screen: oc sets
`OC_REVIVE_WINDOW` to the old frame in pixels (`x,y,width,height`, empty when unknown) and
`OC_REVIVE_FULLSCREEN` to `1` or `0` for the new WezTerm process, so add this to your `gui-startup`
handler:

```lua
wezterm.on('gui-startup', function(cmd)
  local _, _, window = wezterm.mux.spawn_window(cmd or {})
  if os.getenv('OC_REVIVE_FULLSCREEN') == '1' then
    window:gui_window():toggle_fullscreen()
  end
  local x, y, w, h = (os.getenv('OC_REVIVE_WINDOW') or ''):match('^(%-?%d+),(%-?%d+),(%d+),(%d+)$')
  if x then
    window:gui_window():set_position(tonumber(x), tonumber(y))
    window:gui_window():set_inner_size(tonumber(w), tonumber(h))
  end
end)
```

If the new window does not start, oc does not close the old window's other oc tabs, and `revive.log` says
`New WezTerm window did not open`, followed by the command that reopens it by hand.

### Revive between commands

`/revive`, `/revive-no-install`, and `/revive-single` can sit anywhere in a message among other
slash commands, and the message runs in order. In these examples, `/pass` and `/agent-push` stand
for commands you define yourself; the revive commands are the only built-ins:

- `/revive /pass` revives, then sends `/pass` in the reopened oc.
- `/pass /revive /agent-push` runs `/pass`, waits for that reply to finish, revives, then sends
  `/agent-push`. A message can hold more than one revive.

Text belongs to one step. Text before the first command is its own prompt, and text after a
command goes to that command, so `/pass clean up the diff /revive /agent-push` sends "clean up the
diff" with `/pass`. For commands in a row, the first one that is not a revive takes the text after
them. Revives take no text: when no command can take it, it is sent as its own prompt. Each step's agent is told which step
it is and that oc runs the later ones. Without any other slash command, each piece of text between
revives is its own prompt (`say hi /revive say bye`). Pasted text never counts as a command, and
neither does a command inside quotes or a code fence (`'/agent-push'`, `` `/revive` ``), so you can
quote commands while writing about them. Apostrophes (`don't`) are not quotes.

Each step's message shows a line such as `step 1 of 3 . next /revive, /agent-push`, and the revive
divider names what is sent after it (`next /agent-push`).

A revive waits for a running reply to finish. If a step fails or you interrupt it with Esc, the
remaining steps are not sent: they go back into an empty prompt so you can send them again. The
same happens when the revive build fails, or when nobody opens the session within 15 minutes of a
revive. `/revive-no-install` always uses the built-in restart; an old `revive.path` setting is
ignored.

## Updating oc

Temporary until oc ships releases: `/update` updates the oc source folder that `/revive` builds
from (`revive.build.source`, chosen on your first `/revive`) to the latest `main` on
[GitHub](https://github.com/fosterbarnes/oc), then builds, installs, and reopens like `/revive`.

- If that folder has changed tracked files or commits that are not on GitHub `main`, `/update`
  stops and lists them; nothing is changed. Commit and push, or stash, then run it again. Files
  git does not track are never touched.
- If the folder is on another branch, `/update` stops and says so.
- If the folder and the installed oc already match `main`, it says "oc is up to date" and does not
  restart.

`opencode upgrade` (or `opencode update`) only reports whether a release exists. oc never installs
updates on its own, and never installs stock OpenCode.

The first start after an update shows the new release's notes once (the text on its GitHub release
page). A release without notes shows a one-line "Updated to oc vX" notice instead.

## Native test builds (beta)

`/revive-single` opens a new tab in WezTerm or Windows Terminal, or a new console window.
It builds only native `opencode.exe` from your saved `revive.build.source`, installs that file,
then opens the current directory and session. Run `/revive` once to save a source folder first.
Other windows and tabs and the resident server keep running. In WezTerm, the pane you ran it
from closes once the new opencode is up; elsewhere it stays open. Running it from a native
opencode pane while a reply is in progress asks first, because closing that pane stops the reply.
A failed build leaves the installed executable unchanged, keeps the original pane open, and waits
for Enter. Terminal launch failures show an error.

This replaces ocdebug. It shares production sessions and data, including database migrations;
it is not an isolated profile. The old debug scripts have been removed. Old debug data folders and executables are not deleted automatically.
