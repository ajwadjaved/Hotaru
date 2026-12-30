# Implementation notes

## Things worth knowing

Eight non-obvious behaviours, all of which cost real debugging time and are baked into the code now.

**The plugin runs under a different Python than your shell.** SwiftBar is a GUI app, so `#!/usr/bin/env python3` resolves against launchd's PATH and lands on `/usr/bin/python3` — Python 3.9 on current macOS — not the 3.12 or 3.13 you probably have from Homebrew. Plugin code must stay 3.9-compatible, which rules out PEP 604 unions like `bool | None` in annotations. A syntax error there doesn't degrade the dot, it deletes it: the plugin exits non-zero and SwiftBar draws nothing at all. Test with `/usr/bin/python3 src/hotaru.5s.py`, not `python3`.

**`stop` does not always fire.** It is the only event that marks a session free, so a session that misses one stays red until something else clears it. This is why the transcript, not the hook trail, is the authority on state.

**A subagent is indistinguishable from a session by payload alone.** Its `session_id` and `conversation_id` are its own, it gets its own transcript file, and even `transcript_path` is populated — that last one is a trap, because it's *absent* for the first few tool calls, only until the transcript file exists. The two real signals are that a subagent emits nothing but `preToolUse`, and that it shares its parent's pid.

**Hooks load at startup.** Neither CLI re-reads its hook config mid-session, so changes only take effect in new sessions.

**`-p` print mode fires no hooks.** Running `cursor-agent -p "..."` non-interactively won't register a session. Only interactive sessions report, which is fine for the intended use but makes scripted testing misleading. To test, drive a real session — a tmux pane with `send-keys` works well.

**A hook's parent process is not the agent.** Hooks are spawned through a short-lived shell that exits immediately, so `getppid()` is useless for liveness. `report.py` walks up the process tree to find the long-lived agent process, stopping when it hits the terminal emulator. Without this, sessions get reaped seconds after they appear.

**SwiftBar renders `sfimage` as a template image.** That forces it monochrome, so `sfcolor` is silently ignored and you get a white blob. Hotaru draws a `●` text character coloured with `color=` instead, which can't be overridden. `sfcolor` only applies to SF Symbols embedded in the title text via `:symbol:` syntax.

**SwiftBar trims item titles by default.** The `--` prefix is the only nesting the plugin format offers, which pushes detail lines into a submenu you have to hover an arrow to reach. Leading spaces would flatten that out, except they're stripped before the item is drawn. Passing `trim=false` keeps them, so Hotaru indents each session's path and model directly under its title and the whole state of your machine is readable in one click.
