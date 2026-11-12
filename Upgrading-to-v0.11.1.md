tuios v0.11.1 fixes security problems in the daemon. This page lists the three things that behave differently.

The full release notes are at [tuios.dev/releases/v0-11-1](https://tuios.dev/releases/v0-11-1).

Run `tuios restart-server` after you update. The security fixes are in the daemon. The command shows which programs stop and what comes back, and asks first. See [Restarting the daemon](https://tuios.dev/docs/daemon-restart).

Three things behave differently after the security fixes:

- A program that reads the clipboard with an OSC 52 query gets empty content.
- tuios runs its own git with no hooks, and with no filter, textconv or diff program that only the repository's own config names. A worktree that tuios makes runs no `post-checkout` hook.
- `tuios ship` from inside a pane runs no hooks. Run it from your own terminal to keep them.
