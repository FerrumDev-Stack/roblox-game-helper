# 01 — Art direction: Low-Poly Studs & Cartoon Chunky

## 3D / World
- **Style**: low-poly blocky/voxel, brick-like. Floors and platforms with **studs** texture, sharp-edged blocks, oversized props readable from a distance.
- **Ultra-saturated palette**: candy greens, golden yellows, violets, electric blues, pinks, vivid reds. Avoid gray/desaturated except Index "???" silhouettes. Palette reference: `templates/shared/UITheme.md`.
- **Lighting**: `Lighting.Technology = ShadowMap`, daytime `ClockTime` (14–16h), soft shadows, distant light fog (`FogStart` ~400, `FogEnd` ~1200 depending on map size), slightly raised saturation via a light `ColorCorrectionEffect` (Saturation 0.15–0.3, Contrast 0.05) — test mobile readability.
- **Readability before realism**: a phone player must tell floor, obstacles, collectibles and enemies apart in one second. Collectibles = outlines/glow + particles, never micro-details.
- **Performance**: few complex meshes, `CanCollide` only where needed, decorative non-colliding pieces with `CanQuery=false` if decorative, grouped into thematic `Model`s per zone.

## Rarities (reference colors, used everywhere: cards, BillboardGuis, Index)
| Rarity | Color | Hex |
|---|---|---|
| Common | light gray | `#B8BDC4` |
| Uncommon | green | `#3DD65C` |
| Rare | blue | `#3A9BFF` |
| Epic | violet | `#A44DFF` |
| Legendary | gold/orange | `#FFB52E` |
| Mythic | vivid pink/red | `#FF3D6E` |
| Limited / Secret | rainbow or black+gold | `#111111` bordered `#FFD94D` |

## UI / Typography
- **Fonts**: `FredokaOne` (titles, buttons), `GothamBlack` / `MontserratExtraBold` (stats, prices).
- **Outlines**: black `UIStroke` `Thickness 2–4` (by text size), `ApplyStrokeMode = Contextual` on Frames, `TextStrokeTransparency` only as a fallback.
- **Corners**: `UICorner` 0.08–0.2 on buttons/cards, 0.5 on round badges/pills.
- **Chunky 3D buttons**: vivid background + darker bottom edge (inner Frame or vertical `UIGradient`), black stroke, icon on the left, centered text, price with currency icon.
- **Shadows**: offset semi-transparent outer frame (4–8 px) or `UIStroke` + dark background. No soft web-style blur shadows.

## BillboardGui (world objects/pets/players)
- `Size = UDim2.fromOffset(180, 80)` approx., `StudsOffset` to float above the head/top of the object.
- Max 3 lines: **Name** (white bold, black stroke) · **Rarity** (rarity color) · **value/stat** (small, yellow/white).
- Always `AlwaysOnTop = false` except important quests; reasonable `MaxDistance` (~80 studs) for perf and readability.
