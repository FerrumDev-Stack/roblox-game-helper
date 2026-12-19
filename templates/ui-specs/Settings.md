# UI Spec — Settings / Info / Stats

## Settings window
- **Steel-blue/gray-blue banner**, 44 px blue gear icon, `SETTINGS` title, `X` square on the right. Same window pattern as Shop/Index.
- Setting rows: FredokaOne 20 label left, control right:
  - Music / Sounds / Effects: chunky toggles green (ON) / gray (OFF), 64×32, `UICorner 0.5`, white black-bordered thumb.
  - Graphics quality: 3 pills `LOW / MEDIUM / HIGH`.
  - Friend/premium notifications (if the game uses them).
- Footer: `Save: OK ✓` info button (read-only) + red `Reset my data`, 2-step confirmation ("Sure?" → "Yes, erase"), server-validated only — never a free production "reset" Remote without server confirmation + logging.

## Info / Stats window
- Blue banner, round "i" icon, `INFO` title.
- Player stats as compact lines: Playtime, Total earned, Quests finished, Collection %, Rebirths. Values fed by `leaderstats`/`DataUpdated`, never computed client-side.
- Short help text: how to play in 3–5 lines maximum, adapted to the genre.

## Common rules
- Local preferences (volume, quality) client-side via a simple variable / Roblox's reserved client DataStore — never mix them into the server economy profile.
- `X` button always top-right, same size/position in every window (player muscle memory).
