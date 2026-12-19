# InventoryUI — equippable inventory/pet grid (possession verified server-side)

**Studio destination**: `StarterPlayer ▸ StarterPlayerScripts ▸ Client ▸ InventoryUI` (LocalScript)

```lua
--!strict
-- InventoryUI.client.luau — displays the inventory received via DataUpdated; equipping is server-validated (EquipItem Remote).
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

local EquipItem: RemoteEvent = Remotes:WaitForChild("EquipItem")
local DataUpdated: RemoteEvent = Remotes:WaitForChild("DataUpdated")

local gui = Instance.new("ScreenGui")
gui.Name = "InventoryGui"
gui.ResetOnSpawn = false
gui.Parent = playerGui

local window = Instance.new("Frame")
window.Name = "InventoryWindow"
window.AnchorPoint = Vector2.new(0.5, 0.5)
window.Position = UDim2.new(0.5, 0, 0.5, 0)
window.Size = UDim2.new(0.72, 0, 0.78, 0)
window.BackgroundColor3 = UITheme.Colors.PanelLight
window.Visible = false
window.Parent = gui
UIHelpers.Corner(window, "Window")
UIHelpers.ApplyStroke(window, UITheme.Stroke.Window)

local aspect = Instance.new("UIAspectRatioConstraint")
aspect.AspectRatio = 1.55
aspect.Parent = window

UIHelpers.MakeTitleBar(window, UITheme.Colors.TitleBand.Inventory, "rbxassetid://REPLACE_ME_INVENTORY", "INVENTORY", function()
	window.Visible = false
end)

local scroll = Instance.new("ScrollingFrame")
scroll.Name = "Grid"
scroll.Position = UDim2.new(0, 0, 0, 76)
scroll.Size = UDim2.new(1, 0, 1, -76)
scroll.BackgroundTransparency = 1
scroll.BorderSizePixel = 0
scroll.AutomaticCanvasSize = Enum.AutomaticSize.Y
scroll.Parent = window

local grid = Instance.new("UIGridLayout")
grid.CellSize = UDim2.fromOffset(150, 170)
grid.FillDirectionMaxCells = 4
grid.SortOrder = Enum.SortOrder.LayoutOrder
grid.Padding = Vector2.new(12, 12)
grid.Parent = scroll

local padding = Instance.new("UIPadding")
padding.PaddingLeft = UDim.new(0, 14)
padding.PaddingRight = UDim.new(0, 14)
padding.PaddingTop = UDim.new(0, 12)
padding.Parent = scroll

local function clearGrid()
	for _, child in scroll:GetChildren() do
		if child:IsA("Frame") then child:Destroy() end
	end
end

local function refresh(profile: any)
	clearGrid()
	local inventory = (typeof(profile) == "table" and profile.inventory) or {}
	local order = 0
	for itemId, entry in inventory do
		local item = ItemDatabase.Get(itemId)
		if not item then continue end
		order += 1
		local cell = Instance.new("Frame")
		cell.Name = itemId
		cell.LayoutOrder = order
		cell.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
		cell.Parent = scroll
		UIHelpers.Corner(cell, "Card")
		UIHelpers.ApplyStroke(cell, 3, RarityConfig.Border(item.Rarity))

		local icon = Instance.new("ImageLabel")
		icon.Position = UDim2.new(0.5, -40, 0, 10)
		icon.Size = UDim2.fromOffset(80, 80)
		icon.BackgroundTransparency = 1
		icon.Image = item.Icon
		icon.ScaleType = Enum.ScaleType.Fit
		icon.Parent = cell

		local name = Instance.new("TextLabel")
		name.Position = UDim2.new(0, 6, 0, 94)
		name.Size = UDim2.new(1, -12, 0, 26)
		name.BackgroundTransparency = 1
		name.Font = UITheme.Fonts.Button
		name.TextSize = 18
		name.TextColor3 = Color3.fromRGB(30, 30, 40)
		name.Text = item.Name
		name.Parent = cell

		local button = Instance.new("TextButton")
		button.Name = "EquipButton"
		button.Position = UDim2.new(0.5, -60, 1, -44)
		button.Size = UDim2.fromOffset(120, 36)
		button.BackgroundColor3 = entry.equipped and UITheme.Colors.Locked or UITheme.Colors.BuyButton
		button.Font = UITheme.Fonts.Button
		button.TextSize = 18
		button.TextColor3 = Color3.fromRGB(255, 255, 255)
		button.Text = entry.equipped and "EQUIPPED" or "EQUIP"
		button.AutoButtonColor = false
		button.Parent = cell
		UIHelpers.Corner(button, "Button")
		UIHelpers.ApplyStroke(button, 2)
		UIHelpers.ApplyTextStroke(button, 2)
		button.Activated:Connect(function()
			UIHelpers.PlayPress(button)
			EquipItem:FireServer(itemId) -- the server verifies possession + slots
		end)
	end
end

DataUpdated.OnClientEvent:Connect(refresh)

print("[InventoryUI] ready")
```
