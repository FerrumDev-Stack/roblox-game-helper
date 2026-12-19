# Example — Mini-games / Hub (party, rounds)

## Tree added
```
ServerScriptService ▸ Server ▸ Services ▸ MinigameService (Script: lobby/game/results state machine)
StarterPlayerScripts ▸ Client ▸ MinigameUI (LocalScript: lobby, countdown, results)
ReplicatedStorage ▸ RobloxGameHelper ▸ Remotes ▸ VoteMinigame, JoinMinigame
```

## Systems
- **Server state machine** (`Lobby → Countdown → Playing → Results → Lobby`): no client changes the state; hub↔arena teleports are server-side; each mini-game = a server module with `Start(players)`, `OnPlayerAction(player, ...)`, `End()` returning the winners.
- **RoundId**: every game has a server incrementing id; rewards credited once per (`roundId`, player) via `data.rewardedRounds[roundId]` — anti double-credit if `End()` replays or a Remote spams.
- **Vote**: counted server-side (1 vote per player per round, changeable before voting ends), server winner announced to all.
- **Win/lose**: eliminations and victories detected server-side (server positions/zones or validated mini-game events).

## UI
- Hub: mini-game portals/panels (BillboardGui name + player count), big `Play` button bottom-right.
- During a round: minimal mini-game HUD (thin top-center timer, compact top-left objective), clear center.
- Results: chunky `Victory!` panel / ranking, back-to-hub button.

## Covered pitfalls
- Replayed game end = double reward: blocked by `rewardedRounds`.
- Multiple voting: 1 per player, server-side.
- Client teleport into the arena outside a round: server refuses outside `Playing`/`Lobby` as appropriate.

## Specific checklist
- [ ] Re-running `End()`/spamming the reward claim: single credit per roundId.
- [ ] Second client voting 10 times: only 1 vote counted.
- [ ] Round ending while a player disconnects: no crash, remaining players rewarded fine.
