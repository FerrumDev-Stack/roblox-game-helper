# Example — Battlegrounds / Combat

## Tree added
```
ServerScriptService ▸ Server ▸ Services ▸ CombatService (Script)
StarterPlayerScripts ▸ Client ▸ CombatUI (LocalScript: health, skills, dash)
ReplicatedStorage ▸ RobloxGameHelper ▸ Remotes ▸ Attack, Dash, CastSkill
```

## Systems
- **Attack**: client sends intent (+ directional target). Server: verifies player alive, per-skill cooldown (`os.clock()` server per player/skill), range (melee ≤ 10, projectile per skill), coarse arc (±60° of server facing), computes server-side damage from the skill config (base + profile gear), applies via server `Humanoid:TakeDamage` or a server health table if the game has its own health.
- **Dash**: `Velocity` applied **server-side** (or validated), server cooldown, no client teleport accepted.
- **KO/leaderstats**: `KOs`/`Victories` counters updated server-side on death (credit the KO to the last server-side attacker within a 5s window); server-managed respawn (timer, free spawn point).
- **Data-driven balance**: all skills in a server table `SKILLS = { [id] = { damage, cooldown, range, } }`; the client only receives display data (public icons/names if needed).

## UI
- Bottom: health + thin energy gauges. Right: **big touch skill buttons** (≥ 64 px, chunky sword/lightning/fist icons) with radial/text cooldown overlay, price badge if a skill is shop-buyable.
- Clear center: no intrusive crosshair except dedicated FPS; brief hitmarker/feedback only.
- KO leaderboard in `leaderstats` + end-of-round podium if rounds.

## Covered pitfalls
- Client damage/positions ignored; server range and cooldowns.
- Attack spam: per-skill server cooldowns.
- Double kill-feed/KO: unique server attribution per death.

## Specific checklist
- [ ] Looping `FireServer("Attack")`: cadence limited to the server cooldown.
- [ ] Attacking a player 50 studs away: no damage.
- [ ] Dash before cooldown expiry: silently refused.
