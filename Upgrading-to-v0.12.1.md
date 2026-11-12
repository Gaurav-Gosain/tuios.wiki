tuios v0.12.1 changes the drop preview and corrects one line of the v0.12.0 notes.

The full release notes are at [tuios.dev/releases/v0-12-1](https://tuios.dev/releases/v0-12-1).

- **The drop preview is only a frame.** While you drag a pane in BSP, the preview now draws a frame with no tint inside. Set `appearance.drop_preview = "fill"` to get the tint back ([#1408](https://github.com/Gaurav-Gosain/tuios/pull/1408)).
- **A correction to the v0.12.0 notes.** `tuios restart-server` does not apply the SSH fix from v0.12.0, because the limits are in the `tuios ssh` process. If you run `tuios ssh` where other people can reach it, restart that process too ([#1392](https://github.com/Gaurav-Gosain/tuios/pull/1392)).
