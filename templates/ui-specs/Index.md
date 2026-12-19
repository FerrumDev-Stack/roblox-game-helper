# UI Spec — Index / Collection / Codex

## Window
- Centered frame `Size (0.74, 0, 0.80, 0)`, ratio 1.5, light background, `UICorner 0.06`, black stroke 4.
- **Violet banner** `#7C4DFF`, 44 px open-book icon, `INDEX — COLLECTION` title, red square `X` on the right.

## Structure
- **Tabs** under the banner: `World` / `Limited` (or per zone). Active tab = full + gold underline, inactive = grayed.
- **Zone filters**: horizontal pills with completion `%` per zone.
- **Progress bar**: `12/30 — 40%` + green/gold bar; completion reward shown ("100% reward: ...").
- **Grid**: `UIGridLayout` 128×150 cells, padding 10, rarity-colored background (border + edge glow).
  - Unlocked: full-color icon, readable name + rarity.
  - Locked: **black** background/silhouette, icon `ImageTransparency 1`, name `???`, rarity `???` or grayed "TO DISCOVER".
- **Footer**: completion-reward button (active only at 100%) or "How to unlock?" help.

## Rules
- % and unlocks come from `DataUpdated` (server-computed `collectionCompletion`), never from the client.
- Store the item's real name in a card `Attribute` at creation time to restore it after unlocking (see `IndexUI.md`).
