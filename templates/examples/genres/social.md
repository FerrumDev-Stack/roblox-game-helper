# Example — Social / Hangout (houses, emotes, roles)

## Tree added
```
ServerScriptService ▸ Server ▸ Services ▸ SocialService (Script, teleports/emotes/houses)
StarterPlayerScripts ▸ Client ▸ SocialUI (LocalScript, emote wheel, portals, avatar)
ReplicatedStorage ▸ RobloxGameHelper ▸ Remotes ▸ TeleportToZone, PlayEmote, EnterHouse
```

## Systems
- **Zones/portals**: server-validated teleportation — the client sends a `zoneId` from a server allowlist; the server teleports the `HumanoidRootPart` to the zone position. No arbitrary position accepted.
- **Emotes**: animations played via `Animator` (client for self, replicated); server = bounded relay only (cooldown, allowlisted emoteId) to avoid mass-injected unlisted animations.
- **Houses**: per-player house instance/slot instantiated server-side, furniture bought via `EconomyService` (same shop validations), layout saved in the versioned profile (validated/bounded relative positions).
- **Cosmetics**: `ItemDatabase` catalog (`Category = "Cosmetic"`), server-verified equipping (possession).

## UI
- Lightened standard HUD: Shop (cosmetics), Inventory, Emotes (wheel), Settings. Clear center, native Roblox chat left visible.
- Emote wheel: circular grid or bottom row of chunky pills, big touch buttons.

## Covered pitfalls
- Arbitrary client teleport: rejected (allowlist zoneId + server destination).
- Modifying another player's house: server owner check on every placement/purchase.
- Emote spam: light server cooldown.

## Specific checklist
- [ ] `TeleportToZone` with an invented zoneId: refused, player stays put.
- [ ] Editing a neighbor's house: refused server-side.
- [ ] Entering/leaving a zone: no undue gain (no critical economy on teleports).
