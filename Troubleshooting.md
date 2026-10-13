Find your error message below. If it isn't listed, turn on [debug logging](#logs-and-debug-logging)
and [open an issue](https://github.com/fosterbarnes/oc/issues/new) with the log.

## Error messages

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
