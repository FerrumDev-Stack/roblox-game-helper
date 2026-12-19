# EconomyService — server currencies, leaderstats, public profile

**Studio destination**: `ServerScriptService ▸ Server ▸ Services ▸ EconomyService` (ModuleScript)

```lua
--!strict
-- EconomyService.luau (ModuleScript) — the ONLY way to modify currencies.
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local ServerScriptService = game:GetService("ServerScriptService")

local Shared = ReplicatedStorage:WaitForChild("RobloxGameHelper"):WaitForChild("Shared")
local Config = require(Shared:WaitForChild("Config"))
local Remotes = ReplicatedStorage:WaitForChild("RobloxGameHelper"):WaitForChild("Remotes")
local DataUpdated: RemoteEvent = Remotes:WaitForChild("DataUpdated")

local Services = ServerScriptService:WaitForChild("Server"):WaitForChild("Services")
local DataManager = require(Services:WaitForChild("DataManager"))

local EconomyService = {}

local function clampAmount(amount: number): number?
	if typeof(amount) ~= "number" or amount ~= amount then return nil end
	local n = math.floor(amount)
	if n <= 0 then return nil end
	return math.min(n, Config.MAX_CURRENCY)
end

function EconomyService:GetBalance(player: Player, currency: string): number
	local data = DataManager:Get(player)
	if not data then return 0 end
	return data.currencies[currency] or 0
end

function EconomyService:Add(player: Player, currency: string, amount: number, _reason: string): boolean
	local data = DataManager:Get(player)
	local n = clampAmount(amount)
	if not data or not n then return false end
	data.currencies[currency] = math.min((data.currencies[currency] or 0) + n, Config.MAX_CURRENCY)
	data.stats.totalEarned += n
	DataManager:MarkDirty(player)
	self:PushData(player)
	return true
end

-- Debits if the balance suffices. Returns false otherwise (no modification).
function EconomyService:Spend(player: Player, currency: string, amount: number, _reason: string): boolean
	local data = DataManager:Get(player)
	local n = clampAmount(amount)
	if not data or not n then return false end
	if (data.currencies[currency] or 0) < n then return false end
	data.currencies[currency] -= n
	DataManager:MarkDirty(player)
	self:PushData(player)
	return true
end

-- Earnings multiplier (VIP GamePass, rebirth...): re-read SERVER-side from the profile.
function EconomyService:GetMultiplier(player: Player): number
	local data = DataManager:Get(player)
	if not data then return 1 end
	local mult = 1
	if data.gamepasses and data.gamepasses.VIP then mult *= 2 end
	return mult
end

function EconomyService:AttachLeaderstats(player: Player)
	local data = DataManager:Get(player)
	local leaderstats = Instance.new("Folder")
	leaderstats.Name = "leaderstats"
	local coins = Instance.new("IntValue")
	coins.Name = "Coins"
	coins.Value = data and (data.currencies.Coins or 0) or 0
	coins.Parent = leaderstats
	local gems = Instance.new("IntValue")
	gems.Name = "Gems"
	gems.Value = data and (data.currencies.Gems or 0) or 0
	gems.Parent = leaderstats
	leaderstats.Parent = player
end

-- Filtered PUBLIC profile sent to the client (never purchaseReceipts or secrets)
function EconomyService:PublicProfile(player: Player): { [string]: any }
	local data = DataManager:Get(player)
	if not data then return {} end
	return {
		currencies = { Coins = data.currencies.Coins or 0, Gems = data.currencies.Gems or 0 },
		inventory = data.inventory,
		collection = data.collection,
		daily = data.daily,
		quests = { claimed = data.quests.claimed, progress = data.quests.progress },
		gamepasses = data.gamepasses,
	}
end

function EconomyService:PushData(player: Player)
	DataUpdated:FireClient(player, self:PublicProfile(player))
	local ls = player:FindFirstChild("leaderstats")
	local data = DataManager:Get(player)
	if ls and data then
		local c = ls:FindFirstChild("Coins") :: IntValue?
		local g = ls:FindFirstChild("Gems") :: IntValue?
		if c then c.Value = data.currencies.Coins or 0 end
		if g then g.Value = data.currencies.Gems or 0 end
	end
end

return EconomyService
```
