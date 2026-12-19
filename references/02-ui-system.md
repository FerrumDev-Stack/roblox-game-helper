# 02 — UI system: HUD, windows, buttons, animations

## Principles
- **Clear screen center**: nothing important in the center, except temporary feedback (reward, level-up).
- **Responsive**: `UDim2.fromScale()` everywhere, `UIAspectRatioConstraint` on windows (1.6–2.0), `UISizeConstraint` min/max to avoid giant-on-PC and unreadable-on-mobile.
- **Open/close**: `TweenService` pop scale 0.85→1 (`Quad/Out` or `Back/Out`), optional dark backdrop (`BackgroundTransparency` 0.4), fast reverse close (0.12s). One menu open at a time (UIManager).
- **Hover/press**: hover +3% scale, pressed 0.92 + click sound. Mobile: no hover, press is enough.
- **Cleanup**: every client connection kept in a table, disconnected when the GUI closes/is destroyed.

## HUD side buttons (standard pattern)
- Square/rounded `Size ≈ 0.09 scale` (bounded by `UISizeConstraint` 56–84 px), semi-transparent dark background (`Color3 20,20,28`, `BackgroundTransparency 0.25`), thin gold/colored border (`UIStroke 2px` theme color).
- Centered chunky icon (70% of the button), badge overhanging the top-right corner (`AnchorPoint 0.5/0.5`, corner position), optional small text label under the icon (8–11 sp) if the screen allows.
- Columns: right = actions (Shop, Index, Daily, Inventory, Settings); bottom-left = stacked stats.

## Modal window (standard pattern, see templates/ui-specs/)
1. **Backdrop** full-screen black transparent 0.35, `ZIndex` below the window.
2. **Frame** centered, `UICorner 0.06`, black `UIStroke` 4px, light or dark background per game theme.
3. **Title banner** on top: menu color (Shop pink/red, Index violet/blue, Daily gold/green, Stats blue), **studs** pattern background (texture or row of studs), menu icon left (64 px), bold white title with black stroke, **square X button** right (red or dark corner, black stroke, bold white `X`).
4. **Content**: `ScrollingFrame` + `UIListLayout` (Padding 10–12) + `UIPadding`, grid cards or rows per menu.
5. **Footer** (optional): current currency, % progression + bar, main action button in green.

## Cards (Shop / Index / Inventory)
- Rarity-tinted background (border + glow), visual preview (ImageLabel/viewport/3D icon), bold name, rarity as colored pill, price/stat with currency icon, **vivid green** buy button (game currency) or Robux button (hexagonal Robux icon) by type.
- States: bought (check + "OWNED"/"EQUIPPED"), locked (padlock + price), limited (`LIMITED` banner + stock/countdown), locked Index = black silhouette + `???`.

## Feedback
- Currency gain: floating `+123` text with icon, rises and fades (Tween), from the button/collect point.
- `CLAIM!` in soft-blinking green on a ready Daily; gray `LOCKED` + padlock otherwise.
- Final Daily/Quest reward: **sunburst** background (slowly rotating rays or ray texture) + confetti/particles.
- Sounds: click, purchase (sweet chime), error (low), menu open — via client `SoundHelper`, IDs to replace.

## Reference code
`templates/shared/UITheme.md` (colors/fonts scale) · `templates/shared/UIHelpers.md`
(stroke, corner, pop tween, badge) · `templates/client/UIManager.md` (one menu at a time) ·
`templates/client/HUD.md` (side buttons + stats).
