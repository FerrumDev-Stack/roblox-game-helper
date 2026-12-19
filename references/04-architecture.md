# 04 — Luau tech architecture (Explorer, bootstrap, separation)

## Reference Explorer tree (adapt per genre, always announce first)

```
ServerScriptService
└── Server                         (Folder)
    ├── Main                       (Script)        bootstrap: creates Remotes, loads services
    └── Services                   (Folder)
        ├── DataManager            (ModuleScript)
        ├── EconomyService         (ModuleScript)
        ├── ShopService            (Script)
        ├── QuestService           (Script)
        ├── DailyRewardService     (Script)
        ├── CollectionService      (Script)
        └── MonetizationService    (Script)

ReplicatedStorage
└── RobloxGameHelper               (Folder)
    ├── Shared                     (Folder)
    │   ├── Config                 (ModuleScript)
    │   ├── ItemDatabase           (ModuleScript)
    │   ├── RarityConfig           (ModuleScript)
    │   ├── UITheme                (ModuleScript)
    │   ├── FormatNumber           (ModuleScript)
    │   └── UIHelpers              (ModuleScript, client usage)
    └── Remotes                    (Folder, populated by Main at startup)
        ├── BuyItem                (RemoteEvent)   client -> server
        ├── EquipItem              (RemoteEvent)
        ├── ClaimDaily             (RemoteEvent)
        ├── ClaimQuest             (RemoteEvent)
        ├── DataUpdated            (RemoteEvent)   server -> client (profile)
        ├── OpenMenu               (RemoteEvent)   optional
        └── PurchaseResult         (RemoteEvent)   server -> client

StarterPlayer
└── StarterPlayerScripts
    └── Client                     (Folder)
        ├── UIManager              (LocalScript / ModuleScript)
        ├── HUD                    (LocalScript)
        ├── ShopUI                 (LocalScript)
        ├── IndexUI                (LocalScript)
        ├── DailyRewardUI          (LocalScript)
        └── InventoryUI            (LocalScript)

StarterGui
└── (prefabricated ScreenGuis OR built by code in the LocalScripts)
Workspace
├── Map                            (low-poly studs 3D models)
├── Zones / Plots (tycoon)         (per genre)
└── Spawns                         (SpawnLocation)
```

## Separation rules
- `ServerScriptService`: everything touching economy, DataStore, purchases, progression, validated combat.
  No client `require`, no display.
- `ReplicatedStorage/Shared`: **public** data only (catalog, displayed prices, rarity configs, UI theme).
  **Never** a secret, a "real" Robux price validated only client-side, or purchase logic.
- `StarterPlayerScripts/Client`: display, tweens, sounds, requests sent to the server. The client never computes a trustworthy balance.
- **Remotes are created by the server** at startup (`Main`): an exploiter cannot predefine or hijack the folder; check `remote:IsA("RemoteEvent")` before `OnServerEvent`.
- Recommended service pattern: one server Script per service exposing its functions via a server-internal `BindableEvent` or a **server-only** shared module. Avoid `getgenv`/globals.

## Bootstrap
`templates/server/Main.md`: creates `ReplicatedStorage/RobloxGameHelper/Remotes`, waits for services,
connects `PlayerAdded`/`PlayerRemoving`, loads the profile via `DataManager`, pushes `DataUpdated`, periodic autosave, `BindToClose`.
Load order to respect: Config → ItemDatabase → DataManager → Economy → business services → UI push.

## Naming
- `.server.luau` files → server Script; `.client.luau` → LocalScript; `.luau` (module) → ModuleScript.
  Here, every skill deliverable is a **`.md`** containing the Luau in a ` ```lua ` block with the exact destination in the title.
- Remotes in `PascalCase`, verb + object: `BuyItem`, `ClaimDailyReward`, `EquipPet`.
