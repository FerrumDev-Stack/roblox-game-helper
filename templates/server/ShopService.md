# ShopService — server-validated game-currency purchases (anti-duplication)

**Studio destination**: `ServerScriptService ▸ Server ▸ Services ▸ ShopService` (Script connecting the Remotes; `require`s EconomyService/DataManager ModuleScripts)

Remotes used:

```
ReplicatedStorage ▸ RobloxGameHelper ▸ Remotes ▸ BuyItem (RemoteEvent, client->server: itemId, qty)
ReplicatedStorage ▸ RobloxGameHelper ▸ Remotes ▸ PurchaseResult (RemoteEvent, server->client: ok, reason, itemId)
ReplicatedStorage ▸ RobloxGameHelper ▸ Remotes ▸ DataUpdated (via EconomyService)
```

```lua
--!strict
-- ShopService.server.luau — buys in game currency only.
-- Robux purchases go through MonetizationService (ProcessReceipt), NEVER through this Remote.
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

local BuyItem: RemoteEvent = Remotes:WaitForChild("BuyItem")
local PurchaseResult: RemoteEvent = Remotes:WaitForChild("PurchaseResult")

local cooldowns: { [Player]: number } = {}
local limitedTakenGlobal: { [string]: number } = {} -- SINGLE-SERVER: see references/08 for global stock

local function shopDistanceOk(player: Player): boolean
	-- Optional per game: if the shop is a physical building, validate the distance.
	-- If Workspace:FindFirstChild("ShopZone") exists, require <= Config.SHOP_INTERACT_DISTANCE.
	local shopZone = workspace:FindFirstChild("ShopZone")
	if not shopZone then return true end
	local character = player.Character
	local hrp = character and character:FindFirstChild("HumanoidRootPart") :: BasePart?
	if not hrp then return false end
	local part = shopZone:IsA("BasePart") and shopZone or shopZone:FindFirstChildWhichIsA("BasePart", true)
	if not part then return true end
	return (hrp.Position - part.Position).Magnitude <= Config.SHOP_INTERACT_DISTANCE
end

local function reply(player: Player, ok: boolean, reason: string, itemId: string?)
	PurchaseResult:FireClient(player, { ok = ok, reason = reason, itemId = itemId })
end

BuyItem.OnServerEvent:Connect(function(player: Player, itemId: any, qty: any)
	-- 1) anti-spam cooldown
	local now = os.clock()
	if cooldowns[player] and now - cooldowns[player] < Config.COOLDOWNS.BuyItem then return end
	cooldowns[player] = now

	-- 2) strict types
	if typeof(itemId) ~= "string" then return reply(player, false, "bad_item", nil) end
	if typeof(qty) ~= "number" then qty = 1 end
	qty = math.clamp(math.floor(qty), 1, Config.MAX_BUY_QTY_PER_ACTION)

	-- 3) loaded profile + real item (price RE-READ server-side)
	local data = DataManager:Get(player)
	if not data then return reply(player, false, "not_loaded", itemId) end
	local item = ItemDatabase.Get(itemId)
	if not item then return reply(player, false, "unknown_item", itemId) end

	-- 4) Robux: rejected here (goes through ProcessReceipt)
	if not item.PriceCurrency or not item.Price then
		return reply(player, false, "robux_only", itemId)
	end

	-- 5) shop distance if the game has a physical shop zone
	if not shopDistanceOk(player) then
		return reply(player, false, "too_far", itemId)
	end

	-- 6) Limited stock (single-server)
	if item.Stock then
		local already = limitedTakenGlobal[itemId] or 0
		if already + qty > item.Stock then
			return reply(player, false, "out_of_stock", itemId)
		end
	end

	-- 7) atomic server debit (checks balance, modifies nothing if insufficient)
	local total = item.Price * qty
	if not EconomyService:Spend(player, item.PriceCurrency, total, "shop:" .. itemId) then
		return reply(player, false, "not_enough_" .. string.lower(item.PriceCurrency), itemId)
	end

	-- 8) credit item + collection
	local inv = data.inventory[itemId] or { count = 0, equipped = false }
	inv.count += qty
	data.inventory[itemId] = inv
	data.collection[itemId] = true
	if item.Stock then
		limitedTakenGlobal[itemId] = (limitedTakenGlobal[itemId] or 0) + qty
		data.limitedStockTaken[itemId] = (data.limitedStockTaken[itemId] or 0) + qty
	end
	DataManager:MarkDirty(player)
	EconomyService:PushData(player)
	reply(player, true, "ok", itemId)
end)

game:GetService("Players").PlayerRemoving:Connect(function(player)
	cooldowns[player] = nil
end)

print("[ShopService] ready (single-server for Limiteds)")
```

**Adapt**: remove the `ShopZone` check if the shop opens everywhere; wire `EquipItem` with the same pattern (server-verified possession, cooldown, `DataUpdated`).
