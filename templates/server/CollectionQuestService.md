# Collection & Quest Service — Index (% per world) and server-validated quests

**Studio destination**: `ServerScriptService ▸ Server ▸ Services ▸ CollectionQuestService` (Script)

```lua
--!strict
-- CollectionQuestService.server.luau
-- Collection: data.collection[itemId] = true on acquisition (ShopService, eggs, drops...).
-- Quests: progression incremented ONLY by the server (validated kill/collect), claim via Remote.
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local ServerScriptService = game:GetService("ServerScriptService")

local ROOT = ReplicatedStorage:WaitForChild("RobloxGameHelper")
local Shared = ROOT:WaitForChild("Shared")
local Remotes = ROOT:WaitForChild("Remotes")

local Config = require(Shared:WaitForChild("Config"))
local ItemDatabase = require(Shared:WaitForChild("ItemDatabase"))
local Services = ServerScriptService:WaitForChild("Server"):WaitForChild("Services")
local DataManager = require(Services:WaitForChild("DataManager"))
local EconomyService = require(Services:WaitForChild("EconomyService"))

local ClaimQuest: RemoteEvent = Remotes:WaitForChild("ClaimQuest")

-- Define your game's quests HERE (server). The client only receives public display data.
local QUESTS = {
	-- goalType: "kill" | "collect" | "earn" (incremented by the genre's server code)
	collect_coins_1 = { title = "Collect 100 Coins", goalType = "earn", target = 100, reward = { Coins = 250 } },
	collect_coins_2 = { title = "Collect 1K Coins", goalType = "earn", target = 1000, reward = { Coins = 1500, Gems = 10 } },
	own_pet_1 = { title = "Get your first Pet", goalType = "own_item_count", target = 1, reward = { Coins = 300 } },
}

local cooldowns: { [Player]: number } = {}

-- Call from server game logic when progress advances
local function addQuestProgress(player: Player, goalType: string, amount: number)
	local data = DataManager:Get(player)
	if not data then return end
	for questId, quest in QUESTS do
		if quest.goalType == goalType and not data.quests.claimed[questId] then
			local cur = data.quests.progress[questId] or 0
			data.quests.progress[questId] = math.min(cur + amount, quest.target)
		end
	end
	DataManager:MarkDirty(player)
	-- the UI refreshes via DataUpdated (already pushed by currency services)
end

ClaimQuest.OnServerEvent:Connect(function(player: Player, questId: any)
	local now = os.clock()
	if cooldowns[player] and now - cooldowns[player] < Config.COOLDOWNS.ClaimQuest then return end
	cooldowns[player] = now

	if typeof(questId) ~= "string" then return end
	local quest = QUESTS[questId]
	local data = DataManager:Get(player)
	if not quest or not data then return end
	if data.quests.claimed[questId] then return end
	if (data.quests.progress[questId] or 0) < quest.target then return end

	data.quests.claimed[questId] = true
	for currency, amount in quest.reward do
		EconomyService:Add(player, currency, amount, "quest:" .. questId)
	end
	DataManager:MarkDirty(player)
	EconomyService:PushData(player)
end)

-- Index: completion % per world (computed server-side, displayed client-side)
local function collectionCompletion(data: any, world: string): (number, number, number)
	local total, owned = 0, 0
	for _, item in ItemDatabase.Items do
		if (item.World or "Spawn") == world then
			total += 1
			if data.collection[item.Id] then owned += 1 end
		end
	end
	local pct = total > 0 and math.floor(owned / total * 100) or 0
	return pct, owned, total
end

-- Example usage: after a server drop/egg, unlock in the Index:
-- data.collection[itemId] = true ; DataManager:MarkDirty(player) ; EconomyService:PushData(player)

game:GetService("Players").PlayerRemoving:Connect(function(player)
	cooldowns[player] = nil
end)

-- Not require()-able (Script): move addQuestProgress/collectionCompletion into a ModuleScript
-- service if other server scripts must call them.
print("[CollectionQuestService] ready — quests:", 3)
```

**Integration note**: for other services to call `addQuestProgress`, turn this file into a ModuleScript `CollectionQuestService` (same code + `return { AddProgress = ..., Completion = ... }`) and keep the `ClaimQuest` connection in `Main` or a small binding Script.
