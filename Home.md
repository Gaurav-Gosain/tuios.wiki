<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Gaurav-Gosain/tuios/main/assets/brand/banner-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Gaurav-Gosain/tuios/main/assets/brand/banner-light.png">
    <img alt="tuios: a terminal window manager that knows what your agents are doing" src="https://raw.githubusercontent.com/Gaurav-Gosain/tuios/main/assets/brand/banner-light.png" width="100%">
  </picture>
</p>

<p align="center"><strong>A terminal window manager that knows what your agents are doing.</strong></p>

<p align="center">
  <a href="https://tuios.dev">Docs site</a> ·
  <a href="https://tuios.dev/learn">Learn tuios, hands on</a> ·
  <a href="https://github.com/Gaurav-Gosain/tuios/releases">Releases</a> ·
  <a href="https://github.com/Gaurav-Gosain/tuios">Source</a>
</p>

TUIOS runs many shells inside one terminal. Each shell gets its own window. You arrange windows with tiling or by hand, group them into nine workspaces, and detach and come back later without losing anything. Panes that run coding agents report whether the agent is working, idle or waiting for you.

## Install

```bash
brew install tuios                    # Homebrew
yay -S tuios-bin                      # Arch (AUR)
go install github.com/Gaurav-Gosain/tuios/cmd/tuios@latest
curl -fsSL https://raw.githubusercontent.com/Gaurav-Gosain/tuios/main/install.sh | bash
```

Then run `tuios`. Nix, Docker, release binaries and building from source are in [Getting Started](Getting-Started#install). Prebuilt binaries are on the [releases page](https://github.com/Gaurav-Gosain/tuios/releases).

Coming from v0.12.0? Read [Upgrading to v0.12.1](Upgrading-to-v0.12.1). The drop preview is a frame now.

Coming from v0.11.1? Read [Upgrading to v0.12.0](Upgrading-to-v0.12.0). It needs macOS 13 or later and a restarted daemon, and copy commands, agent resume and quiet agents changed.

Coming from v0.11.0? Read [Upgrading to v0.11.1](Upgrading-to-v0.11.1). It fixes security problems in the daemon, so restart it.

Coming from v0.10.1? Read [Upgrading to v0.11.0](Upgrading-to-v0.11.0). A pane reaches other panes differently, the agents view replaces the Inbox panel, and a command in a pane acts on the pane's own session.

Coming from v0.10.0? Read [Upgrading to v0.10.1](Upgrading-to-v0.10.1). The clock, the prefix badge and the pane environment changed.

Coming from v0.9.3? Read [Upgrading to v0.10.0](Upgrading-to-v0.10.0). The theme on Omarchy, the `TERM` of new sessions, some terminal mode keys and [Option characters on macOS](Upgrading-to-v0.10.0#option-characters-on-macos) changed. Coming from v0.9.2? Read [Upgrading to v0.9.3](Upgrading-to-v0.9.3). The default `window_size`, the daemon socket folder and some security rules changed. Coming from v0.8.4? Read [Upgrading to v0.8.5](Upgrading-to-v0.8.5). Coming from v0.8.3? Read [Upgrading to v0.8.4](Upgrading-to-v0.8.4). Coming from v0.8.2? Read [Upgrading to v0.8.3](Upgrading-to-v0.8.3) first. Every pane now gets herdr's variables, and the scratch terminal keys changed.

## Features

- **Modal, vim-style:** window management mode arranges windows, terminal mode types into one.
- **Tiling:** BSP by default, plus master-stack, scrolling columns, zoom and nine workspaces.
- **Persistent sessions:** a daemon owns the shells, so detaching costs nothing and layouts survive a restart.
- **Agent aware:** panes report agent state and raise alerts, the agents view collects what agents wait on and shows what each one is doing, and you can review what an agent changed.
- **Remote hosts:** open sessions and single panes on other machines over ssh.
- **Scriptable:** a JSON control protocol, CLI verbs, tape scripts and shell hooks.
- **A capable terminal:** kitty graphics, sixel, the kitty keyboard protocol, copy mode and 345 themes.

## Contents

| Section | Pages |
|---------|-------|
| **Start here** | [Introduction](Introduction) · [Getting Started](Getting-Started) · [Learn tuios, hands on](https://tuios.dev/learn) · [Keybindings](Keybindings) · [Hints](Hints) · [Finding a Pane](Finding-a-Pane) · [TUIOS vs Others](TUIOS-vs-Others) |
| **Windows and Layout** | [Layout Modes](Layout-Modes) · [BSP Tiling](BSP-Tiling) · [Session Rail](Session-Rail) · [Themes and Appearance](Themes-and-Appearance) · [Configuration](Configuration) |
| **Sessions and Machines** | [Sessions & Daemon Mode](Sessions-and-Daemon-Mode) · [Remote Hosts](Remote-Hosts) · [Web Terminal](Web-Terminal) |
| **Agents** | [Agents](Agents) · [Inbox and Review](Inbox-and-Review) · [Agent Messaging](Agent-Messaging) · [Program Status](Program-Status) · [Worktrees](Worktrees) · [Task Boards](https://tuios.dev/docs/task-boards) · [Rex](https://tuios.dev/docs/rex) |
| **Scripting** | [Control Protocol](Control-Protocol) · [Hooks](Hooks) · [Tape Scripting](Tape-Scripting) · [Project Tapes](Project-Tapes) |
| **Recording** | [Tape Recording](Tape-Recording) · [Screenshots](Screenshots) · [Showkeys Overlay](Showkeys-Overlay) |
| **Reference** | [CLI Reference](CLI-Reference) · [Architecture](Architecture) · [Library Usage](Library-Usage) · [Contributing](Contributing) · [Brand and logo](https://tuios.dev/brand) |

