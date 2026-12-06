# Typography

> Manrope in three roles — Heading (750), Label (650) and Description (500) — 20 text styles, each a single font token.

- Group: Foundations
- Lifecycle: wip
- Version: 3.3.1

## Recent changes

- **3.3.1** (2026-12-06) Test look now holds look B · Soft: The Test look now tries look B · Soft: Plus Jakarta Sans, rounder corners (cards 20), taller controls (44 / 52), a little more spacing (10 / 14), a softer lift, slower motion (180 / 280 ms), pill tabs and a soft Primary raise. No product changes. Foundations → Products shows a 🧪 Test frame and column next to the three products. build-tokens quotes a literal font family and adds a sans-serif fallback. 🧪 Test modes in 🅰️ Typography and 🌌 Number set to Soft (font, radius, spacing 08/12, control sizes, shadow y/blur). Tabs and Button raise are component properties, so the Figma Test frame keeps underline tabs.
- **3.3.0** (2026-12-06) Test look preset: A scratch “Test look” for trying a new style on any brand without touching the product files: docs Brand menu → Test → Test look. It keeps the brand’s colours and is identical to today’s look until you change it. data-style="test" (useTheme().setStyle('test'), <ProductScope style="test">): tokens from src/tokens/source/style/test.json, non-token choices from productStyles.test. Never a product; keep both equal to the L3 look when not testing. New “🧪 Test” mode in 🅰️ Typography and 🌌 Number (a copy of 🍋 Lemonn) and a 🧪 Test frame on the 🧬 Products page — try values there before putting them in a product mode.
- **3.2.0** (2026-12-05) Product modes in Figma: Figma "🅰️ Typography" and "🌌 Number" now have a mode per product — 🍋 Lemonn, CS PRO, 🐲 Kuber — all identical today. Set them with 🎨 Theme to see a frame as one product; changing a value in one mode restyles only that product. New variables: font-family-text (every text style’s font), border-width/hairline (every component border) and the elevation shadow sizes (bound in the elevation effect styles). Preview: Work in progress → 🧬 Products.
