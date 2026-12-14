> [!WARNING]
> This wiki is out of date. oc is being cleaned up: features are being reviewed and some will be
> removed, so pages here may describe behavior that changed or no longer exists. The wiki will be
> rewritten once the cleanup is done.

**oc** is a build of [OpenCode](https://github.com/anomalyco/opencode) with extra features: Claude Code
models, one session list for every project, a background server for fast launches, and a
sidebar with usage, files, scripts, and sub-agents.

> [!NOTE]
> oc works on Windows 10/11 and macOS (Apple Silicon; newer and less tested, no installer yet).
> Linux is not supported yet. Full Windows, macOS, and Linux support ships on or before 0.3.0.
> Features marked **(beta)** work but are still being polished.

## Quick start

1. **Install:** follow [Install](Install).
2. **Open a project:** run `oc <folder>`, or `occ` to reopen your last session. See [Launching](Launching).
3. **Pick a model:** press `ctrl+m`. To use your Claude subscription, see
   [Claude Code](Claude-Code).
4. **Find oc's commands:** press `ctrl+o` for the oc command list.

`ctrl+c` does not quit in oc. Quit with `ctrl+x` then `q`, or `/exit`. See [Keybinds](Keybinds).

## Find a topic

| I want to... | Page |
|---|---|
| Install, update, or uninstall oc | [Install](Install) |
| Open projects, restart oc, or stop the background server | [Launching](Launching) |
| Find old sessions, mark them done, or work in a copy of the repo | [Sessions](Sessions) |
| Use the sidebar: usage, files, scripts, sub-agents | [Sidebar](Sidebar) |
| Learn or change the keys | [Keybinds](Keybinds) |
| Use my Claude subscription, or several Claude accounts | [Claude Code](Claude-Code) |
| Use OpenCode's Claude Agent provider with my Claude Code login | [Claude Agent](Claude-Agent) |
| Write agents, commands, and skills | [Agents and Skills](Agents-and-Skills) |
| Look up a setting | [Configuration](Configuration) |
| Find separate projects that work with oc | [Companion Tools](Companion-Tools) |
| Fix an error or find the logs | [Troubleshooting](Troubleshooting) |

## Help

- Common questions: [FAQ](FAQ)
- Something broken: [Troubleshooting](Troubleshooting), then [open an issue](https://github.com/fosterbarnes/oc/issues)
- Build oc from source: [Developing](Developing)
- Why oc exists: [Why I made oc](Why-I-Made-oc)
