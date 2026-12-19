# UI Spec — Inventory / Pets / Items

## Window
- Centered frame `Size (0.72, 0, 0.78, 0)`, ratio 1.55, **blue banner** `#2D9CFF`, backpack/chest icon (or paw for pets), `INVENTORY` title.
- Tabs if several categories: `Pets` / `Tools` / `Cosmetics` (pills, active = colored).

## Grid
- `UIGridLayout` 4 columns, 150×170 cells, padding 12.
- Card: white background, `UIStroke 3` rarity color, centered 80×80 top icon, FredokaOne 18 name, rarity as colored pill, stat/value in small Montserrat (`Power 120`, `+5/s`...).
- Bottom-of-card 120×36 button: chunky green `EQUIP`, or grayed `EQUIPPED` + check if equipped. Max slots shown in the header ("Equipped: 2/3").
- Empty: big clear center message ("No pets yet — hatch your first egg!") + button toward the Shop/eggs.

## Rules
- Content rebuilt on every `DataUpdated` from the server profile; `EquipItem` validated server-side (possession + slots).
- Sort by rarity descending then name, so the best items are visible first on mobile.
