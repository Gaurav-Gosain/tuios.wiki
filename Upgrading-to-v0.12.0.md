tuios v0.12.0 needs macOS 13 or later and a restarted daemon, and changes copy commands, agent resume, quiet agents and the Settled shelf. This page lists each change and what to do.

The full release notes are at [tuios.dev/releases/v0-12-0](https://tuios.dev/releases/v0-12-0).

- **macOS 13 or later.** tuios is now built with Go 1.27.3, which needs macOS 13 (Ventura) or later. On macOS 12 or earlier, stay on v0.11.1 ([#1342](https://github.com/Gaurav-Gosain/tuios/pull/1342)).
- **Restart the daemon and `tuios ssh`.** Most fixes are in the daemon. An old daemon keeps the old behaviour until you run `tuios restart-server`. The SSH fix is in the `tuios ssh` process, so restart that process too. There is no live move from a v0.11.1 daemon, because the handoff format is now version 2 ([#1365](https://github.com/Gaurav-Gosain/tuios/pull/1365)).
- **Copy commands that print nothing.** A `copy_command` or copy pipe that exits 0 and prints nothing no longer fills the clipboard. A command such as `xclip -selection primary >/dev/null` now leaves the clipboard as it was. This matches tmux ([#1372](https://github.com/Gaurav-Gosain/tuios/pull/1372)).
- **Resume keeps your flags.** An agent now resumes with the flags you started it with, such as `--model`. A flag that turns approvals off gets a warning, and `daemon.resume_agents = "auto"` does not resume that agent. Press `y` to resume it ([#1359](https://github.com/Gaurav-Gosain/tuios/pull/1359)).
- **A quiet agent can show as `unknown`.** A hooked agent that reported `working` and then sends no report for 10 minutes now reads `state: unknown` and `reason: silent` in `list-agents` and `get-agent-state`. Set `[agents] silent_after = "off"` to turn this off ([#1353](https://github.com/Gaurav-Gosain/tuios/pull/1353)).
- **Settled replaces Earlier.** The Earlier group in the agents view is now the Settled shelf ([#1360](https://github.com/Gaurav-Gosain/tuios/pull/1360)).
- **Shorter info messages.** An info or success message now stays up for 2 seconds, not 6. Set `notifications.duration` to change this ([#1210](https://github.com/Gaurav-Gosain/tuios/pull/1210)).
- **The `ascii` glyph set.** `glyphs = "ascii"` now also draws the agent state marks in ASCII ([#1046](https://github.com/Gaurav-Gosain/tuios/pull/1046)).
