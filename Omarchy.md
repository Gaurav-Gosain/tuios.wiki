# Omarchy

*(Added in v0.10.0)*

On [Omarchy](https://omarchy.org), tuios uses the Omarchy theme. You do not set anything. When you switch the theme, tuios changes its colours at the same moment as your terminal. You do not restart tuios and you do not press a key.

- The panes get the colours Omarchy gives kitty, ghostty and foot.
- The rail, the dock, the borders and the dialogs take the theme's accent and grounds.
- A program that asks for the terminal's colours (OSC 10, 11 and 4) gets the theme's colours, in a daemon session too.
- A program that turned on mode 2031 gets a report when the theme changes between light and dark.

## The setting

| `appearance.theme` | With Omarchy | Without Omarchy |
|---|---|---|
| empty (default) | The Omarchy theme | Your terminal's colours |
| `omarchy` | The Omarchy theme | Your terminal's colours, and a warning |
| `none` | Your terminal's colours | Your terminal's colours |
| a theme id | That theme | That theme |

Each installed Omarchy theme is also in the theme list as `omarchy/NAME`, such as `omarchy/gruvbox`. Such an id does not change with the Omarchy theme.

On a machine without Omarchy, tuios watches nothing. A theme that you pick by hand stays when the Omarchy theme changes.

`tuios list-themes` shows what tuios found:

```
omarchy: Tokyo Night, from /home/you/.local/state/omarchy/current. tuios follows it.
```

Full page: [tuios.dev/docs/omarchy](https://tuios.dev/docs/omarchy). The library behind it: [swatch](https://tuios.dev/docs/libraries/swatch).
