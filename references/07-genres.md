# 07 — Covered genres: key systems per genre

Same base for all (see `04-architecture.md`): DataManager + Economy + ItemDatabase + chunky UI.
What changes = the **genre module** server-side + its client controller. Detailed examples: `templates/examples/genres/`.

## Tycoon
- **Core**: plot per player, machine/building buy buttons on the plot (server-validated distance + balance), collector crediting every X sec, bounded passive income.
- **UI**: HUD currency + income/sec, machine shop, upgrade buttons on the plot (server-validated `ProximityPrompt` or Remote + distance).
- **Pitfalls**: passive credit computed client-side (forbidden), unclaimed/emptied plots on exit, double-buy of the same button (mark `owned` server-side before crediting).

## Simulator / Clicker / Incremental
- **Core**: main action validated server-side (click = Remote with short cooldown + server-re-read multipliers), farm/egg/pet zones, bounded exponential upgrades, rebirth/prestige with permanent bonus in the versioned profile.
- **UI**: big **clear** action button (center-bottom/right), left stats (currency, power, equipped pets), eggs with opening animation, pet Index.
- **Pitfalls**: autoclicker — server cooldown + per-second cap; numbers > 2^53: format display (`FormatNumber`) without storing approximate floats for critical purchases when possible.

## Obby (course)
- **Core**: server stages/checkpoints, teleport to the last validated checkpoint, optional timer, stage skip buyable (Robux or currency, idempotent).
- **UI**: HUD stage + timer on top, minimal side buttons (clear center), sober finish/victory screen.
- **Pitfalls**: trusting the stage sent by the client; client-only visual checkpoints.

## RPG (levels, XP, quests, zones)
- **Core**: server XP/level, data-driven XP curve, quests (kill/collect/talk) with server progression, zones unlocked by level, drops in the ItemDatabase.
- **UI**: thin XP bar bottom-center (does not block the view), compact quests on the right, stats bottom-left.
- **Pitfalls**: XP earned from the client; inventory without limit or itemId validation.

## Battlegrounds / Combat
- **Core**: server-validated health/dash/cooldowns, server-computed damage, server hitbox/zone, ranking (KOs) in leaderstats, server-managed respawn.
- **UI**: health + gauges at the bottom, **big mobile** skill buttons on the right, clear center.
- **Pitfalls**: client-sent damage/positions, no server cooldown between attacks.

## Social / Hangout
- **Core**: roles/emotes/houses without critical economy (or simple economy), teleports between zones, no heavy DataStore except house/cosmetic inventory.
- **UI**: accessible chat/skills, side buttons, emote wheel.
- **Pitfalls**: arbitrary client teleportation → validate the destination server-side per allowed zone.

## Mini-games / Hub (party)
- **Core**: **server** round state machine (lobby → game → results), server teleports between arenas, round rewards credited once per roundId.
- **UI**: clear lobby, countdown, results, central hub with mini-game portals.
- **Pitfalls**: round finished twice = double reward (`rewardedRounds[roundId]`).

## Collect-a-Pet / Collection
- **Core**: server-validated egg/craft/trade acquisition, collection = unlocked set (`collection[itemId]=true`), Index with % per world, server-limited equip slots, data-driven fusion/evolution.
- **UI**: Index (World/Limited tabs, % filters, `???` silhouettes), inventory pets by rarity, BillboardGui Name/Rarity/stat.
- **Pitfalls**: equipping more pets than slots; Index "unlocked" decided by the client.

## New / improvised genre
1. Reuse the base (DataManager/Economy/UITheme).
2. Add a `Services/<Genre>Service` server-side + a `Client/<Genre>UI` client-side.
3. Add the needed ItemDatabase/Config entries.
4. Keep: validated Remotes, clear screen center, chunky icons, test checklist.
