# 10 — Test checklist (include, short, in every reply delivering code)

## Multiplayer
- [ ] Launch **Play Solo / multi-client**: both players see their own balances/inventories, not the neighbor's.
- [ ] Tycoon: each player on their own plot; Obby/RPG: independent checkpoints/XP per player.
- [ ] One player's action never credits/debits another.

## DataStore
- [ ] Studio: enable the DataStore API **or** test the documented local memory mode.
- [ ] Reconnect: progression restored (currencies, inventory, daily streak, collection).
- [ ] Clean reset: delete the `PlayerData_v1_<userId>` key (Studio → DataStore) → fresh profile, no errors.
- [ ] `BindToClose`: stop the server in-game → last save present on reconnect.
- [ ] Simulated failure (API cut in test): clean message/kick, **no** crushing blank save.

## Remote security
- [ ] Buy/claim click spam: single debit/credit, effective server cooldown.
- [ ] Invalid arguments from the test client (wrong type, nonexistent itemId, negative quantity): ignored, no crash, no gain.
- [ ] Purchase without balance / equip without possession / already-claimed daily: server refusal + UI feedback.
- [ ] Distance: fire buy/claim Remotes far from the shop/plot → refusal.

## UI / Mobile
- [ ] Device Emulator (small phone): Scale OK, readable texts, buttons ≥ 48 px, clear center.
- [ ] Open/close of every menu: pop tween, one menu at a time, `X` closes cleanly.
- [ ] Badges (`!`, `LIMITED`, `NEW`) visible and aligned; `CLAIM!` / `LOCKED` states correct.
- [ ] BillboardGuis: Name/Rarity/value readable at gameplay distance.

## Monetization (if applicable)
- [ ] GamePass: owned/not-owned state consistent after load.
- [ ] Simulated Developer Product: `ProcessReceipt` credits **once** even if replayed; receipt marked in the profile.
- [ ] Single-server Limited: stock decremented once per purchase, refusal beyond stock (clearly diagnosed to the player).

## Performance
- [ ] No endless UI loop running in the background while menus are closed.
- [ ] 5-minute autosave without a visible freeze (no save on every click).
- [ ] Bounded particles/BillboardGuis (MaxDistance, Rate).

> Presentation rule: in the final reply, copy only the points **relevant** to the delivered system, as a short checkable list.
