# Config — shared game data

**Studio destination**: `ReplicatedStorage ▸ RobloxGameHelper ▸ Shared ▸ Config` (ModuleScript)

```lua
--!strict
-- Config.luau — PUBLIC constants (display). No secrets here.
local Config = {}

Config.DATASTORE_VERSION = 1
Config.DATASTORE_KEY_PREFIX = "PlayerData_v1_"
Config.DATASTORE_RETRIES = 5
Config.AUTOSAVE_INTERVAL = 300 -- seconds

Config.STARTING_CURRENCIES = {
	Coins = 100,
	Gems = 0,
}

-- Anti-overflow / anti-abuse caps (read server-side to validate)
Config.MAX_CURRENCY = 999_999_999
Config.MAX_BUY_QTY_PER_ACTION = 99

-- Daily rewards: day 1..7 index (loops), rewards in game currency
Config.DAILY_REWARDS = {
	{ Coins = 100 },
	{ Coins = 250, Gems = 5 },
	{ Coins = 500 },
	{ Gems = 25 },
	{ Coins = 1500 },
	{ Gems = 75 },
	{ Coins = 5000, Gems = 150 }, -- day 7 highlighted (sunburst)
}

-- Server cooldowns (seconds)
Config.COOLDOWNS = {
	BuyItem = 0.25,
	ClaimDaily = 0.5,
	EquipItem = 0.2,
	ClaimQuest = 0.5,
}

Config.SHOP_INTERACT_DISTANCE = 20 -- studs

return Config
```

**To replace**: starting currencies, daily rewards, cooldowns per genre.
