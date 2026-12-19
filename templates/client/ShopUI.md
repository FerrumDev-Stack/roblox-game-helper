# ShopUI — modular shop (cards, rarities, green button, LIMITED banner)

**Studio destination**: `StarterPlayer ▸ StarterPlayerScripts ▸ Client ▸ ShopUI` (LocalScript)
Full visual spec: `../ui-specs/Shop.md`. Icons: `../../references/03-icon-library.md`.

```lua
--!strict
-- ShopUI.client.luau — horizontal/vertical cards, prices re-read by the server on purchase.
local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local playerGui = Players.LocalPlayer:WaitForChild("PlayerGui")
local ROOT = ReplicatedStorage:WaitForChild("RobloxGameHelper")
local Shared = ROOT:WaitForChild("Shared")
local Remotes = ROOT:WaitForChild("Remotes")

local UITheme = require(Shared:WaitForChild("UITheme"))
local UIHelpers = require(Shared:WaitForChild("UIHelpers"))
local ItemDatabase = require(Shared:WaitForChild("ItemDatabase"))
local RarityConfig = require(Shared:WaitForChild("RarityConfig"))
local FormatNumber = require(Shared:WaitForChild("FormatNumber"))

local BuyItem: RemoteEvent = Remotes:WaitForChild("BuyItem")
local PurchaseResult: RemoteEvent = Remotes:WaitForChild("PurchaseResult")

local gui = Instance.new("ScreenGui")
gui.Name = "ShopGui"
gui.ResetOnSpawn = false
gui.Parent = playerGui

local backdrop = Instance.new("Frame")
backdrop.Name = "Backdrop"
backdrop.Size = UDim2.new(1, 0, 1, 0)
backdrop.BackgroundColor3 = Color3.new(0, 0, 0)
backdrop.BackgroundTransparency = 0.65
backdrop.BorderSizePixel = 0
backdrop.Visible = false
backdrop.Parent = gui

local window = Instance.new("Frame")
window.Name = "ShopWindow"
window.AnchorPoint = Vector2.new(0.5, 0.5)
window.Position = UDim2.new(0.5, 0, 0.5, 0)
window.Size = UDim2.new(0.72, 0, 0.78, 0)
window.BackgroundColor3 = UITheme.Colors.PanelLight
window.BorderSizePixel = 0
window.Visible = false
window.Parent = gui
UIHelpers.Corner(window, "Window")
UIHelpers.ApplyStroke(window, UITheme.Stroke.Window)

local aspect = Instance.new("UIAspectRatioConstraint")
aspect.AspectRatio = 1.55
aspect.Parent = window

UIHelpers.MakeTitleBar(window, UITheme.Colors.TitleBand.Shop, "rbxassetid://REPLACE_ME_SHOP", "SHOP", function()
	window.Visible = false
	backdrop.Visible = false
end)

local scroll = Instance.new("ScrollingFrame")
scroll.Name = "ItemList"
scroll.Position = UDim2.new(0, 0, 0, 76)
scroll.Size = UDim2.new(1, 0, 1, -76)
scroll.BackgroundTransparency = 1
scroll.BorderSizePixel = 0
scroll.ScrollBarThickness = 8
scroll.CanvasSize = UDim2.new(0, 0, 0, 0)
scroll.AutomaticCanvasSize = Enum.AutomaticSize.Y
scroll.Parent = window

local listLayout = Instance.new("UIListLayout")
listLayout.Padding = UDim.new(0, 12)
listLayout.SortOrder = Enum.SortOrder.LayoutOrder
listLayout.Parent = scroll

local padding = Instance.new("UIPadding")
padding.PaddingLeft = UDim.new(0, 14)
padding.PaddingRight = UDim.new(0, 14)
padding.PaddingTop = UDim.new(0, 12)
padding.Parent = scroll

local function makeCard(item: any, order: number): Frame
	local card = Instance.new("Frame")
	card.Name = item.Id
	card.LayoutOrder = order
	card.Size = UDim2.new(1, 0, 0, 118)
	card.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
	card.BorderSizePixel = 0
	card.Parent = scroll
	UIHelpers.Corner(card, "Card")
	UIHelpers.ApplyStroke(card, UITheme.Stroke.Card, RarityConfig.Border(item.Rarity))

	local icon = Instance.new("ImageLabel")
	icon.Name = "Icon"
	icon.Position = UDim2.new(0, 12, 0.5, -44)
	icon.Size = UDim2.fromOffset(88, 88)
	icon.BackgroundTransparency = 1
	icon.Image = item.Icon
	icon.ScaleType = Enum.ScaleType.Fit
	icon.Parent = card

	local name = Instance.new("TextLabel")
	name.Name = "Name"
	name.Position = UDim2.new(0, 112, 0, 10)
	name.Size = UDim2.new(0.55, 0, 0, 30)
	name.BackgroundTransparency = 1
	name.Font = UITheme.Fonts.Title
	name.TextSize = 24
	name.TextXAlignment = Enum.TextXAlignment.Left
	name.TextColor3 = Color3.fromRGB(30, 30, 40)
	name.Text = item.Name
	name.Parent = card

	local rarity = Instance.new("TextLabel")
	rarity.Name = "Rarity"
	rarity.Position = UDim2.new(0, 112, 0, 42)
	rarity.Size = UDim2.new(0.55, 0, 0, 24)
	rarity.BackgroundTransparency = 1
	rarity.Font = UITheme.Fonts.Body
	rarity.TextSize = 16
	rarity.TextXAlignment = Enum.TextXAlignment.Left
	rarity.TextColor3 = RarityConfig.Color(item.Rarity)
	rarity.Text = RarityConfig.Labels[item.Rarity] or item.Rarity
	rarity.Parent = card
	UIHelpers.ApplyTextStroke(rarity, 1)

	local buy = Instance.new("TextButton")
	buy.Name = "BuyButton"
	buy.AnchorPoint = Vector2.new(1, 0.5)
	buy.Position = UDim2.new(1, -14, 0.5, 0)
	buy.Size = UDim2.fromOffset(170, 54)
	buy.BackgroundColor3 = UITheme.Colors.BuyButton
	buy.Font = UITheme.Fonts.Button
	buy.TextSize = 22
	buy.TextColor3 = Color3.fromRGB(255, 255, 255)
	buy.AutoButtonColor = false
	if item.PriceCurrency and item.Price then
		buy.Text = FormatNumber.Format(item.Price) .. " " .. item.PriceCurrency
	else
		buy.Text = "ROBUX"
	end
	buy.Parent = card
	UIHelpers.Corner(buy, "Button")
	UIHelpers.ApplyStroke(buy, UITheme.Stroke.Button)
	UIHelpers.ApplyTextStroke(buy, 2)
	UIHelpers.BindHover(buy)

	buy.Activated:Connect(function()
		UIHelpers.PlayPress(buy)
		if item.RobuxProductId then
			-- Robux prompt handled by MonetizationService logic client-side:
			game:GetService("MarketplaceService"):PromptProductPurchase(Players.LocalPlayer, item.RobuxProductId)
		else
			BuyItem:FireServer(item.Id, 1)
		end
	end)

	if item.Stock then
		UIHelpers.MakeBadge(card, "LIMITED", UITheme.Colors.TitleBand.Index)
	end
	return card
end

for i, item in ItemDatabase.ListPublic() do
	makeCard(item, i)
end

PurchaseResult.OnClientEvent:Connect(function(result: any)
	if typeof(result) ~= "table" then return end
	-- Simple feedback: the UI updates via DataUpdated; play a sound/animation here if you want
	if result.ok then
		print("[ShopUI] purchased:", result.itemId)
	else
		print("[ShopUI] rejected:", result.reason)
	end
end)

-- Wire to your UIManager: UIManager.Register("Shop", window, backdrop)
-- HUD "Shop" button -> UIManager.Toggle("Shop")
print("[ShopUI] ready")
```
