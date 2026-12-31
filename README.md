# Icebreaker

A cyberdeck theme for Discord, cut from black ice. Red is the chassis, cyan is whatever is live or selected, and amber is anything that needs you.

![Preview](preview.webp)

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
| `--ib-frost` | Thin lines and hover tints |
| `--ib-name` | Label in the top bar. `""` hides it |
| `--ib-cut` | Size of the cut corners. `0px` for square |
| `--ib-gap` | Space around the chat screen |
| `--ib-scanlines` | `0` turns scanlines off, `0.06` is heavy |
| `--ib-facet` | Strength of the cut-glass shine. `0` turns it off |
| `--ib-glow` | `0` turns glow off |
| `--ib-boot` | Length of the startup sequence. `0s` skips it |
| `--ib-boot-log` | The startup text. `\A` starts a new line |
| `--ib-city` | Strength of the skyline and traffic. `0` hides both. The skyline has its own fixed colours |

The large wordmark in the startup sequence is drawn, so changing `--ib-name` does not change it.

## Motion

- **Launch:** the ice takes a hit, cracks and shatters into four shards.
- **Servers, buttons and reactions:** the cut corners flip on hover, and they press in when clicked.
- **Channels:** the row powers on, the name decrypts, the chat switches on like an old tube and the near towers rise.
- **Scrolling:** the two rows of the city slide at different speeds as you move through the chat.
- **Messages:** the newest one transmits in.
- **Things that need you:** unread badges land hard and the New line docks from the right.
- **Message box:** a current runs along the top edge when you click into it.
- **Voice:** a ring closes on whoever starts speaking.
- **Coming back to Discord:** a packet crosses the top wire, the label stutters and traffic passes through the city.

Nothing loops, so the theme does no animation work while Discord sits idle. All animation turns off with Reduced Motion, in Discord or in your system settings.

## If a Discord update breaks something

Discord changes the random ending of its class names (`chat_z_gUBg`), so the theme matches only the readable part (`chat_`). It should survive most updates. If a part loses its styling, that component was probably renamed.

## Licence

[MIT](LICENSE)
