# IndexUI — collection (World/Limited tabs, % filters, ??? silhouettes)

**Studio destination**: `StarterPlayer ▸ StarterPlayerScripts ▸ Client ▸ IndexUI` (LocalScript)
Spec: `../ui-specs/Index.md`

```lua
--!strict
-- IndexUI.client.luau — rarity-colored grid, black silhouette + "???" if not unlocked.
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

local gui = Instance.new("ScreenGui")
gui.Name = "IndexGui"
gui.ResetOnSpawn = false
gui.Parent = playerGui

local backdrop = Instance.new("Frame")
backdrop.Size = UDim2.new(1, 0, 1, 0)
backdrop.BackgroundColor3 = Color3.new(0, 0, 0)
backdrop.BackgroundTransparency = 0.65
backdrop.BorderSizePixel = 0
backdrop.Visible = false
backdrop.Parent = gui

local window = Instance.new("Frame")
window.Name = "IndexWindow"
window.AnchorPoint = Vector2.new(0.5, 0.5)
window.Position = UDim2.new(0.5, 0, 0.5, 0)
window.Size = UDim2.new(0.74, 0, 0.80, 0)
window.BackgroundColor3 = UITheme.Colors.PanelLight
window.Visible = false
window.Parent = gui
UIHelpers.Corner(window, "Window")
UIHelpers.ApplyStroke(window, UITheme.Stroke.Window)

local aspect = Instance.new("UIAspectRatioConstraint")
aspect.AspectRatio = 1.5
aspect.Parent = window

UIHelpers.MakeTitleBar(window, UITheme.Colors.TitleBand.Index, "rbxassetid://REPLACE_ME_INDEX", "INDEX", function()
	window.Visible = false
	backdrop.Visible = false
end)

-- Completion progress bar (e.g. 12/30, 40%)
local progressLabel = Instance.new("TextLabel")
progressLabel.Name = "ProgressLabel"
progressLabel.Position = UDim2.new(0, 14, 0, 74)
progressLabel.Size = UDim2.new(1, -28, 0, 28)
progressLabel.BackgroundTransparency = 1
progressLabel.Font = UITheme.Fonts.Number
progressLabel.TextSize = 20
progressLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
progressLabel.Text = "0%"
progressLabel.Parent = window
UIHelpers.ApplyTextStroke(progressLabel, 2)

local scroll = Instance.new("ScrollingFrame")
scroll.Name = "Grid"
scroll.Position = UDim2.new(0, 0, 0, 110)
scroll.Size = UDim2.new(1, 0, 1, -110)
scroll.BackgroundTransparency = 1
scroll.BorderSizePixel = 0
scroll.AutomaticCanvasSize = Enum.AutomaticSize.Y
scroll.Parent = window

local grid = Instance.new("UIGridLayout")
grid.CellSize = UDim2.fromOffset(128, 150)
grid.FillDirectionMaxCells = 5
grid.SortOrder = Enum.SortOrder.LayoutOrder
grid.Padding = Vector2.new(10, 10)
grid.Parent = scroll

local padding = Instance.new("UIPadding")
padding.PaddingLeft = UDim.new(0, 14)
padding.PaddingRight = UDim.new(0, 14)
padding.PaddingTop = UDim.new(0, 10)
padding.Parent = scroll

local cards: { [string]: { icon: ImageLabel, name: TextLabel, card: Frame } } = {}

local function makeCell(item: any, order: number)
	local cell = Instance.new("Frame")
	cell.Name = item.Id
	cell.LayoutOrder = order
	cell.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
	cell.Parent = scroll
	UIHelpers.Corner(cell, "Card")
	UIHelpers.ApplyStroke(cell, UITheme.Stroke.Card, RarityConfig.Border(item.Rarity))
	cell:SetAttribute("RealName", item.Name) -- restore after unlocking (see refresh below)

	local icon = Instance.new("ImageLabel")
	icon.Name = "Icon"
	icon.AnchorPoint = Vector2.new(0.5, 0)
	icon.Position = UDim2.new(0.5, 0, 0, 10)
	icon.Size = UDim2.fromOffset(84, 84)
	icon.BackgroundTransparency = 1
	icon.Image = item.Icon
	icon.ScaleType = Enum.ScaleType.Fit
	icon.Parent = cell

	local name = Instance.new("TextLabel")
	name.Name = "Name"
	name.Position = UDim2.new(0, 6, 1, -62)
	name.Size = UDim2.new(1, -12, 0, 28)
	name.BackgroundTransparency = 1
	name.Font = UITheme.Fonts.Button
	name.TextSize = 17
	name.TextColor3 = Color3.fromRGB(30, 30, 40)
	name.Text = item.Name
	name.Parent = cell

	local rarity = Instance.new("TextLabel")
	rarity.Name = "Rarity"
	rarity.Position = UDim2.new(0, 6, 1, -34)
	rarity.Size = UDim2.new(1, -12, 0, 24)
	rarity.BackgroundTransparency = 1
	rarity.Font = UITheme.Fonts.Body
	rarity.TextSize = 14
	rarity.TextColor3 = RarityConfig.Color(item.Rarity)
	rarity.Text = RarityConfig.Labels[item.Rarity]
	rarity.Parent = cell

	cards[item.Id] = { icon = icon, name = name, card = cell }
end

for i, item in ItemDatabase.ListPublic() do
	makeCell(item, i)
end

-- Refresh on DataUpdated: black silhouette + "???" for locked items
(Remotes:WaitForChild("DataUpdated") :: RemoteEvent).OnClientEvent:Connect(function(profile: any)
	if typeof(profile) ~= "table" then return end
	local collection = profile.collection or {}
	local total, owned = 0, 0
	for itemId, entry in cards do
		total += 1
		local unlocked = collection[itemId] == true
		if unlocked then owned += 1 end
		entry.icon.ImageTransparency = unlocked and 0 or 1
		if unlocked then
			entry.card.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
			entry.name.Text = entry.card:GetAttribute("RealName") or entry.name.Text
		else
			entry.name.Text = "???"
			entry.card.BackgroundColor3 = Color3.fromRGB(35, 35, 45)
		end
	end
	local pct = total > 0 and math.floor(owned / total * 100) or 0
	progressLabel.Text = string.format("%d%%  (%d/%d)", pct, owned, total)
end)

print("[IndexUI] ready")
```
