# Ragnarok Mobile Theme Plugin (`ragnarok-mobile`)

A paired Light & Dark theme inspired by **Ragnarok Mobile**, designed for high readability on both desktop and mobile viewports.

## Variants

### Prontera Day (Light)
- **Background:** `#FAF6EE` (warm frosted ivory)
- **Text:** `#1E2538` (rune ink, **14.15:1** contrast)
- **Primary:** `#2B6CE6` with `#FFFFFF` foreground (**4.78:1**, WCAG AA)
- **Borders:** `#E5B3425E` (gilded gold)
- **Links:** `#1D4ED8` (**6.22:1**, WCAG AA)
- **Wallpaper:** `assets/wallpapers/prontera-city-day.jpg` (Prontera city view with fountain plaza, castle spires & cherry blossoms; SVG fallback: `prontera-day.svg`).

### Geffen Night (Dark)
- **Background:** `#0F172A` (deep astral night)
- **Text:** `#F5F2EB` (starlight, **15.97:1** contrast)
- **Primary:** `#3B82F6` with `#FFFFFF` foreground (**3.68:1** UI/large text; hover/active `#2563EB` achieves **5.17:1** AA)
- **Borders:** `#E5B3424D` (warm gold)
- **Links:** `#93C5FD` (**9.90:1**, WCAG AA)
- **Wallpaper:** `assets/wallpapers/geffen-city-night.jpg` (Geffen city view with Geffen Tower, glowing arcane runes & starry crescent moon sky; SVG fallback: `geffen-night.svg`).

## Mobile & Readability Guarantees
- Center chat reading column is kept completely clear with a strong contrast veil (`#FAF6EE` / `#0F172A`).
- On narrow screens (`<= 640px`), `.rm-reading-column` applies a uniform opaque veil (`var(--content-veil)`) so edge motifs never interfere with text.
- All fallback SVG animations use pure inline CSS `@keyframes` with `@media (prefers-reduced-motion: reduce)` support.

## Files
```text
ragnarok-mobile/
├── plugin.json
├── theme.json
├── styles/
│   └── ragnarok-mobile.css
├── assets/
│   └── wallpapers/
│       ├── prontera-city-day.jpg
│       ├── geffen-city-night.jpg
│       ├── prontera-day.svg
│       └── geffen-night.svg
└── README.md
```
