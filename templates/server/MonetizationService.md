# MonetizationService — GamePasses & Developer Products (idempotent ProcessReceipt)

**Studio destination**: `ServerScriptService ▸ Server ▸ Services ▸ MonetizationService` (Script)

```lua
--!strict
-- MonetizationService.server.luau — the ONLY place that credits Robux purchases.
local MarketplaceService = game:GetService("MarketplaceService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local ServerScriptService = game:GetService("ServerScriptService")

local Services = ServerScriptService:WaitForChild("Server"):WaitForChild("Services")
local DataManager = require(Services:WaitForChild("DataManager"))
local EconomyService = require(Services:WaitForChild("EconomyService"))

-- REPLACE with your ids (Creator Dashboard -> Monetization -> Developer Products / Game Passes)
local GAMEPASSES = {
	VIP = 111111111,     -- REPLACE_ME: VIP GamePass (bonus in EconomyService:GetMultiplier)
}

local PRODUCTS = {
	[222222222] = { currency = "Coins", amount = 5000 },  -- REPLACE_ME: coin pack
	[333333333] = { currency = "Gems", amount = 250 },    -- REPLACE_ME: gem pack
}

-- On load: read owned GamePasses (pcall + light retry) and store them in the profile.
local function refreshGamepasses(player: Player)
	local data = DataManager:Get(player)
	if not data then return end
	for name, passId in GAMEPASSES do
		local ok, owns = pcall(function()
			return MarketplaceService:UserOwnsGamePassAsync(player.UserId, passId)
		end)
		if ok and owns then
			data.gamepasses[name] = true
		end
	end
	DataManager:MarkDirty(player)
	EconomyService:PushData(player)
end

task.spawn(function()
	game:GetService("Players").PlayerAdded:Connect(function(player)
		-- wait for the profile load without blocking other players
		for _ = 1, 50 do
			if DataManager:Get(player) then break end
			task.wait(0.2)
		end
		refreshGamepasses(player)
	end)
end)

-- ProcessReceipt: must be set ONCE, server-side, before any prompt.
MarketplaceService.ProcessReceipt = function(receiptInfo)
	local player = game:GetService("Players"):GetPlayerByUserId(receiptInfo.PlayerId)
	if not player then
		return Enum.ProductPurchaseDecision.NotProcessedYet -- player left: Roblox will retry
	end

	local data = DataManager:Get(player)
	if not data then
		return Enum.ProductPurchaseDecision.NotProcessedYet -- profile not loaded yet
	end

	-- Idempotency: already processed? -> confirm without re-crediting.
	if data.purchaseReceipts[receiptInfo.PurchaseId] then
		return Enum.ProductPurchaseDecision.PurchaseGranted
	end

	local product = PRODUCTS[receiptInfo.ProductId]
	if not product then
		warn("[Monetization] Unknown ProductId:", receiptInfo.ProductId)
		return Enum.ProductPurchaseDecision.NotProcessedYet
	end

	-- Credit + receipt in the same sequence, then immediate save.
	EconomyService:Add(player, product.currency, product.amount, "robux_product:" .. tostring(receiptInfo.ProductId))
	data.purchaseReceipts[receiptInfo.PurchaseId] = true
	DataManager:MarkDirty(player)
	DataManager:Save(player) -- immediate best effort; autosave will follow anyway
	EconomyService:PushData(player)
	return Enum.ProductPurchaseDecision.PurchaseGranted
end

-- GamePass prompts: the client calls MarketplaceService:PromptGamePassPurchase locally;
-- this signal only refreshes the UI (truth stays UserOwnsGamePassAsync).
MarketplaceService.PromptGamePassPurchaseFinished:Connect(function(player: Player, _passId: number, purchased: boolean)
	if purchased then
		refreshGamepasses(player)
	end
end)

print("[MonetizationService] ready — set your real ids in GAMEPASSES/PRODUCTS")
```

**Checklist**: ids replaced, `ProcessReceipt` set once, test in Studio with simulated prompts or in a private game, never a client Remote that credits a pack.
