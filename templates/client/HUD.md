# HUD — chunky side buttons + bottom-left stats (clear center)

**Studio destination**: `StarterPlayer ▸ StarterPlayerScripts ▸ Client ▸ HUD` (LocalScript)

Tree created by code (or prefabricated in StarterGui with the same names):

```
PlayerGui ▸ HUDGui (ScreenGui)
├── RightButtons (Frame, right column)
│   ├── ShopButton / IndexButton / DailyButton / InventoryButton / SettingsButton (ImageButton + badge)
├── StatsFrame (bottom-left Frame: Coins, Gems)
└── TopCenter?  (nothing in the center except a round timer if the genre requires it)
```

```lua
--!strict
-- HUD.client.luau — builds the standard HUD. Screen center intentionally empty.
local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

local ROOT = ReplicatedStorage:WaitForChild("RobloxGameHelper")
local Shared = ROOT:WaitForChild("Shared")
local UITheme = require(Shared:WaitForChild("UITheme"))
local UIHelpers = require(Shared:WaitForChild("UIHelpers"))
local FormatNumber = require(Shared:WaitForChild("FormatNumber"))

local gui = Instance.new("ScreenGui")
gui.Name = "HUDGui"
gui.ResetOnSpawn = false
gui.IgnoreGuiInset = false
gui.Parent = playerGui

-- Right column: square semi-transparent dark buttons, gold border
local right = Instance.new("Frame")
right.Name = "RightButtons"
right.AnchorPoint = Vector2.new(1, 0.5)
right.Position = UDim2.new(1, -16, 0.5, 0)
right.Size = UDim2.new(0, 76, 0, 76 * 5 + 12 * 4)
right.BackgroundTransparency = 1
right.Parent = gui

local layout = Instance.new("UIListLayout")
layout.Padding = UDim.new(0, 12)
layout.FillDirection = Enum.FillDirection.Vertical
layout.HorizontalAlignment = Enum.HorizontalAlignment.Center
layout.Parent = right

local function makeSideButton(name: string, iconId: string, badgeText: string?, badgeColor: Color3?): ImageButton
	local button = Instance.new("ImageButton")
	button.Name = name
	button.Size = UDim2.fromOffset(76, 76)
	button.BackgroundColor3 = UITheme.Colors.HudButtonBg
	button.BackgroundTransparency = 0.25
	button.Image = iconId
	button.ScaleType = Enum.ScaleType.Fit
	button.AutoButtonColor = false
	button.Parent = right

	local constraint = Instance.new("UISizeConstraint")
	constraint.MinSize = Vector2.new(56, 56)
	constraint.MaxSize = Vector2.new(92, 92)
	constraint.Parent = button

	UIHelpers.Corner(button, "Button")
	UIHelpers.ApplyStroke(button, 2, UITheme.Colors.HudButtonBorder)
	UIHelpers.BindHover(button)
	if badgeText then
		UIHelpers.MakeBadge(button, badgeText, badgeColor or Color3.fromRGB(235, 59, 59))
	end
	return button
end

-- REPLACE iconIds with your assets (references/03-icon-library.md)
local shopBtn = makeSideButton("ShopButton", "rbxassetid://REPLACE_ME_SHOP", "LIMITED", Color3.fromRGB(164, 77, 255))
local indexBtn = makeSideButton("IndexButton", "rbxassetid://REPLACE_ME_INDEX", nil)
local dailyBtn = makeSideButton("DailyButton", "rbxassetid://REPLACE_ME_DAILY", "!", Color3.fromRGB(235, 59, 59))
local invBtn = makeSideButton("InventoryButton", "rbxassetid://REPLACE_ME_INVENTORY", "NEW", Color3.fromRGB(235, 59, 59))
local settingsBtn = makeSideButton("SettingsButton", "rbxassetid://REPLACE_ME_SETTINGS", nil)

-- TODO: wire each button to UIManager.Toggle("Shop") etc. (your client UIManager)

-- Compact bottom-left stats
local stats = Instance.new("Frame")
stats.Name = "StatsFrame"
stats.AnchorPoint = Vector2.new(0, 1)
stats.Position = UDim2.new(0, 16, 1, -16)
stats.Size = UDim2.fromOffset(200, 84)
stats.BackgroundColor3 = UITheme.Colors.HudButtonBg
stats.BackgroundTransparency = 0.25
stats.Parent = gui
UIHelpers.Corner(stats, "Card")
UIHelpers.ApplyStroke(stats, 2, UITheme.Colors.HudButtonBorder)

local function statLine(yOffset: number, iconId: string, labelName: string): TextLabel
	local icon = Instance.new("ImageLabel")
	icon.Size = UDim2.fromOffset(30, 30)
	icon.Position = UDim2.new(0, 10, 0, yOffset + 6)
	icon.BackgroundTransparency = 1
	icon.Image = iconId
	icon.ScaleType = Enum.ScaleType.Fit
	icon.Parent = stats

	local value = Instance.new("TextLabel")
	value.Name = labelName
	value.Position = UDim2.new(0, 48, 0, yOffset)
	value.Size = UDim2.new(1, -56, 0, 42)
	value.BackgroundTransparency = 1
	value.Font = UITheme.Fonts.Number
	value.TextSize = 24
	value.TextXAlignment = Enum.TextXAlignment.Left
	value.TextColor3 = Color3.fromRGB(255, 255, 255)
	value.Text = "0"
	value.Parent = stats
	UIHelpers.ApplyStroke(value, 2)
	return value
end

local coinsLabel = statLine(0, "rbxassetid://REPLACE_ME_COIN", "CoinsValue")
local gemsLabel = statLine(42, "rbxassetid://REPLACE_ME_GEM", "GemsValue")

-- Update on DataUpdated (server truth, never computed locally)
local DATA_UPDATED = ROOT:WaitForChild("Remotes"):WaitForChild("DataUpdated") :: RemoteEvent
DATA_UPDATED.OnClientEvent:Connect(function(profile: any)
	if typeof(profile) ~= "table" then return end
	local currencies = profile.currencies or {}
	coinsLabel.Text = FormatNumber.Format(currencies.Coins or 0)
	gemsLabel.Text = FormatNumber.Format(currencies.Gems or 0)

	-- Daily "!" badge if claimable today (date read from the server profile)
	local daily = profile.daily or {}
	local claimedToday = daily.lastClaimDay == os.date("!%Y-%m-%d")
	local badge = dailyBtn:FindFirstChild("Badge") :: GuiObject?
	if badge then badge.Visible = not claimedToday end
end)

print("[HUD] ready — wire the buttons to your UIManager")
```
