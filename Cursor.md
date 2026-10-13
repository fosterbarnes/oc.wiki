# Cursor

oc signs in through Cursor's browser login and talks to Cursor's service directly, so the Cursor
app does not need to be open. A small local relay (`cursor-runtime`, needs Node.js on PATH) carries
the connection; it starts the first time you use a Cursor model and stops with the server. Cursor's
own plan mode is turned off so oc's planning agents stay in charge. Based on
[oakimov/cursor-opencode-provider](https://github.com/oakimov/cursor-opencode-provider). (beta)
