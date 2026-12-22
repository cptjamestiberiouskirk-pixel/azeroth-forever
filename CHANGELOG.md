# Changelog

All notable changes to **Azeroth Forever** are documented in this file.

## [Unreleased]

## [1.0.1] - 2026-12-22

### Changed
- Replaced static base wallpaper PNGs with full Kyoto-style rendered `1440×900` UI previews (`docs/dawn-home-preview.png`, `docs/dawn-chat-preview.png`, `docs/twilight-home-preview.png`, `docs/twilight-chat-preview.png`) mounting the live `themes/*.json` palettes and `assets/*.svg` wallpapers in Chromium.
- Refined `assets/twilight-chat-backdrop.svg` brazier and lantern optical blooms (replacing hard-edged solid inner ellipses with soft radial gradients centered on the iron fire basket) and tightened `assets/dawn-chat-column.svg` shoulder feather (`0.84@7.5%`, `0.86@50%`) for cleaner left-edge prose legibility (`p10` body contrast `12.18:1`, `p50` `14.46:1`, `p90` `15.14:1`).

## [1.0.0] - 2026-12-22

### Added
- Initial release of the paired **Azeroth Forever** Light and Dark theme plugin (`themes/highborne-dawn.json` and `themes/blackrock-twilight.json`) for Antigravity App `v2.42.0+`.
- **Highborne Dawn (`light`):** warm stone-parchment palette (`#F4ECE0` background, `#1E1711` foreground, `#1A4A99` royal sapphire primary / `#FCF8F0` text at `7.98:1`, `#724306` inline code, translucent `#FAF5EBD9` card and `#E9DFCDDE` sidebar) with all 18 Prism syntax tokens passing WCAG 2.1 AA (`fg/bg` `15.11:1`, min body `11.39:1`, min token `5.18:1`, `0.84` reading-column veil `11.80:1–15.14:1`).
- **Blackrock Twilight (`dark`):** deep obsidian palette (`#0E0D14` background, `#F1EBE2` foreground, `#F07B32` molten ember primary / `#140A04` text at `7.06:1`, `#CCA8FF` inline code, translucent `#191B26D4` card and `#0C0E14DC` sidebar) with all 18 Prism syntax tokens passing WCAG 2.1 AA (`fg/bg` `16.31:1`, min body `13.41:1`, min token `5.43:1`, `0.80` reading-column veil `14.78:1–16.05:1`).
- Six self-contained CSS-animated SVG wallpapers (`<= 512 KiB` each) built over `1600×900` (`quality=90`) WebP base stills with hotspot-aligned padded `sRGB` `feGaussianBlur` + `feMerge` optical bloom, continuous edge-to-edge Chat compositions, calibrated `preserveAspectRatio="none"` reading-column shields, zero JS/external URLs, and full `@media (prefers-reduced-motion: reduce)` support:
  - `assets/dawn-home.svg`, `assets/dawn-chat-backdrop.svg`, `assets/dawn-chat-column.svg`
  - `assets/twilight-home.svg`, `assets/twilight-chat-backdrop.svg`, `assets/twilight-chat-column.svg`
- Split-realm medallion icon (`assets/logo.svg`).
- Base cinema wallpaper previews (`docs/dawn-home-preview.png`, `docs/dawn-chat-preview.png`, `docs/twilight-home-preview.png`, `docs/twilight-chat-preview.png`).
- Marketplace-ready `plugin.json`, `README.md` with unofficial fan-theme disclaimer, MIT `LICENSE`, and `.gitignore`.
