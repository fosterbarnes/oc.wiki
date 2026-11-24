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
`buildNotes.txt` at the repo root, and the development history in `docs/buildNotes/buildNotes.md`.

## Mirror your oc source to another machine (beta)

Palette **Mirror oc source to another machine** (`/mirror`) copies this machine's oc source
folder (the one `/revive` builds from) to another of your machines over
[Tailscale](https://tailscale.com): its commits, uncommitted changes, and new files. Ignored files
such as `node_modules` never move; the other machine builds for itself when it revives.

The dialog lists your other online machines on the same Tailscale account with their oc version,
`in sync` when they already match, the number of their own changes a mirror would overwrite, and
how many commits they are behind or ahead. `enter` on a machine mirrors to it. Afterwards that
machine's source matches this one: same commit, same uncommitted changes. Files the other machine
only has because of an earlier mirror are not its own changes, so they never trigger the `dirty`
setting below.

Requirements on both machines: an oc build with `/mirror`, a saved `/revive` source folder on the
same branch, and ssh access from this machine. Settings live in `oc.json` under `mirror`:

| Key | Values | Default |
| --- | --- | --- |
| `dirty` | What the other machine does with its own uncommitted changes: `ask`, `refuse`, `overwrite`, or `backup` (`git stash -u` there, then mirror) | `ask` |
| `revive` | Revive oc on the other machine afterwards: `ask`, `always`, or `never` | `ask` |
| `hosts` | How to reach each machine, by Tailscale host name: `{ "pc": { "ssh": "goon" } }`. `auto` uses Tailscale SSH when that machine runs it, else `ssh <host name>`; `tailscale` forces Tailscale SSH; anything else is an ssh destination | `auto` |

The first two can also be changed in the dialog. Tailscale SSH servers run only on Linux and the
open-source macOS `tailscaled` ([Tailscale SSH](https://tailscale.com/kb/1193/ssh)); Windows and
the macOS Tailscale app need OpenSSH with key login. A revive goes to one open oc window on the
other machine; with none open, oc builds there and, if its server is idle, installs and restarts
the server.

> [!CAUTION]
> `overwrite` discards the other machine's uncommitted changes. If the other machine has commits
> this one lacks, the dialog asks before dropping them from its branch (git's reflog still has them).
