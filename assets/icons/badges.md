# badges — Corner-overhanging pills (FREE / NEW / LIMITED / !)

These badges are built **in the UI** (`UIHelpers.MakeBadge`), not as images. This sheet fixes their visual specs.

## Common spec
- Rounded pill (`UICorner 0.5`), 2 px black `UIStroke`, bold FredokaOne white text (or yellow on dark) with 2 px black stroke, `Rotation -8°`, `AnchorPoint (0.5, 0.5)` planted on the button/card top-right corner, `ZIndex` above the card.
- Auto size: 26 px high, width by text (`#text × 11 + 16` in `UIHelpers`).

## Variants

| Badge | Background | Text | Priority use |
|---|---|---|---|
| `FREE` | green `#2ECC50` | white | free reward, extra daily gift |
| `NEW` | red `#EB3B3B` | white | shop item/new arrival, new tab |
| `LIMITED` | violet `#7C4DFF`, gold border if possible | white/yellow | limited editions, stock/countdown beside it |
| `!` | red `#EB3B3B`, round shape | big white | reward/quest ready to claim (Daily, Quests) |
| `-50%` | orange `#FF8A1E` | white | temporary promotions |

## Rules
- Max 1 "shouting" badge per card/button. Priority: `LIMITED` > `!` > `NEW` > promo > `FREE` (unless the offer is inherently free).
- The Daily `!` badge hides as soon as today's reward is claimed (see client `HUD.md`).
- Never hide the main price/info under the badge: place it **overhanging**, higher `ZIndex` but outside the text zone.
