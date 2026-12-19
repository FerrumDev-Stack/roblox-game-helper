# UI Spec — Shop / Store

## Window
- Centered frame `Size (0.72, 0, 0.78, 0)`, `UIAspectRatioConstraint 1.55`, light background `#F5F5FA`, `UICorner 0.06`, black `UIStroke` 4.
- **Pink/red title banner** `#FF5470`, 64 high, studs pattern background, 44 px cart icon left, `SHOP` title FredokaOne 28 white stroke 4, 48 px red square `X` button `#EB3B3B` on the right.
- Black backdrop `BackgroundTransparency 0.35` behind.

## Cards (vertical list, `ScrollingFrame` + `UIListLayout` padding 12)
- 118 px high card, white background, card `UICorner`, `UIStroke 3` = rarity border color (Limited = gold).
- Left: preview/icon 88×88. Center: FredokaOne 24 name `#1E1E28`, rarity MontserratExtraBold 16 in rarity color + light stroke.
- Right: **vivid green** buy button `#2ECC50` (bottom edge `#20A03C`), 170×54, FredokaOne 22 white stroke 2, text `PRICE + currency icon` or `ROBUX` + hexagon.
- Limited: `LIMITED` badge overhanging the top-right corner + stock/countdown line under the name.
- States: owned → grayed `OWNED/EQUIPPED` button + check; unbuyable → gray `LOCKED` + padlock.

## Footer (recommended)
Fixed bottom line in the window: Coins/Gems balance with icons + green "Buy Robux pack" button if the game has Developer Products.
