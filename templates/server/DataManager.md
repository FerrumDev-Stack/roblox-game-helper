# DataManager — versioned DataStore, retry, anti-overwrite

**Studio destination**: `ServerScriptService ▸ Server ▸ Services ▸ DataManager` (**ModuleScript** — `require()` needs a ModuleScript; keep exactly this code)

Tree:

```
ServerScriptService ▸ Server ▸ Services ▸ DataManager (ModuleScript)
ReplicatedStorage ▸ RobloxGameHelper ▸ Shared ▸ Config (ModuleScript)
```

```lua
--!strict
-- DataManager.luau (ModuleScript) — SERVER PROFILE ONLY. Never sent raw to the client (filter via EconomyService:PublicProfile).
local DataStoreService = game:GetService("DataStoreService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local Shared = ReplicatedStorage:WaitForChild("RobloxGameHelper"):WaitForChild("Shared")
local Config = require(Shared:WaitForChild("Config"))

local DataManager = {}

local store -- nil in Studio if the DataStore API is disabled (local memory mode)
local okStore, result = pcall(function()
	return DataStoreService:GetDataStore("PlayerData")
end)
if okStore then
	store = result
else
	warn("[DataManager] DataStore unavailable, local memory mode (Studio without API): " .. tostring(result))
end

local profiles: { [Player]: any } = {}
local dirty: { [Player]: boolean } = {}

local function defaultProfile(): any
	return {
		version = Config.DATASTORE_VERSION,
		currencies = { Coins = Config.STARTING_CURRENCIES.Coins, Gems = Config.STARTING_CURRENCIES.Gems },
		inventory = {},        -- [itemId] = { count, equipped }
		collection = {},       -- [itemId] = true
		quests = { claimed = {}, progress = {} },
		daily = { streak = 0, lastClaimDay = "" },
		stats = { playtimeSec = 0, totalEarned = 0 },
		purchaseReceipts = {}, -- [receiptId] = true
		limitedStockTaken = {},-- [itemId] = amount
		gamepasses = {},       -- [passName] = true
	}
end

local function migrate(data: any): any
	if typeof(data) ~= "table" then return defaultProfile() end
	if (data.version or 0) < 1 then
		data.currencies = data.currencies or { Coins = 100, Gems = 0 }
		data.inventory = data.inventory or {}
		data.collection = data.collection or {}
		data.quests = data.quests or { claimed = {}, progress = {} }
		data.daily = data.daily or { streak = 0, lastClaimDay = "" }
		data.stats = data.stats or { playtimeSec = 0, totalEarned = 0 }
		data.purchaseReceipts = data.purchaseReceipts or {}
		data.limitedStockTaken = data.limitedStockTaken or {}
		data.gamepasses = data.gamepasses or {}
		data.version = 1
	end
	return data
end

local function withRetry(label: string, fn: () -> any): (boolean, any)
	local lastErr = nil
	for attempt = 1, Config.DATASTORE_RETRIES do
		local ok, res = pcall(fn)
		if ok then return true, res end
		lastErr = res
		if attempt < Config.DATASTORE_RETRIES then
			task.wait(2 ^ (attempt - 1)) -- 1s, 2s, 4s, 8s...
		end
	end
	warn(`[DataManager] {label} failed after {Config.DATASTORE_RETRIES} attempts: {tostring(lastErr)}`)
	return false, nil
end

function DataManager:Load(player: Player): any?
	if profiles[player] then return profiles[player] end
	local key = Config.DATASTORE_KEY_PREFIX .. player.UserId
	local data = nil
	if store then
		local ok, res = withRetry("Load " .. key, function()
			return store:GetAsync(key)
		end)
		if not ok then
			return nil -- Main will kick: NEVER save a blank profile after a read failure
		end
		data = res
	end
	data = migrate(data or defaultProfile())
	profiles[player] = data
	dirty[player] = false
	return data
end

function DataManager:Get(player: Player): any?
	return profiles[player]
end

function DataManager:MarkDirty(player: Player)
	if profiles[player] then dirty[player] = true end
end

function DataManager:Save(player: Player): boolean
	local data = profiles[player]
	if not data then return false end -- never loaded = never saved (anti-overwrite)
	if not store then
		dirty[player] = false
		return true -- Studio memory mode
	end
	local key = Config.DATASTORE_KEY_PREFIX .. player.UserId
	local ok = withRetry("Save " .. key, function()
		store:SetAsync(key, data)
		return true
	end)
	if ok then dirty[player] = false end
	return ok
end

function DataManager:SaveIfDirty(player: Player): boolean
	if not dirty[player] then return true end
	return self:Save(player)
end

function DataManager:Unload(player: Player)
	profiles[player] = nil
	dirty[player] = nil
end

return DataManager
```

**Critical points**:
- Load failure → `Main` kicks the player; never "repair" with a fresh profile.
- `DataManager:Save` on `PlayerRemoving`, 5-min autosave (if dirty), `BindToClose`.
- Migration by version: add an `if version < 2 then … end` block at each schema change.
