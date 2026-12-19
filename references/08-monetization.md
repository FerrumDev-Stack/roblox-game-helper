# 08 — Monetization (Robux, GamePasses, Developer Products, Limiteds)

Template: `templates/server/MonetizationService.md`. Principles: everything goes through server-side `MarketplaceService`.

## The 3 tools, when to use them
| Tool | Typical use | Server API |
|---|---|---|
| **GamePass** (one-time, permanent) | VIP, 2x gains, extra inventory slot | `UserOwnsGamePassAsync(userId, gamePassId)` on load + `PromptGamePassPurchase(player, id)` |
| **Developer Product** (consumable) | currency pack, skip, premium egg | `MarketplaceService.ProcessReceipt` (server callback, idempotent) + `PromptProductPurchase` |
| **Catalog / UGC items** | cosmetics | prices managed by Roblox, not our DataStore |

## Mandatory rules
1. **Idempotent `ProcessReceipt`**: check `receiptInfo.PurchaseId` in `data.purchaseReceipts` before any credit; if already processed, return `Enum.ProductPurchaseDecision.PurchaseGranted` without re-crediting. If the profile is not loaded, return `NotProcessedYet` (Roblox will retry) — never lose a paid purchase.
2. **Credit in the same logical transaction**: grant the item/currency **and** mark the receipt, then save; on save failure, the already-marked receipt prevents double-credit but we retry the save (DataManager retry).
3. **GamePass**: on join, read owned passes (`UserOwnsGamePassAsync` in `pcall`, retry) and store them in the profile (e.g. `gamepasses = { VIP = true }`); economy multipliers read **that** server data, never a new API call per click.
4. **Displayed prices**: read from `Config`/`ItemDatabase` (public, OK for display); the price **debited** for in-game-currency products is always re-read server-side.
5. **In-game Limiteds** (global stock) need cross-server coordination (global DataStore `UpdateAsync` on the counter). For a single-server prototype: in-memory counter + per-player `limitedStockTaken` marking. Say so explicitly in the reply; never claim global stock without implementing it.
6. **Prompts**: client-side `PromptProductPurchase`/`PromptGamePassPurchase` via `MarketplaceService`; the client only triggers, the server decides the result (`ProcessReceipt`, `PromptGamePassPurchaseFinished` as a UI signal only).

## Anti-abuse for money
- Developer Product amounts: server table `PRODUCTS = { [productId] = { currency = "Gems", amount = 500 } }`.
- Never a client "buy pack" Remote that credits: only `ProcessReceipt` credits.
- In-game-currency purchases go through `EconomyService:Spend` (verified balance, debit, reason log).

## Monetization UI (chunky art direction)
- Robux button: hexagonal Robux icon + price, gold/green background per pack.
- `LIMITED` violet/gold banner with remaining stock or countdown; `NEW` badge on new arrivals.
- GamePass: dedicated Shop card, "OWNED" state once bought (read from `DataUpdated`).
