# Azeroth Forever

A paired Light and Dark UI theme plugin for **Google Antigravity** (App `v2.42.0+`, local desktop app; not yet supported in Antigravity Web) inspired by classic World of Warcraft high-fantasy aesthetics — **Highborne Dawn** (sunlit parchment, burnished gold, and royal sapphire) for daylight and **Blackrock Twilight** (deep obsidian stone, molten ember orange, and arcane violet) for twilight.

> **Unofficial Fan-Theme Disclaimer:** *Azeroth Forever* is an unofficial, fan-made theme plugin inspired by classic high-fantasy aesthetics. It is **not** affiliated with, endorsed by, or sponsored by Blizzard Entertainment or Microsoft. All bundled wallpaper imagery was generated specifically for this theme with no third-party copyrighted game assets.

## Previews

*Rendered UI previews (`1440×900`) using the bundled `themes/*.json` palettes and live `assets/*.svg` wallpapers with Antigravity's Home vertical fade mask and Chat reading-column layout:*

### Highborne Dawn — Home (Light)

![Highborne Dawn Home preview](docs/dawn-home-preview.png)

### Highborne Dawn — Chat (Light)

![Highborne Dawn Chat preview](docs/dawn-chat-preview.png)

### Blackrock Twilight — Home (Dark)

![Blackrock Twilight Home preview](docs/twilight-home-preview.png)

### Blackrock Twilight — Chat (Dark)

![Blackrock Twilight Chat preview](docs/twilight-chat-preview.png)

## Installation

### Via Antigravity CLI (`agy`) from GitHub

```pwsh
agy plugin install https://github.com/cptjamestiberiouskirk-pixel/azeroth-forever
```

### Manual Local Install

Copy this repository folder into either:
- **Global:** `~/.gemini/config/plugins/azeroth-forever/` (`%USERPROFILE%\.gemini\config\plugins\azeroth-forever\` on Windows)
- **Workspace:** `.agents/plugins/azeroth-forever/`

Then open **Customizations > Plugins > Azeroth Forever**, click **Apply** under **Themes**, and switch modes or revert to `Default` anytime under **Settings > Appearance > Preset**.

## Themes, Palettes & Contrast

Both theme files share `"label": "Azeroth Forever"` under distinct modes (`"light"` and `"dark"`), so they pair automatically as a single preset family.

| Mode | Theme ID | Background | Card | Sidebar | Primary / Text | Link | Inline Code |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **Light** | `highborne-dawn` | `#F4ECE0` | `#FAF5EBD9` | `#E9DFCDDE` | `#1A4A99` / `#FCF8F0` | `#1A4B9C` | `#724306` |
| **Dark** | `blackrock-twilight` | `#0E0D14` | `#191B26D4` | `#0C0E14DC` | `#F07B32` / `#140A04` | `#FF9F5C` | `#CCA8FF` |

### Verified WCAG 2.1 AA Contrast (`FAILS=0`)

Both themes override all 18 Prism syntax tokens and pass WCAG 2.1 AA (`>= 4.5:1`) across opaque, translucent alpha-composited, and chat-column-shielded surfaces:

- **Highborne Dawn (`light`, `muted=#EBE3D8`):** `primaryForeground/primary` `7.98:1`, `fg/bg` `15.11:1`, `fg/card@bg` `16.12:1`, `fg/sidebar@bg` `13.62:1`, min body `11.39:1` (`sidebar@#6A5C47`), min token/syntax `5.18:1` (`syntax.comment` on `sidebar@#6A5C47`). Through `assets/dawn-chat-column.svg` (`0.86` center veil, `0.84@7.5%` shoulders over `dawn-chat.webp` `p10`/`p50`/`p90`): body `12.18:1` (`p10`), `14.46:1` (`p50`), `15.14:1` (`p90`).
- **Blackrock Twilight (`dark`):** `primaryForeground/primary` `7.06:1`, `fg/bg` `16.31:1`, min body `13.41:1` (`cardStrong@#4E2F78`), min token/syntax `5.43:1` (`syntax.comment` on `cardStrong@#4E2F78`). Through `assets/twilight-chat-column.svg` (`0.80` center veil, `0.812` with soft radial vignette over `twilight-chat.webp` `p10`/`p50`/`p90`): body `16.05:1` (`p10`), `15.37:1` (`p50`), `14.78:1` (`p90`).

> **Schema Note:** Antigravity's `themes/<id>.json` derives hover/selection tokens automatically from `background`, `foreground`, and `primary` and accepts hex color strings for the 18 Prism `syntax` keys (no separate `hover`, `selection`, `italic`, `decorator`, or `type` keys exist; `className` styles types and `attrName`/`function` style decorators).

## Animated SVG Wallpapers

All six wallpaper SVGs stay well under the `512 KiB` per-asset limit, contain zero JavaScript or external network URLs, pass strict XML parsing, and honor `@media (prefers-reduced-motion: reduce)` by disabling all animations cleanly:

- **Highborne Dawn (Light):** `assets/dawn-home.svg`, `assets/dawn-chat-backdrop.svg` (embedded `1600×900` `quality=90` WebP + sunrise god-rays, hotspot-aligned `feGaussianBlur` + `feMerge` sapphire lantern & bronze brazier blooms, water shimmer, rising motes/embers), and stretch-safe `assets/dawn-chat-column.svg` (`0.86` center veil, `0.84@7.5%` shoulders, `non-scaling-stroke` gutters, outer pinpoint glints).
- **Blackrock Twilight (Dark):** `assets/twilight-home.svg`, `assets/twilight-chat-backdrop.svg` (embedded `1600×900` `quality=90` WebP + moonlit twilight shafts, subtle rain-mist streaks, hotspot-aligned `feGaussianBlur` + `feMerge` amber lantern, forge brazier, runestone & furnace window blooms, rising motes/embers), and stretch-safe `assets/twilight-chat-column.svg` (`0.80` center veil, `non-scaling-stroke` gutters, outer pinpoint glints).
- **Shared Emblem:** `assets/logo.svg` (`128×128` split-realm medallion icon with transparent padding and burnished-gold border).

## License

Released under the [MIT License](LICENSE) — Copyright (c) 2026 Jim Burke.
