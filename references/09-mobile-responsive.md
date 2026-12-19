# 09 — Mobile, responsive & UI performance

## Layout rules
- **`UDim2.fromScale()`** (0→1) for all main positions/sizes; reserve `Offset` for paddings, strokes and bounded sizes.
- **`UIAspectRatioConstraint`** on every window/important cards (e.g. 1.7 for a wide window, 1.0 for a square button).
- **`UISizeConstraint`**: `MinSize`/`MaxSize` (px) on HUD buttons (56–88 px) and windows to avoid tiny-on-phone and giant-on-4K-PC.
- Test with Studio's **Device Emulator**: small portrait phone, tablet, PC. If text wraps on mobile, shorten the text or enlarge the frame — never go below ~10 sp readable.

## Safe zones & touch targets
- Touch buttons ≥ 48 px effective on mobile; combat/simulator HUD buttons ≥ 64 px.
- Nothing essential under the right thumb-bottom... except the main action buttons (that is where players expect them, big).
- Clear screen center: no permanent HUD in the center, no popups during action except rewards.
- Account for notch/nav bar: `UIPadding` margins 12–20 px on the edges.

## Typography on mobile
- FredokaOne for titles/buttons, MontserratExtraBold/GothamBlack for numbers.
- `TextScaled = true` + `UITextSizeConstraint` (Min/MaxTextSize) rather than a guessed fixed size.
- `UIStroke` thickness relative to size: 2 px small text, 3–4 px titles/buttons.

## Tweens & client perf
- Tween school: `TweenInfo.new(0.18, Enum.EasingStyle.Quad, Enum.EasingDirection.Out)` opening, 0.12s closing.
- Avoid recreating dozens of `ScrollingFrame` children on every open: card pool or build-once + data refresh.
- Disconnect `RenderStepped`/loops when the menu is closed; sounds via a single short pool.
- Particles: minimal `Rate` on mobile, no mass `BillboardGui` without `MaxDistance`.

## Mobile checklist (include in every UI delivery)
- [ ] Device Emulator small screen: no truncated text, buttons ≥ 48 px.
- [ ] Portrait/landscape rotation per supported genre.
- [ ] Clear center, readable side stats.
- [ ] One window open at a time, `X` button thumb-reachable.
