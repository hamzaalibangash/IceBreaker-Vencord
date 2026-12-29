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
| `--ib-boot` | Length of the startup sequence. `0s` skips it |
| `--ib-boot-log` | The startup text. `\A` starts a new line |
| `--ib-city` | Strength of the skyline and traffic. `0` hides both |

The large wordmark in the startup sequence is drawn, so changing `--ib-name` does not change it.

## Motion

- **Launch:** the wordmark breaks in two and the hatch opens.
- **Servers and buttons:** the cut corners flip on hover, like a latch.
- **Channels:** the row powers on, the name decrypts and the chat tunes in.
- **Messages:** the newest one transmits in.
- **Message box:** a current runs along the top edge when you click into it.
- **Coming back to Discord:** a packet crosses the top wire, the label stutters and traffic passes through the city behind the chat. Traffic also passes when you open a channel.

Nothing loops, so the theme does no animation work while Discord sits idle. All animation turns off with Reduced Motion, in Discord or in your system settings.

## If a Discord update breaks something

Discord changes the random ending of its class names (`chat_z_gUBg`), so the theme matches only the readable part (`chat_`). It should survive most updates. If a part loses its styling, that component was probably renamed.

## Licence

[MIT](LICENSE)
