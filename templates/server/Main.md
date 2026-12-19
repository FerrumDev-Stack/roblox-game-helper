# Main — server bootstrap (creates Remotes, loads profiles, autosave)

**Studio destination**: `ServerScriptService ▸ Server ▸ Main` (Script)

Remind the tree:

```
ReplicatedStorage ▸ RobloxGameHelper ▸ Remotes/   <- created here at startup
ServerScriptService ▸ Server ▸ Services/          <- DataManager, EconomyService...
```

```lua
--!strict
-- Main.server.luau — server entry point. Creates the RemoteEvents (never hand-created in production).
local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local ServerScriptService = game:GetService("ServerScriptService")

local ROOT = ReplicatedStorage:WaitForChild("RobloxGameHelper")
local REMOTES = ROOT:WaitForChild("Remotes")

local REMOTE_NAMES = {
	"BuyItem", "EquipItem", "ClaimDaily", "ClaimQuest",
	"DataUpdated", "PurchaseResult",
}

for _, name in REMOTE_NAMES do
	if not REMOTES:FindFirstChild(name) then
		local remote = Instance.new("RemoteEvent")
		remote.Name = name
		remote.Parent = REMOTES
	end
end

local ServicesFolder = ServerScriptService:WaitForChild("Server"):WaitForChild("Services")
local DataManager = require(ServicesFolder:WaitForChild("DataManager"))
local EconomyService = require(ServicesFolder:WaitForChild("EconomyService"))

local function onPlayerAdded(player: Player)
	local data = DataManager:Load(player)
	if not data then
		player:Kick("Could not load your save. Please try again in a few minutes.")
		return
	end
	EconomyService:AttachLeaderstats(player)
	EconomyService:PushData(player) -- DataUpdated with the public profile
end

Players.PlayerAdded:Connect(onPlayerAdded)
for _, player in Players:GetPlayers() do
	task.spawn(onPlayerAdded, player)
end

Players.PlayerRemoving:Connect(function(player)
	DataManager:Save(player) -- only if loaded (see DataManager)
end)

game:BindToClose(function()
	for _, player in Players:GetPlayers() do
		DataManager:Save(player)
	end
end)

-- Periodic autosave (only modified profiles)
task.spawn(function()
	while true do
		task.wait(300)
		for _, player in Players:GetPlayers() do
			DataManager:SaveIfDirty(player)
		end
	end
end)

print("[Main] RobloxGameHelper started, Remotes ready:", table.concat(REMOTE_NAMES, ", "))
```

**Note**: other services connect to their Remotes at their own Script startup (see `ShopService.md`, `DailyRewardService.md`...). Do not duplicate Remote creation.
