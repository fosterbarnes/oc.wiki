Where to look when building or changing oc itself.

- What oc adds and how complete each part is: [FORK.md](https://github.com/fosterbarnes/oc/blob/main/FORK.md)
- Build, install, test, and release scripts: [SCRIPTS.md](https://github.com/fosterbarnes/oc/blob/main/SCRIPTS.md)
- Keeping up with upstream OpenCode: [UPSTREAM-SYNC.md](https://github.com/fosterbarnes/oc/blob/main/UPSTREAM-SYNC.md)

The Bun workspace lives in `src/`; run `bun` from `src` or a package under it. You'll need:

- Bun, but not 1.4.0: it crashes the Windows TUI. The workspace pins 1.4.2; on Windows the build
  scripts upgrade a stable 1.4.0 or older Bun to a canary release automatically.
- GitHub CLI, for the release scripts.

On Windows, the **oc Dev. Work Dependencies** section of the setup's dependency window installs
these and the rest of the build tools (see [Install](Install#setup-exe)). On macOS, see
[Install](Install#macos).

The version is in `src/.version/version`, the next commit message in
`docs/buildNotes/buildNotes.txt`, and the development history in `docs/buildNotes/buildNotes.md`.
