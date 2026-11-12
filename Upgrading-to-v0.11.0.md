tuios v0.11.0 changes how a pane reaches other panes, the agents view, the scrollback capture and which session a command in a pane acts on. This page lists each change and what to do.

The full release notes are at [tuios.dev/releases/v0-11-0](https://tuios.dev/releases/v0-11-0).

## Restart the daemon

The cockpit, the threads, TML surfaces, native plugins, mail, kitty images over links and the security fixes need the new daemon. After you update, run:

```bash
tuios restart-server
```

It shows which programs stop and what comes back, and asks first. Each session comes back with its layout, its pane history and new shells. tuios offers to resume the agents that can resume. A daemon older than v0.11.0 does not tell its clients that it stops. Its clients wait 6 seconds and then quit, so attach again after that. From v0.11.0 on, clients attach again by themselves. See [Restarting the daemon](https://tuios.dev/docs/daemon-restart).

## Agent state from another pane

A pane sets the agent state only of its own window. A report about another pane needs the `respond` grant. This covers `set-agent-state`, `set-agent-meta`, `set-agent-session`, `report-agent-activity`, `ask-human` and `request-approval`. A hook or another program that tuios starts outside every pane reports for no pane. You can still set the state of any pane from your own terminal outside tuios.

A command under `[hooks]` in your config that calls `set-agent-state` is now refused. tuios runs that command outside every pane.

## A command in a pane without `-s`

A tuios command that runs inside a pane and leaves out `-s` now acts on the pane's own session. Before, it acted on the most recently active session, which can be another session. Commands that you run outside every pane do not change. A script in a pane that relied on the old default must pass `-s` with the session it wants.

## Typing from a pane

From inside a pane, `send-text` and `send-keys` need `-w`. Before, they typed into the pane that you have in focus.

From inside a pane, these two commands and `paste-buffer` also refuse a target pane on `needs_input`, with the error `agent_blocked`. This holds a pane with the `respond` grant too. To answer the prompt, pass `--allow-blocked`. A tmux script that runs through the tmux shim and types into a waiting pane is refused the same way. Commands that you run outside every pane do not change.

## A pane that asks the person shows needs_input

While `ask-human` from inside a pane waits, that pane shows `needs_input` with the question as its note. When the call returns, the pane shows its earlier state again. A script that waits for `needs_input` now also wakes on such a question. To tell the two apart, read `list-attention`: the question is an item of kind `ask`.

## capture-pane --scrollback keeps the last 3 commands

`tuios capture-pane --scrollback` without `--lines` now keeps the last 3 commands of the history, in at most 2000 lines. A long output keeps its start and its end, and one line replaces the middle. A shell that sends no OSC 133 marks gives the last 2000 lines. A note on stderr says what the capture left out. The JSON gives the count in `lines_omitted`. A script that reads the whole history must add `--lines 0`. The capture also drops the blank rows below the cursor, as `--lines` always did.

## Mail wakes an agent at rest

An idle agent with unread mail now gets one line typed into it after 5 seconds. The line tells it to read the mail. To stop this, set `wake = false` under `[agents.mail]`. A change to `true` waits for `tuios config apply` from outside tuios.

## Asks of one agent take turns

A second `ask-agent` to a busy agent now waits for its turn, up to its `--timeout`. Before, it failed with `not_ready` after `--ready-timeout`. The CLI no longer stops a default ask after 10 seconds.

## The agents view replaces the Inbox panel

`ctrl+b i` opens the full-screen agents view. The Inbox items are its Needs you group. Some keys moved:

- `n` opens the New agent sheet. Reject with a reason is now `R`.
- `x` marks an agent for a bulk answer. Before, it was `space`, which is now peek.
- `f` steps through the items, then each kind, then every agent.
- The tab "Live" is now "Pane".

Every key is a binding in `[keybindings.inbox]`.

## Plugins

- A native plugin waits for your approval on each machine, also when it comes from `plugins.lock`. Approve it in the dialog or with `tuios plugins approve ID`.
- `tuios plugins approve` and `tuios plugins install --grant admin` need a running tuios daemon.
- A process that a plugin started cannot turn a plugin on or off. Do that from a terminal outside tuios.
- The `tuios plugins` commands that change plugins (`install`, `link`, `unlink`, `enable`, `disable` and `build`) are refused inside a tuios pane. Run them from a terminal outside tuios.
- herdr plugins keep the default pane grants of `[agents.permissions]`. To give one fewer grants, add a `tuios-plugin.toml` with `[herdr] manifest = "herdr-plugin.toml"` and the grants it needs. Then install it again.

## Workspaces

- A workspace number is now its place. Move a workspace, and its number changes with it. Close workspace 2 of 3, and workspace 3 becomes 2 ([#875](https://github.com/Gaurav-Gosain/tuios/pull/875)).
- Each workspace keeps the layout mode that you chose on it. A workspace with no choice uses `startup.layout` ([#712](https://github.com/Gaurav-Gosain/tuios/pull/712)).
- `ctrl+alt+1` to `9` (`ctrl+opt+1` to `9` on macOS) now send the focused pane to a workspace. A config that already binds those keys keeps them. `tuios keybinds doctor` then lists `send_to_workspace_N` with no key ([#971](https://github.com/Gaurav-Gosain/tuios/pull/971)).

## Lock mode and the zellij preset

The zellij preset now turns lock mode on. Every key but `ctrl+g` goes to the pane. To use `alt+1` to `alt+9` and the other tuios chords again, set `lock = false` under `[keybindings]` ([#1081](https://github.com/Gaurav-Gosain/tuios/pull/1081)).

## Looks

- With no focused border colour set, the terminal mode border is now a step darker than the window mode border on most themes. To keep one colour for both, set `appearance.border_focused_color`.
- The small dialogs now draw their frame in your `appearance.border_style`. Before, they were always rounded.
- The rail's cursor row is now bold and underlined at 256 colours and truecolor.

## Worktree sessions

The quit menu's "Delete worktree and quit" (`w`) now opens the close dialog first. A worktree with commits that no branch, tag or remote holds is refused with `worktree_detached`.

## Fans

A `fan` with the name of a fan that exists is refused with `fan_exists`. To add attempts to a fan, use `tuios fan --join SESSION`. A fan with no name gets a free name, such as `-2` after the name ([#972](https://github.com/Gaurav-Gosain/tuios/pull/972)).

## tuios-web

- tuios-web refuses `--no-auth` with `--host 0.0.0.0`, `::` and the other addresses that listen on every interface. Bind to `localhost`, give one interface address, or set a password with `--random-password` or `--password-file`. A container with a published port needs a password.
- tuios-web resolves a `--host` name once and binds that address. It refuses a name with both loopback and other addresses, and a name that resolves to a link-local address.
- On Windows, tuios-web refuses a password file that another account owns or can read. The error shows the `icacls` command that fixes the file.
- tuios-web refuses a `--host` with a port, such as `--host 10.0.0.1:7708`. Give the port with `--port`.

## Agent approvals

A config reload can now only narrow `[agents.approvals]`. A rule that the file drops stays in force until you run `tuios config apply` from outside tuios or restart the daemon. `panes_may_allow` stays off until then too. The Inbox shows a "config.toml change waits" item. A rule that the file adds applies at once.

## Files over a link

A linked machine can no longer read `~/.gitconfig`, `~/.config/git`, your shell start files, `~/.config/environment.d` and other files that hold credentials. A folder copy over a link leaves those entries out. `tuios cp` then says how many items it did not copy, and exits with status 3. `.pub` keys stay readable.

The list now also covers the snap and flatpak browser folders, Thunderbird, Signal, Discord, Slack, Telegram, VS Code and common crypto wallets. A kitty image that a pane on a linked machine names by path follows the same rules.

## Session names

tuios refuses a session name of dots only, a name that ends in a dot, and the Windows device names (`con`, `prn`, `aux`, `nul`, `com1` to `com9`, `lpt1` to `lpt9`). This applies on every system, so a saved session can move between machines. An old saved session named `con` still loads outside Windows.

## Keyboard flags at exit

tuios now pushes its kitty keyboard flags at start and pops them at exit. Your terminal gets its own flags back. Before, tuios set the flags to 0 at exit.

## Theme notice

A program that turns on mode 2031 now gets the notice on every palette change, not only on a switch between dark and light.

## New config keys

```toml
[keybindings]
lock = false                          # true gives every key but the leader to the pane

[notifications]
bell = "toast"                        # "forward", "both" or "off"

[appearance]
border_focused_color_window = ""      # the focused border in window mode
border_focused_color_terminal = ""    # the focused border in terminal mode
frame_panels = false                  # frame the palette and other panels in border_style
popup_dim = 0                         # dim behind a focused tuios popup, 0 to 90
dock_mode_split_letter = true         # false hides the V or H in the mode pill

[appearance.sidebar]
cursor_background = ""                # the background of the rail's cursor row

[agents.mail]
wake = true                           # type one line into an idle agent with unread mail
```

## For developers

- `go install` of tuios needs Go 1.26.8 or newer.
- New modules in `go.work`: `tml`, `loom`, `plot` and `sketch`.
- `vt.SetReportColors(fg, bg, pal)` replaces `SetReportPalette` in `tuios.dev/vt` v0.3.0.
- A harness manifest can set `shared_server`, `session_file` and `by_session`. A `[transcript]` block names the transcript format.

---

**Full Changelog**: https://github.com/Gaurav-Gosain/tuios/compare/v0.10.1...v0.11.0
