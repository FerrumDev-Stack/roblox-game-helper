# assets/icons - chunky icon specs to import into Roblox

> This skill ships **`.md` files only**. The images themselves must be created/imported
> (image generator, icon kit, or drawing), uploaded to Studio (Creator Dashboard → Decals/Images),
> and their `rbxassetid://` pasted into `ItemDatabase` / client controllers in place of `REPLACE_ME_…`.

## Common export format
- Transparent-background PNG, 512×512 (1024×1024 for featured menu icons).
- Centered subject, 10% margin, thick black outline ≈ 8–12% of width, glossy (light highlight top-left), vivid saturated colors.
- Readability test: shrink to 48 px and 32 px — the silhouette must stay identifiable (< 1s on mobile).

## Assets to produce (detailed spec files in this folder for the main ones)

| Icon asset | Subject | Dominant colors | Matching window banner |
|---|---|---|---|
| `icon-shop` | overflowing shop cart | pink/red, light metal | pink Shop banner |
| `icon-index` | open violet/blue book | violet, cream pages, sparkle | violet Index banner |
| `icon-inventory` | backpack or overflowing chest | orange/brown or blue | blue Inventory banner |
| `icon-pets` | paw in a circle | pink/orange | pets / pet inventory |
| `icon-daily` | calendar-check or golden gift | gold, green, red ribbon | gold Daily banner |
| `icon-gift` | gift with oversized bow | red/pink, gold ribbon | free gifts, events |
| `icon-stats` | target+arrow or biceps+lightning | blue/red, yellow lightning | blue Stats banner |
| `icon-rebirth` | circular upward arrow / phoenix | violet/gold | prestige/reincarnation |
| `icon-coins` | fanned green cash stack | vivid green | main currency |
| `icon-gems` | cut gem | blue/violet | premium currency |
| `icon-robux` | tilted Robux hexagon | light gray | Robux purchases |
| `icon-settings` | thick blue 8-tooth gear | electric blue | Settings banner |
| `icon-info` | blue circle, white "i" | blue/white | Info banner |
| `icon-quest` | scroll + check | orange/brown | green Quest banner |
| `icon-leaderboard` | 1-2-3 podium + gold trophy | gold/blue/orange | leaderboards |
| `icon-codes` | perforated ticket + stars | violet/pink | Codes window |
| `icon-medal` | red-ribbon medal + gold star | gold/red | achievements/trophies |
| `icon-sword` | crossed swords + star impact | red/orange, blue | combat/battlegrounds |
| `icon-obby-flag` | checkered flag on steps | green/white | obby/course |
| `icon-tycoon` | shop with coin sign | green/brown | tycoon/business |
| `badge-free` | `FREE` pill | green | card badges |
| `badge-new` | `NEW` pill | red | new arrivals |
| `badge-limited` | `LIMITED` pill | violet, gold border | limited editions |
| `badge-alert` | `!` pill | red | ready reward |
| `sunburst` | golden rays (rotating placeholder, see DailyRewardUI) | translucent gold | final-reward background |

## Sample prompt for an image generator (Shop example)
> App icon, chunky cartoon shopping cart overflowing with colorful toy items, glossy 3D vector style,
> thick black outline, vibrant pink and red, white highlight top-left, transparent background, centered,
> readable at 48px, no text.

Same pattern for the others: subject + chunky style + black outline + colors + transparent background + no text.
