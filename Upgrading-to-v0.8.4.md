tuios v0.8.4 is a fix release. It has no breaking changes. Some fixes are in the daemon, so start a new daemon after the upgrade.

The full release notes are at [tuios.dev/releases/v0-8-4](https://tuios.dev/releases/v0-8-4).

## Start a v0.8.4 daemon

The fixes to `tuios xpanes -ss`, the untrusted content fence and the herdr socket are in the daemon. To start a v0.8.4 daemon, run `tuios kill-server` after the upgrade. This closes every pane in every session, so save your work first.

## Homebrew

Homebrew no longer shows a deprecation warning for the tuios casks. If you installed tuios from homebrew-core, run:

```bash
brew update && brew upgrade tuios
```

## Coming from v0.8.2 or older

Read [Upgrading to v0.8.3](Upgrading-to-v0.8.3) first. That release changed the herdr variables and the scratch terminal keys.

## Related

- [herdr Compatibility](herdr-Compatibility): the herdr socket API
- [CLI Reference](CLI-Reference#kill-server): `tuios kill-server`
