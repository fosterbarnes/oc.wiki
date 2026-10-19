Find your error message below. If it isn't listed, turn on [debug logging](#logs-and-debug-logging)
and [open an issue](https://github.com/fosterbarnes/oc/issues/new) with the log. Include your
version: **About** in `ctrl+o` (or `/about`) shows it, and `enter` copies it.

Toasts disappear after a few seconds. **Notices** in `ctrl+o` (or `/notices`) lists every toast
since oc started, newest first; `enter` shows one in full with its time.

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

**"Database was migrated by a different OpenCode build"** oc and stock OpenCode share the same
data folder by default, and a newer stock OpenCode changed the database. Restore a backup of
`opencode.db` and give the other build its own folders (see [Install](Install)).

**"Cursor requires Node.js for its HTTP/2 transport"** Install Node.js and make sure `node` is on
PATH. If the Cursor relay is missing, that can fail before the Node.js check.

**"Install es.exe and add it to PATH for file search"** or **"Everything search needs es.exe..."**
Install [Everything](https://www.voidtools.com/) and its command-line tool, keep Everything
running, and put `es.exe` on PATH.

**Claude account "is not logged in"** Run `claude auth login`, then resend your message.

**"Session is running in another oc process"** Another oc process holds this session's lock.
Use its window, or wait for its running work to finish.

**"TUI ledger identity unavailable or changed" during `/revive`** Older builds can mistake a
stale terminal record for a live oc terminal after Windows reuses its process ID. Updated builds
skip records proven stale and still refuse to stop a process whose identity cannot be verified.
If revive is blocked on an older build, use the manual [build and install scripts](Developing).

## Logs and debug logging

Default Windows paths use `%USERPROFILE%\.local\share\opencode` for data,
`%USERPROFILE%\.config\opencode` for config, `%USERPROFILE%\.local\state\opencode` for state, and
`%USERPROFILE%\.cache\opencode` for cache. `XDG_DATA_HOME`, `XDG_CONFIG_HOME`, `XDG_STATE_HOME`,
and `XDG_CACHE_HOME` change those base folders. oc appends `opencode` to each base.

Logs are in `%USERPROFILE%\.local\share\opencode\log` by default:

- `opencode.log`: OpenCode log. It rotates when the file logger is created at 20 MB, keeping the
  previous file as `opencode.log.1`.
- `revive.log`: revive progress log.

Turn on debug logging from `ctrl+o`. It can also be enabled with `OPENCODE_LOG_LEVEL=DEBUG`,
`OPENCODE_LOG_CHANNELS`, or persisted state in `%USERPROFILE%\.local\state\opencode\debug-logging.json`.
`OPENCODE_DEBUG_LOGGING_PATH` overrides that state file. Debug channels use `opencode.log`.

Cursor wire debugging is separate. Set `CURSOR_PROVIDER_DEBUG=1` or `true`; optionally set
`CURSOR_PROVIDER_DEBUG_FILE` to choose its log file. Otherwise it writes to a temp-folder
`cursor-provider-logs-...` path.
