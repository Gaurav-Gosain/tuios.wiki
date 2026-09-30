tuios v0.8.2 changes what a session rename does, and some new features need a v0.8.2 daemon. This page lists each change and what to do.

The full release notes are at [tuios.dev/releases/v0-8-2](https://tuios.dev/releases/v0-8-2).

## Session rename

- The session picker, the sidebar and the rename key now change the name of the session. Before, they changed a display label only.
- A process that runs in a pane keeps the old `TUIOS_SESSION`. tuios commands with the old name still reach the session.
- `tuios attach` with the old name fails. The message names the new name.
- `tuios set-session-name` still sets a display label. `tuios ls` shows the label beside the name.

## Mixed versions

- The scratch terminal, command keys of type `scratch` and session rename need a v0.8.2 daemon. To start a v0.8.2 daemon, run `tuios kill-server` after the upgrade. This closes every pane in every session, so save your work first.

## Related

- [Sessions & Daemon Mode](Sessions-and-Daemon-Mode#switching-sessions): what a rename changes
- [CLI Reference](CLI-Reference#rename-session): `tuios rename-session`
- [Keybindings](Keybindings#scratch-terminal): the scratch terminal
- [Keybindings](Keybindings#command-keys): command keys
