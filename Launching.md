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
`%USERPROFILE%\.local\state\opencode\oc-server.secret`. Other oc windows connect to this server.
It keeps running after you close the last window.

- `oc --restart-server` restarts it and keeps your windows open.
- `oc --kill-server` stops it and closes this instance's oc windows.
- `oc --shutdown-all` closes this instance's oc windows and terminal panes, then stops the server.
  Other programs and the debug instance are left alone.
- Shut down and restart are also in `ctrl+o`.

Change the port with `server.port` in `%USERPROFILE%\.config\opencode\oc.json`.

To start the server when you sign in to Windows, turn on **Start at Windows sign-in** in `ctrl+o`.

## `opencode` (no background server)

oc also installs `opencode.exe`, which runs a whole session inside one window, like stock OpenCode:
same sessions and every other oc feature, but no background server and no `oc` command. Closing the
window stops its running work. It shows a `⦿` instead of a square in the terminal tab, and server
shut down and restart are hidden. `oc --shutdown-all` leaves `opencode` windows running. (beta)

A session can only run in one window at a time. Another window gets "Session is running in another
oc process".

## Revive

`/revive` restarts this oc instance and its terminal window, then reopens `occ` (your last session)
or `oc` (set `revive.launcher`). The first time, it asks where oc's source is: an existing folder,
a fresh download of this repo, or no source (restart only). With a source, it runs `bun install` and
builds oc, swaps in the new files with rollback if anything fails, then restarts. A failed build
waits for a key and reopens the old oc. `/revive-no-install` only restarts. Progress goes to
`revive.log`.

In a WezTerm window with several tabs, `/revive` reopens every tab in order: oc tabs return to
their session, and shell tabs return as shells in the same folder.

## ocdebug

ocdebug runs as a separate debug instance on port 4097. It uses its own `opencode-debug` data,
config, state, and cache folders. On first run, missing debug config, assets, and `auth.json` are
seeded from production without overwriting existing files.
