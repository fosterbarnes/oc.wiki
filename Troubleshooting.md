Find your error message below. If it isn't listed, turn on [debug logging](#logs-and-debug-logging)
and [open an issue](https://github.com/fosterbarnes/oc/issues/new) with the log. Include your
version: **About** in `ctrl+o` (or `/about`) shows it, and `enter` copies it.

Toasts disappear after a few seconds; hovering one keeps it open. **Notices** in `ctrl+o` (or
`/notices`) lists every toast since oc started, newest first; `enter` shows one in full with its
time. Some toasts end with an action (for example **› View details (click)**): click the toast to run
it, or press `ctrl+r` on it in Notices.

Toasts show right above the prompt box, with a colored bar on the left (green success, red error,
yellow warning or info); the chat moves up while one shows. Long messages are cut after six lines;
Notices keeps the full text. While a dialog is open, toasts float at the top right instead.
**Notice display** in `ctrl+o` (`/noticeDisplay`) switches between `prompt` (default) and
`floating` (always the floating box).

When a plugin or MCP server fails to load, oc shows an error toast once. Its details view shows the
full error: `c` copies it, and `i` opens Home with a new-session prompt that asks the agent to
investigate the failure. The sidebar **Plugins** section and `/mcps` still show the live state.

## Error messages

**"Question waiting"** A question in the named session has gone unanswered for 5 minutes. It
shows once per question, for every model, and only when you are viewing a different session.
With `attention.enabled` in `tui.json`, a desktop notification and sound also fire when the
terminal is not focused.

**"Agent model not found"** or **"Agent effort not valid"** (Claude Code) An agent file names a
model or reasoning effort Claude Code does not have. The message says what is used instead; fix
the agent file.

**"Config entry ignored"** (Claude Code) `proxyTools` or `proxyOpencodeTools` in your Claude Code
provider options lists a name that does not exist. The message names it.

**"Image not sent"** or **"Attachment not sent"** (Claude Code) Claude Code takes only attached
JPEG, PNG, GIF, and WebP images, not image links or other file types.

Other Claude Code warnings no longer toast. They are written to `opencode.log` with
`channel=claude-code`.

**"Resident port 127.0.0.1:4096 is occupied..."** Another program, or an oc server this launcher
does not own, is using the port. Close it, or set a different `server.port` in `oc.json`.

**"The background server is running from another oc install (...)"** A second oc install on
this PC (for example a dev build next to the setup exe's install) owns the running background
server. Run the `--shutdown-all` command the message prints, then start oc again (see
[Install](Install#dev-and-stable-on-one-pc)).

**"This database was changed by a newer or different OpenCode build (...)"** A newer oc build
changed `oc.db`, or `OPENCODE_DB` points oc at a file another build uses. Update oc, or run the
build that changed it. The ids in the message are the database changes this build does not know.

**"... is sending some oc keys as other keys"** or keys do the wrong thing (`ctrl+m` sends the
prompt, `ctrl+shift+h` deletes a character) The terminal does not send full key combos. See
[Keybinds](Keybinds#terminals-that-send-the-wrong-key) for the fix per terminal. The notice shows
once per terminal type.

**"... is a batch script, which cannot open a path containing %"** Your editor (`openEditedWith`,
`VISUAL`, or `EDITOR`) is a `.cmd` or `.bat` file, such as VS Code's `code`. Set `openEditedWith`
to the editor's `.exe` ([Configuration](Configuration#tuijson-or-tuijsonc)).

**"Cursor requires Node.js for its HTTP/2 transport"** Install Node.js and make sure `node` is on
PATH. If the Cursor relay is missing, that can fail before the Node.js check.

**"Install es.exe and add it to PATH for file search"** or **"Everything search needs es.exe..."**
Install [Everything](https://www.voidtools.com/) and its command-line tool, keep Everything
running, and put `es.exe` on PATH.

**Claude account "is not logged in"** Run `claude auth login`, then resend your message.

**Claude account "cannot use Claude Mythos 5.1 (access is invite-only)"** or **"There's an issue
with the selected model"** (Claude Code) The account the chat runs on has no access to that
model. Mythos is listed for every Claude account but only works on accounts Anthropic invited.
Pick Claude Fable 5.1 (the same model with Anthropic's standard safety checks), then resend your
message.

**"Session is running in another oc process"** Another oc process holds this session's lock.
Use its window, or wait for its running work to finish.

**"TUI ledger identity unavailable or changed" during `/revive`** Older builds can mistake a
stale terminal record for a live oc terminal after Windows reuses its process ID. Updated builds
skip records proven stale and still refuse to stop a process whose identity cannot be verified.
If revive is blocked on an older build, use the manual [build and install scripts](Developing).

## High memory or leftover processes

**Log AI process report** in `ctrl+o` (or `/procReport`) writes a report without stopping
anything: memory in use (on Windows split into programs, Windows kernel, and the rest; on macOS
total and free memory), uptime, the 15
processes using the most memory and the 10 using the most CPU, every oc, opencode, Claude,
ChatGPT, Codex, and Cursor process with everything it started, which oc owns each `claude.exe`,
and flagged problems such as processes left behind by an oc that exited. Run it when memory is
high, before anything is closed.

**Kill all AI processes** (or `/killall`) writes the same report, asks to confirm, then stops all
of those processes, this oc and its terminal windows included. Unsaved work in Cursor or the
Claude, ChatGPT, and Codex apps is lost. Its window lists anything that failed to stop or started
again.

Both write `killall-<time>.log` and a `.json` copy to `%LOCALAPPDATA%\oc\killall` (macOS:
`~/.local/share/opencode/killall`). When oc is frozen, run the same thing from a terminal:
`oc oc killall` (add `--report` to only log, or `--dry-run` to list what it would stop). Services
such as the Codex sandbox service on Windows need an elevated terminal to stop.

Each Claude chat keeps its own `claude.exe` (about 500 MB) running after its turn ends, up to 16
per oc server. To close idle ones, set `idleProcessTimeoutMs` in the Claude Code provider options.

## Logs and debug logging

Default Windows paths use `%USERPROFILE%\.local\share\opencode` for data,
`%USERPROFILE%\.config\opencode` for config, `%USERPROFILE%\.local\state\opencode` for state, and
`%USERPROFILE%\.cache\opencode` for cache. `XDG_DATA_HOME`, `XDG_CONFIG_HOME`, `XDG_STATE_HOME`,
and `XDG_CACHE_HOME` change those base folders. oc appends `opencode` to each base. macOS uses the
same folders under `~` (for example `~/.local/share/opencode/log`).

Logs are in `%USERPROFILE%\.local\share\opencode\log` by default:

- `opencode.log`: OpenCode log. It rotates when the file logger is created at 20 MB, keeping the
  previous file as `opencode.log.1`.
- `revive.log`: revive progress log.

Turn on debug logging from `ctrl+o`. It can also be enabled with `OPENCODE_LOG_LEVEL=DEBUG`,
`OPENCODE_LOG_CHANNELS`, or persisted state in `%USERPROFILE%\.local\state\opencode\debug-logging.json`.
`OPENCODE_DEBUG_LOGGING_PATH` overrides that state file. Debug channels use `opencode.log`.

`opencode debug paths` prints every folder plus the database path. `opencode debug paths <name>`
prints only one (for example `log` or `db`), which suits scripts; an unknown name lists the valid
ones.

### CPU profile or heap snapshot of a running oc

`opencode debug profile <pid>` asks a running oc or opencode process for a 10-second CPU profile
(`--seconds` changes the length). `--heap` asks for a heap snapshot instead. Find the process id
in Task Manager or with `Get-Process oc, opencode`. The file lands in the log folder as
`cpu-<pid>-<time>.cpuprofile` or `heap-<pid>-<time>.heapsnapshot`; open it in Chrome DevTools. If
the capture fails, an `.error.txt` with the same name is written instead. The command fails when
the process does not pick the request up within 5 seconds: it is not oc, it runs an older build,
or a capture of that kind is still running. `OPENCODE_AUTO_HEAP_SNAPSHOT=1` still writes a heap
snapshot on its own when memory passes 2 GB.

Cursor wire debugging is separate. Set `CURSOR_PROVIDER_DEBUG=1` or `true`; optionally set
`CURSOR_PROVIDER_DEBUG_FILE` to choose its log file. Otherwise it writes to a temp-folder
`cursor-provider-logs-...` path.
