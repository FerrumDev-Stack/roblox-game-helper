# Example — Collect-a-Pet / Collection

## Tree added
```
ServerScriptService ▸ Server ▸ Services ▸ PetService (Script: eggs, equipping, fusion)
StarterPlayerScripts ▸ Client ▸ PetsUI (LocalScript: pet inventory + equipping + Pet Index)
ReplicatedStorage ▸ RobloxGameHelper ▸ Remotes ▸ HatchEgg, EquipPet, FusePets
```

## Systems
- **Acquisition**: eggs (server rarity-weighted roll, cost debited before the roll), crafts, drops — always server-side. On acquisition: `inventory[itemId].count += 1`, `collection[itemId] = true`, dirty save.
- **Equipping**: `EquipPet` → server verifies possession, recomputes equipped pets (slot limit, e.g. 3, extensible by a profile-read GamePass), updates `equipped`, pushes `DataUpdated`. Bonus = sum of equipped pets' `Stat`, re-read server-side at every gain computation.
- **Fusion/evolution**: server data-driven recipes (e.g. 3× same pet + currency → higher-rarity pet); debit/consume then credit in the same sequence, cooldown.
- **Index**: `CollectionQuestService:Completion(data, world)` — % per world, World/Limited tabs, `???` silhouettes handled by `IndexUI.md`.
- **World display**: equipped pets follow the player (server models, BillboardGui Name/Rarity/`Power N`), created/destroyed server-side on equip/character change.

## UI
- Pet inventory: rarity-sorted grid (`InventoryUI.md`, paw icon, `EQUIP`/`EQUIPPED` button).
- Pet Index: tabs + % filters (`ui-specs/Index.md`), black `???` silhouette if missing.
- Egg: opening machine (shake, cracks, rarity-color reveal), `OPEN (price)` button + eggs-opened counter.

## Covered pitfalls
- Equipping without owning / beyond slots: server refusal.
- Client-decided egg roll: impossible, server-only result.
- Replayed fusion: atomic server consumption, single result per validated call.

## Specific checklist
- [ ] Equipping a nonexistent/unowned pet: refused.
- [ ] Equipping a 4th pet with 3 slots: refused (or GamePass slot read server-side).
- [ ] Opening an egg with no balance: no roll, no debit.
- [ ] Index: a freshly obtained pet flips from `???` to visible after `DataUpdated`.
