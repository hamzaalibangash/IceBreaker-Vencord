# Icebreaker

A cyberdeck theme for Discord. Red is the chassis, cyan is whatever is live or selected, and yellow is anything that needs you.

![Preview](preview.png)

The preview is a mock-up built on Discord's own stylesheets, not a screenshot of the app.

## Install

**Vencord, Equicord or Vesktop**
1. Open Settings > Themes and click Open Themes Folder.
2. Copy `Icebreaker.theme.css` into that folder.
3. Click Load Missing Themes (or restart Discord), then turn Icebreaker on.

**BetterDiscord**
1. Open Settings > Themes and open the themes folder.
2. Copy `Icebreaker.theme.css` in and turn it on.

Turn off other themes first, including any links under Online Themes. Set Discord's own appearance to Dark.

## Customise

Edit the `SETTINGS` block at the top of the file.

| Setting | What it does |
| --- | --- |
| `--ib-red`, `--ib-cyan`, `--ib-yellow` | The three signal colours |
| `--ib-name` | Label in the top bar. `""` hides it |
| `--ib-cut` | Size of the cut corners. `0px` for square |
| `--ib-gap` | Space around the chat screen |
| `--ib-scanlines` | `0` turns scanlines off, `0.06` is heavy |
| `--ib-glow` | `0` turns glow off |

## If a Discord update breaks something

Discord changes the random ending of its class names (`chat_z_gUBg`), so the theme matches only the readable part (`chat_`). It should survive most updates. If a part loses its styling, that component was probably renamed.
