TUIOS is a terminal multiplexer and window manager with workspaces, tiling, persistent sessions and a vim-style modal interface.

TUIOS (Terminal UI Operating System) runs many shells inside one terminal. Each shell gets its own window. You arrange windows with tiling or by hand, group them into nine workspaces, and detach and come back later without losing anything.

![tuios with four tiled panes: the git log, a diff summary and two agents. The sidebar lists the session, its files and the agents with their states.](https://tuios.dev/shots/docs-overview.webp)

## Install

**Homebrew**

```bash
brew install tuios
```

**Arch (AUR)**

```bash
yay -S tuios-bin
```

**Script**

```bash
curl -fsSL https://raw.githubusercontent.com/Gaurav-Gosain/tuios/main/install.sh | bash
```

**Go**

```bash
go install github.com/Gaurav-Gosain/tuios/cmd/tuios@latest
```

Nix, Docker, release binaries and building from source are covered in [Getting Started](Getting-Started#install).

## Run it

```bash
tuios
```

Press <kbd>n</kbd> to open a window, <kbd>i</kbd> to type in it, and <kbd>Alt</kbd>+<kbd>Esc</kbd> to get back to window management. <kbd>Ctrl</kbd>+<kbd>P</kbd> opens the command palette, which lists every command. [Getting Started](Getting-Started) walks through the rest.

> [!NOTE]
> `tuios` starts a background daemon and attaches to a session in it. Close the terminal and the session keeps running. Run `tuios` again to get it back.

## What you get

**Windows and layout**

- Two modes, modelled on vim: window management mode for arranging windows, terminal mode for typing into one.
- BSP tiling by default, with explicit splits, preselection, swapping and resizing. Master-stack and a niri-style scrolling layout are one palette command away.
- Nine workspaces, zoom, minimize, layout templates and optional shared borders.
- A session rail on the right lists your sessions, panes, files and agents.
- A command palette (<kbd>Ctrl</kbd>+<kbd>P</kbd>) and an app launcher (<kbd>Alt</kbd>+<kbd>Space</kbd>).

**Sessions**

- A daemon owns the shells, so detaching costs nothing and several terminals can attach to one session at once.
- Window layout, working directories and each pane's history come back after a daemon restart or a reboot. A live upgrade to a new build (`tuios daemon upgrade`) keeps the running programs too. See [Sessions](Sessions-and-Daemon-Mode) and [Restarting the Daemon](https://tuios.dev/docs/daemon-restart).
- Sessions and single panes can live on other machines, reached over ssh. `tuios hosts setup` links a machine in one command, and `tuios cp` copies files between them. See [Remote Hosts](Remote-Hosts).

**Scripting**

- A JSON [control protocol](Control-Protocol) on the daemon socket, with blocking waits and an event stream.
- CLI commands for the same things: `send-text`, `capture-pane`, `wait-for`, `new-window` and more.
- [Tape scripts](Tape-Scripting) to record and replay workflows, and [hooks](Hooks) that run shell commands on window, session and agent events.

**Agents**

- Panes that run coding agents report whether the agent is working, idle or waiting for you. See [Agents](Agents).
- One [Inbox](Inbox-and-Review) lists every approval, question and finished turn waiting for you, in every session, and answers them from where you are.
- Review what an agent changed, leave notes on its lines, and send them back. Fan one prompt out to several agents in git worktrees and keep the best result.
- [Task boards](https://tuios.dev/docs/task-boards) hand out work as cards, and dispatch can give the next card to a free agent or start an agent for each card.
- An agent can hand a task to a child agent with `tuios delegate` and get the answer back by mail. See [Agent Messaging](Agent-Messaging).

**Terminal**

- Vim-style copy mode over 10,000 lines of scrollback per window, plus mouse wheel scrolling and selection.
- [Multi copy mode](Layout-Modes#multi-copy-mode) searches every pane of the multifocus set at once and copies the selection of each pane.
- [Hints](Hints) put a label on each URL, path and hash in a pane. Type the label to copy the text.
- Kitty graphics (including `mpv --vo=kitty` video), sixel images cropped to their window, the kitty keyboard protocol and synchronized output.
- 345 built-in themes with a live picker, an in-app settings page, and an [Option Explorer](https://tuios.dev/docs/config-options) for every option.

**Remote access**

- `tuios ssh` serves TUIOS over SSH with public key authentication.
- `tuios-web`, a separate binary, serves it to a browser. See [Web Terminal](Web-Terminal).

## Where to go next

- **[What's new in v0.12.2](https://tuios.dev/docs/whats-new)**: Live upgrade, task boards, child agents, machine setup in one command, and the rest of the release
- **[Getting Started](Getting-Started)**: Install, first session, and the keys you need on day one
- **[Keybindings](Keybindings)**: Every default key, and how to change them
- **[Configuration](Configuration)**: The config file, themes and the settings page
- **[Sessions](Sessions-and-Daemon-Mode)**: Detach, reattach, and what survives a restart
- **[BSP Tiling](BSP-Tiling)**: Splits, preselection, resizing and layout modes
- **[Control Protocol](Control-Protocol)**: Drive the daemon from scripts and programs

## Community

- Source, issues and discussions: [Gaurav-Gosain/tuios](https://github.com/Gaurav-Gosain/tuios) on GitHub.
- License: MIT.
- Official sources: tuios lives only at [tuios.dev](https://tuios.dev) and [github.com/Gaurav-Gosain/tuios](https://github.com/Gaurav-Gosain/tuios). tuios has no X or Twitter account. An account that offers a tuios token or presale is not this project.
- [tuios-courier](https://github.com/Gsirawan/tuios-courier) by [Gsirawan](https://github.com/Gsirawan): agent mail between machines through a relay over HTTPS, for networks that block ssh. It is a separate community project. See [Agent messaging](Agent-Messaging#without-ssh).
