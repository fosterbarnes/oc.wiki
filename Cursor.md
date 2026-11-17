oc signs in through Cursor's browser login and talks to Cursor's service directly, so the Cursor
app does not need to be open. A small local relay (`cursor-runtime`, needs Node.js on PATH) carries
the connection; it starts the first time you use a Cursor model and stops with the server. Cursor's
own plan mode is turned off so oc's planning agents stay in charge. Some Cursor-native actions are
not bridged, such as screen recording and computer use. **Update Cursor CLI** in `ctrl+o` updates
the Cursor agent CLI, not the Cursor editor; it shows only when the CLI is installed. Based on
[oakimov/cursor-opencode-provider](https://github.com/oakimov/cursor-opencode-provider). (beta)
