# Example — Obby (course, stages, checkpoints)

## Tree added
```
ServerScriptService ▸ Server ▸ Services ▸ ObbyService (Script)
StarterPlayerScripts ▸ Client ▸ ObbyUI (LocalScript, stage/timer HUD)
Workspace ▸ Obby ▸ Stage1..StageN (Part + Checkpoint SpawnLocation per stage)
ReplicatedStorage ▸ RobloxGameHelper ▸ Remotes ▸ SkipStage, RestartStage
```

## Systems
- **Server checkpoints**: each stage `SpawnLocation` has a **server**-connected `Touched`; on touch, if the player is at the expected stage (`data.obbyStage == stageIndex - 1`), advance `data.obbyStage`, mark dirty, push `DataUpdated`. The client never sends its stage.
- **Respawn**: respawn on the current stage's `SpawnLocation` (disable lobby auto-spawn per design); server teleport to the checkpoint on restart.
- **Timer** (optional): start/finish measured **server-side** (`os.clock()` server at the first checkpoint and at the finish), time stored only if it beats the profile record.
- **Stage skip**: Robux (Developer Product) or currency purchase → `ProcessReceipt`/server debit, `data.obbyStage += 1` once per purchase (idempotency per receipt / debited balance).

## UI
- Minimal HUD: small stage top-center (`Stage 12/50`), timer beside it if enabled. Clear center.
- Reduced side buttons: Restart (arrow), Skip (lightning, price badge), Shop/Settings.
- Sober victory screen + light confetti; "Play again" button that server-resets the stage.

## Covered pitfalls
- Stage-jumping via client teleport: ignored, only the server advances the stage.
- Client-only `Touched` forbidden: everything server-side.
- Lobby respawn losing progression: checkpoint read from the profile on load.

## Specific checklist
- [ ] Touching a far checkpoint by skipping steps: stage unchanged.
- [ ] Die then respawn: back to the last validated stage.
- [ ] Skip bought twice in a row: two stages advanced, two debits (no replay of the same receipt).
