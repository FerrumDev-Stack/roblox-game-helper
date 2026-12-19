# UI Spec — in-game HUD (clear center)

## Layout
- **Right column** (buttons): `AnchorPoint (1, 0.5)`, `Position (1, -16, 0.5, 0)`, 76×76 px buttons (`UISizeConstraint` 56–92), vertical `UIListLayout`, padding 12.
  - Background `RGB(20,20,28)` + `BackgroundTransparency 0.25`, `UICorner 0.18`, `UIStroke 2px` gold `#FFCD3C`.
  - Centered icon `ScaleType Fit`, ~70% of the button. Badge overhanging the top-right corner, `Rotation -8`.
- **Bottom-left stats**: `AnchorPoint (0, 1)`, `Position (0, 16, 1, -16)`, 200×84 frame, same background/gold border, 2 lines (Coins gold + coin icon, Gems + gem icon) in `GothamBlack 24`, black stroke 2.
- **Center**: nothing permanent. Round bonus/timer only if the genre requires it, thin top-center.

## Button order (right, top → bottom)
1. Shop (pink cart) — `LIMITED` or `NEW` badge
2. Index (violet book) — optional `% or !` badge
3. Daily (golden gift) — red `!` badge if claimable
4. Inventory/Pets (paw/chest) — `NEW` badge if new item
5. Settings (blue gear)
6. Info (round "i") — optional, often in a window title rather than the HUD

## Rules
- All amounts via `FormatNumber` (K/M/B), fed by server `DataUpdated`.
- Pressed 0.92, hover +3% (`UIHelpers.BindHover/PlayPress`), click sound (`SoundHelper`).
- Mobile: `UISizeConstraint` 56 px min columns; nothing essential glued to extreme corners (notch).
