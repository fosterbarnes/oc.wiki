These are separate projects that work with oc. They are not bundled with it.

<!-- TODO(user): add links once these are public, or remove any you won't publish. -->

- **octray:** Windows tray app to open oc, open the project picker, and start, restart, or stop
  the background server.
- **SuperPlan, SuperGo, and Debug agents:** planning and execution agent profiles that use oc's
  plan tools (`plan_execute`, `plan_next_phase`, `plan_closeout`).
- **Crow:** keeps each Crow tab on one oc session.
- **Everything search MCP:** MCP server for fast file search through Everything.

## bgShell (retired)

The bgShell plugin is retired. oc's built-in background shell replaces it (see
[Sessions](Sessions#background-shell)). To move over:

1. Stop any bgShell jobs that are still running.
2. Remove the bgShell plugin from your config.
3. Change calls to `bgRun` into `bash` with `background: true`. `bgStatus` and `bgKill` keep their
   names.
4. For Claude Code, opt in to the built-in tools by setting `proxyOpencodeTools` in the
   [Claude Code](Claude-Code#claude-provider-options) provider options to
   `["bash", "bgStatus", "bgKill"]`.
