# Example — RPG (levels, XP, quests, zones)

## Tree added
```
ServerScriptService ▸ Server ▸ Services ▸ RpgService (Script: XP, levels, PvE combat, drops)
StarterPlayerScripts ▸ Client ▸ RpgUI (LocalScript, XP bar, quests, inventory)
ReplicatedStorage ▸ RobloxGameHelper ▸ Remotes ▸ Attack, TalkQuestNpc
```

## Systems
- **Server XP/Level**: data-driven curve (`xpForLevel(n) = 100 * n^1.5` rounded, in `Config`), `data.level`, `data.xp` modified server-side only. Level-up: server computation, level reward credited once (guard `data.claimedLevels[n]`).
- **PvE combat**: `Attack` Remote = intent only; server verifies range (≤ 12 studs), weapon cooldown, living target, computes damage (weapon in `ItemDatabase`, gear from the profile), applies it to the server NPC/character, grants XP/drop to the killer.
- **Quests**: server definitions (`CollectionQuestService.md`), server-incremented progression (validated kill, server-collected pickup), idempotent `ClaimQuest`.
- **Zones**: server-validated portals/teleports gated by required level; per-zone enemies in `ItemDatabase`/`Config`.
- **Drops**: server weighted loot table, item credited to `inventory` + `collection`, inventory bounds verified.

## UI
- Thin XP bar bottom-center (does not hide the action), level + HP bottom-left.
- Compact active quests on the right (title + `n/target` + bar) — clamped so it never obstructs the center.
- RPG inventory = `InventoryUI.md` with item stats displayed.
- Level-up: temporary center pop (auto-dismisses, never blocks gameplay).

## Covered pitfalls
- Client-sent XP/damage: ignored.
- Attacking through walls/at range: server range + zone.
- Double quest/level claim: server `claimed` flags.

## Specific checklist
- [ ] Bursting `FireServer` attacks: server cooldown respected, consistent damage.
- [ ] Kill out of range: no damage, no XP.
- [ ] Replayed level-up: reward credited only once.
