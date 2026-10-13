Where to look when building or changing oc itself.

- What oc adds and how complete each part is: [FORK.md](https://github.com/fosterbarnes/oc/blob/main/FORK.md)
- Stock OpenCode in this checkout: [README.OG.md](https://github.com/fosterbarnes/oc/blob/main/README.OG.md)
- Build, install, test, and release scripts: [SCRIPTS.md](https://github.com/fosterbarnes/oc/blob/main/SCRIPTS.md)
- Keeping up with upstream OpenCode: [UPSTREAM-SYNC.md](https://github.com/fosterbarnes/oc/blob/main/UPSTREAM-SYNC.md)

The Bun workspace lives in `src/`; run `bun` from `src` or a package under it. You'll need:

- Bun, but not 1.4.0: it crashes the Windows TUI. The build scripts upgrade Bun to a canary
  release automatically if they find 1.4.0.
- scc, for the line counts `prePush.ps1` writes into the README.
- GitHub CLI, for the release scripts.

The version is in `src/.version/version`, the next commit message in `buildNotes.txt`, and the
development history in `buildNotes.md`.
