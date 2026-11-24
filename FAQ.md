## Do I need Claude Code or Cursor subscriptions?

No. oc works with any model stock OpenCode supports. The Claude Code and Cursor models are extras
for people who already pay for those plans.

## Does this replace OpenCode?

No. oc is a fork of OpenCode 1.19.3 with extra features. Stock OpenCode is still the stable,
general option.

## Is using my Claude subscription this way allowed?

<!-- TODO(user): review this answer before publishing. Sources: https://code.claude.com/docs/en/legal-and-compliance
and https://www.theregister.com/software/2026/02/20/anthropic-clarifies-ban-on-third-party-tool-access-to-claude/5014546 -->

For chat, oc runs the official, unmodified Claude Code CLI, which you sign in to through
Anthropic's own login. Anthropic's Claude Code terms describe signing in to the unmodified Claude
Code CLI with your own subscription as allowed, and forbid third-party apps that use subscription
credentials directly. One exception to be aware of: the Claude usage meter in the sidebar
(shown when the CLI is signed in) reads the CLI's saved token to fetch your usage numbers. The Cursor provider talks
to Cursor's service in an unofficial way. oc is not affiliated with Anthropic, Cursor, or OpenAI;
you are responsible for following each provider's terms.

## Why doesn't `ctrl+c` quit?

In oc's key layout it clears the prompt. Quit with `ctrl+x q` or `/exit`, or switch to stock keys
with **Keybind layout** in `ctrl+o`. See [Keybinds](Keybinds).

## Why is oc still running after I closed the window?

That's the background server; it makes the next launch fast. Stop it with `oc --kill-server`, or
run `opencode` instead if you'd rather not have it. See [Launching](Launching).

## Is there a macOS or Linux version?

oc works on Windows 10/11 and macOS (Apple Silicon). macOS is newer and less tested, and has no
installer yet: build and install it from source with PowerShell 7 (`brew install powershell`), as
described in [Install](Install#macos). It installs to `~/.local/bin`. Linux is not supported yet.
Full Windows, macOS, and Linux support ships on or before 0.3.0.
