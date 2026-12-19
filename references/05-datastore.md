# 05 — Secure DataStore (versioning, retry, anti-duplication)

Complete template: `templates/server/DataManager.md`. Rules to apply in **every** game shipped with saving.

## Data structure (versioned)
```lua
-- DataStore key: "PlayerData_v1_" .. userId   (change the suffix at each major migration)
{
  version = 1,
  currencies = { Coins = 0, Gems = 0 },
  inventory = {},            -- [itemId] = { count = 1, equipped = false }
  collection = {},           -- [itemId] = true (unlocked, for the Index)
  quests = { claimed = {}, progress = {} },
  daily = { streak = 0, lastClaimDay = "" },   -- "2026-12-19" in UTC
  stats = { playtimeSec = 0, totalEarned = 0 },
  purchaseReceipts = {},     -- [receiptId] = true  (anti double-credit for Robux)
  limitedStockTaken = {},    -- [itemId] = amount bought (anti stock overrun)
}
```

## Mandatory rules
1. **Single load**: `PlayerAdded` → load with retry (5 attempts, backoff 1s→2s→4s...) → on total failure,
   **kick with a clear message** (never hand out a blank profile that will overwrite the old one on save).
2. **`loaded` flag**: no business service touches an unloaded profile; no save if `loaded == false`.
3. **Saving**: `PlayerRemoving` + autosave every ~5 min (only if `dirty`) + `BindToClose` (loop over all loaded players).
4. **Session locking / careful autosave**: in production, use `UpdateAsync` with version comparison when two servers can touch the same player (cross-server teleports). For a single-server game, `SetAsync` with retry is enough — say so explicitly.
5. **Anti-duplication**: purchases/consumptions happen **on the server**, in one verified sequence:
   read balance → verify price → debit → credit item → mark dirty → confirm to client. Never two `RemoteEvent`s modifying the same balance without a per-player lock (a `busy[player]` table or a short synchronous sequence).
6. **Robux receipts**: `ProcessReceipt` must be idempotent — if `purchaseReceipts[receiptId]` exists, reply `PurchaseGranted` without re-crediting.
7. **Migration**: `if data.version < CURRENT then migrate field by field, data.version = CURRENT end` — never delete a field without migration.
8. **Studio**: DataStore API enabled or not, provide the local test mode (`pcall` + in-memory profile when the API is disabled) to test without crushing real data. Never ship a silent fallback in production.

## Test reset (to document in the reply)
Studio Development tab → DataStore → delete the `PlayerData_v1_<userId>` key, or a server-only admin button.
Never a client-accessible "reset" Remote in production.

## Frequent mistakes to avoid
- Saving a default profile after a load failure (= player data loss).
- Creating `leaderstats` before loading, then overwriting/updating it from the client.
- Unbounded float amounts: validate integers, min/max bounds, anti-overflow caps (see `06-remotes-security.md`).
