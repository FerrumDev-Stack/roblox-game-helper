# Example — Simulator / Clicker / Incremental

## Tree added
```
ServerScriptService ▸ Server ▸ Services ▸ SimulatorService (Script)
StarterPlayerScripts ▸ Client ▸ SimulatorUI (LocalScript, big button + eggs)
ReplicatedStorage ▸ RobloxGameHelper ▸ Remotes ▸ PrimaryAction, HatchEgg, Rebirth
```

## Systems
- **Main action**: `PrimaryAction` Remote → server: 0.15–0.3s per-player cooldown, gain = `basePower * upgrades * petMultiplier * gamepassMultiplier * rebirthMultiplier` **all re-read server-side**, `EconomyService:Add`. Documented anti-autoclicker per-second cap (no kick on suspicion, just the cap).
- **Zones**: server-validated zone teleports (level/requirements verified in the profile); farm enemies/items with server health if combat.
- **Eggs/Pets**: `HatchEgg` → cost debited server-side, server rarity-weighted roll, item credited + `collection[itemId] = true`, reply to client with the rolled item for the opening animation (the client never decides the result).
- **Rebirth**: main-currency cost, permanent bonus (`rebirthCount`) in the versioned profile, resets only non-permanent upgrades.
- **Upgrades**: shared read-only catalog (displayed prices), effects (multipliers) applied **server-side** from `data.upgrades`.

## UI
- Main action button **bottom-right** (mobile) or bottom-center, huge (≥ 88 px), chunky, floating `+N` feedback (Tween rises + fades).
- Left stats: currency, power/click, equipped pets (`3/3`), rebirths.
- Egg: opening window (cracking egg, rarity-colored reveal, confetti if Legendary+).

## Covered pitfalls
- Autoclicker: server cooldown + cap, bounded amounts.
- Huge numbers: `FormatNumber` display, balances capped at `MAX_CURRENCY`.
- Egg roll replay: single debit/price per `HatchEgg`, cooldown.

## Specific checklist
- [ ] Spam `PrimaryAction`: gains/sec capped at the server cap.
- [ ] Egg: insufficient balance → refusal, no pet; roll never repeated for the same payment.
- [ ] Rebirth: multiplier applied after reconnect.
