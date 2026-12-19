# UI Spec — Daily Rewards / Quests

## Daily window
- Centered frame `Size (0.70, 0, 0.72, 0)`, ratio 1.6, **gold banner** `#FFB020`, calendar/gift icon, `DAILY REWARDS` title.
- **7-day horizontal grid** centered: 130×170 cells, the **7th at 170×210 gold** with a **sunburst** background (slowly rotating rays) + big gift.
- Each cell: `DAY N` FredokaOne 20, reward (currency icon + formatted amount), state at the bottom.
- States: claimable day → **vivid green** softly pulsing `CLAIM!`; past day → green `✓`; future → gray `LOCKED` + small padlock.
- **Main button** bottom-center 280×60 chunky green `#2ECC50`: `CLAIM!` or, if already done, grayed inactive `COME BACK TOMORROW`.

## Quests (same pattern, green banner)
- Vertical quest cards: title, `3/10` progression + bar, reward, green `CLAIM!` button when done, otherwise grayed `IN PROGRESS n%`.
- `!` badge on the HUD Quests button when a quest is claimable.
- Progression and claim are server-validated (`ClaimQuest`, see `templates/server/CollectionQuestService.md`).
