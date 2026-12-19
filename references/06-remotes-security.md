# 06 — Remote security & anti-exploit

The client is **always** suspect. Every server `OnServerEvent` must pass the 6 checks:

1. **Presence & loaded**: valid `player`, loaded profile (`DataManager:Get(player) ~= nil`).
2. **Types**: exact `typeof(arg) == "string"/"number"`; silently reject anything else (Studio-only debug log).
3. **Data existence**: `itemId` must exist in `ItemDatabase` (shared table **read-only**; effects stay server-side).
4. **Bounds**: integer quantities `>= 1` and `<= maxPerAction` (e.g. 999), price **re-read server-side** from the DB, never sent by the client.
5. **Per-player cooldown**: `os.clock()` + timestamp per (player, remote); e.g. purchase 0.25s, claim 0.5s, gameplay actions per game. Click-spam = free anti-duplication.
6. **Context**: distance to the shop/plot/npc (`(hrp.Position - target.Position).Magnitude <= 15`), game state (round running, not dead), real possession for equip/sell.

## Forbidden client patterns
- Sending a price, a balance, damage, a "validated" position, or a mini-game result as truth.
- `FireServer` loops without a client debounce (the server must still cooldown).
- Relying on a client `IntValue` to decide a purchase.

## Recommended patterns
- The server always replies with a confirmation event (`PurchaseResult` with `success`, `reason`); the client updates the UI **on that reply**, not on send.
- Server→client `DataUpdated`: send the **filtered public** profile (no `purchaseReceipts`, no economy secrets).
- Server logs: `warn` in Studio for invalid arguments, never auto-kick on a single error (mobile false positives), unless a documented repeated abuse pattern.
- Combat (Battlegrounds/RPG): server verifies range, attack cooldown, coarse zone/line, server-computed damage; the client sends only intent (`Attack`).
- Tycoon/Obby: checkpoints, collectors and platforms validated server-side (server re-reads `HumanoidRootPart`).

## Quick checklist before delivery
- [ ] Every RemoteEvent has: type-check + DB-check + bounds + cooldown + (if applicable) distance.
- [ ] No price/balance received from the client is ever used.
- [ ] `FireServer` spam tested from the test client (2nd Studio client): no gain/duplication.
- [ ] Invalid arguments (string instead of number, nonexistent item) ignored without crashing.
