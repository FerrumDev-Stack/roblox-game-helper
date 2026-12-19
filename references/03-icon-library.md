# 03 — Chunky icon library (mandatory for every button/menu)

## General export/import rules
- Glossy vector/3D style, vivid saturated colors, **thick black outline** (8–12 % of icon width).
- Transparent background, centered subject with 10% safety margin, silhouette readable at 48 px on mobile.
- Recommended export: PNG 512×512 (or 1024×1024 for big menu icons). Name them `icon-shop`, `icon-index`...
- In Studio: `ImageLabel`/`ImageButton` with `ScaleType = Fit`, `BackgroundTransparency = 1`.
  A UI `UIStroke` does not replace the image outline: the outline must be **in the asset**.
- Clean placeholder if the asset is not imported yet: theme-colored square + short bold white stroked text (e.g. `SHOP`) + `TODO_ICON` in code, then swap for the `ImageLabel` once imported. Never an emoji.

## Standard catalog to describe/integrate

| Menu / use | Logo to use | Dominant colors | Must-not-forget details |
|---|---|---|---|
| **Shop / Store** | 3/4 shopping cart overflowing with items | pink/red, light metal | visible wheels, colorful goods sticking out, glossy highlight |
| **Index / Collection / Codex** | thick open book, white pages, thick cover | violet/blue, cream pages | page edges, sparkle on the right page, bookmark |
| **Inventory** | round backpack or open treasure chest | brown/orange or blue | chest: gold coins spilling; backpack: front pocket + straps |
| **Pets / Animals** | paw print in a circle, or cute pet head | pink/orange, black outline | clearly separated pads, glossy highlight on the main pad |
| **Daily rewards** | calendar with check, or golden gift with red ribbon | gold, green, red | green check when ready; `!` badge if claimable |
| **Gift / Free Reward** | gift box with oversized bow | red/pink, gold ribbon | bow bigger than the box, "jumping" feel |
| **Stats / Power** | target with arrow in the center, or flexing biceps | blue/red, yellow lightning | arrow dead-center; biceps + yellow lightning beside it |
| **Rebirth / Evolution** | circular upward arrow, or hatching phoenix/egg | violet/gold | obvious upward motion |
| **Currency — cash** | fanned stack of green bills | vivid green, lighter center | white inner border on the bill |
| **Currency — coin** | tilted gold coin, star or "G" center | gold gradient | diagonal white shine, visible edge |
| **Robux** | tilted pierced gray hexagon | light gray | exact Roblox shape, do not redraw "approximately" |
| **Settings** | thick blue gear, center hole | electric blue | 8 chunky teeth, not a fine realistic gear |
| **Info / Help** | blue circle with bold white "i" | blue, white | very round dot on the "i" |
| **Quests** | rolled scroll + check, or starry exclamation | orange/brown | yellow/red `!` badge in the corner |
| **Leaderboard / Ranks** | 1-2-3 podium with star/trophy | gold, blue, orange | "1" higher than the others |
| **Codes** | ticket/label with stars | violet/pink | visible perforated area |
| **Achievements / Badges** | medal with red ribbon + gold star | gold/red | V ribbon under the medal |
| **Combat / Battlegrounds** | crossed swords or fist with lightning | red/orange, blue | star impact at the crossing center |
| **Obby / Course** | checkered flag on top of steps | green/white | rising steps, obvious flag |
| **Tycoon / Business** | shop building with a coin sign | green/brown | sign with a gold coin |
| **Social / Friends** | two avatars/silhouettes greeting | blue/pink | one raised hand |

## Badges (pills overhanging the button corner)
- Shape: rounded pill (`UICorner 0.5`), thick black border, bold white/yellow text with black stroke, slight rotation `-8°` to `+8°`.
- `FREE` (green), `NEW` (red), `LIMITED` (violet/gold), `!` (red, reward ready), `-50%` (orange), seconds/minutes counters for timers.
- Position: top-right corner of the button/card, `AnchorPoint (0.5, 0.5)` on the corner, `ZIndex` above.
- Never more than 1 "shouting" badge per card; the limited badge wins over promo badges.

## Rarity/currency icons in cards
Small currency icon (coin/cash/Robux) left of the price, never price text alone. Rarity = colored text pill
(Common gray, Uncommon green, Rare blue, Epic violet, Legendary gold, Mythic pink, Limited black/gold) — see `01-art-direction.md`.
