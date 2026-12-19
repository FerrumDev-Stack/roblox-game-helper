# DailyRewardUI — 7-day grid, final-day sunburst, CLAIM! / LOCKED

**Studio destination**: `StarterPlayer ▸ StarterPlayerScripts ▸ Client ▸ DailyRewardUI` (LocalScript)
Spec: `../ui-specs/DailyRewards.md`

```lua
--!strict
-- DailyRewardUI.client.luau — structured grid, final reward highlighted.
local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local TweenService = game:GetService("TweenService")

local playerGui = Players.LocalPlayer:WaitForChild("PlayerGui")
local ROOT = ReplicatedStorage:WaitForChild("RobloxGameHelper")
local Shared = ROOT:WaitForChild("Shared")
local Remotes = ROOT:WaitForChild("Remotes")

local UITheme = require(Shared:WaitForChild("UITheme"))
local UIHelpers = require(Shared:WaitForChild("UIHelpers"))
local Config = require(Shared:WaitForChild("Config"))
local FormatNumber = require(Shared:WaitForChild("FormatNumber"))

local ClaimDaily: RemoteEvent = Remotes:WaitForChild("ClaimDaily")
local DataUpdated: RemoteEvent = Remotes:WaitForChild("DataUpdated")

local gui = Instance.new("ScreenGui")
gui.Name = "DailyGui"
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
window.Name = "DailyWindow"
window.AnchorPoint = Vector2.new(0.5, 0.5)
window.Position = UDim2.new(0.5, 0, 0.5, 0)
window.Size = UDim2.new(0.70, 0, 0.72, 0)
window.BackgroundColor3 = UITheme.Colors.PanelLight
window.Visible = false
window.Parent = gui
UIHelpers.Corner(window, "Window")
UIHelpers.ApplyStroke(window, UITheme.Stroke.Window)

local aspect = Instance.new("UIAspectRatioConstraint")
aspect.AspectRatio = 1.6
aspect.Parent = window

UIHelpers.MakeTitleBar(window, UITheme.Colors.TitleBand.Daily, "rbxassetid://REPLACE_ME_DAILY", "DAILY REWARDS", function()
	window.Visible = false
	backdrop.Visible = false
end)

local row = Instance.new("Frame")
row.Name = "DaysRow"
row.Position = UDim2.new(0, 0, 0, 96)
row.Size = UDim2.new(1, 0, 0, 220)
row.BackgroundTransparency = 1
row.Parent = window

local rowLayout = Instance.new("UIListLayout")
rowLayout.FillDirection = Enum.FillDirection.Horizontal
rowLayout.Padding = UDim.new(0, 10)
rowLayout.HorizontalAlignment = Enum.HorizontalAlignment.Center
rowLayout.VerticalAlignment = Enum.VerticalAlignment.Center
rowLayout.Parent = row

local cells: { Frame } = {}

local function rewardText(reward: { [string]: number }): string
	local parts = {}
	for currency, amount in reward do
		table.insert(parts, FormatNumber.Format(amount) .. " " .. currency)
	end
	table.sort(parts)
	return table.concat(parts, "\n")
end

for day = 1, #Config.DAILY_REWARDS do
	local isFinal = day == #Config.DAILY_REWARDS
	local cell = Instance.new("Frame")
	cell.Name = "Day" .. day
	cell.Size = isFinal and UDim2.fromOffset(170, 210) or UDim2.fromOffset(130, 170)
	cell.BackgroundColor3 = isFinal and Color3.fromRGB(255, 214, 64) or Color3.fromRGB(255, 255, 255)
	cell.BorderSizePixel = 0
	cell.Parent = row
	UIHelpers.Corner(cell, "Card")
	UIHelpers.ApplyStroke(cell, 3, Color3.new(0, 0, 0))
	table.insert(cells, cell)

	if isFinal then
		-- Rays background placeholder: big golden star/gift icon slowly rotating
		local sun = Instance.new("ImageLabel")
		sun.Name = "Sunburst"
		sun.AnchorPoint = Vector2.new(0.5, 0.5)
		sun.Position = UDim2.new(0.5, 0, 0.5, 0)
		sun.Size = UDim2.fromOffset(220, 220)
		sun.BackgroundTransparency = 1
		sun.Image = "rbxassetid://REPLACE_ME_SUNBURST"
		sun.Parent = cell
		task.spawn(function()
			while sun.Parent do
				TweenService:Create(sun, TweenInfo.new(6, Enum.EasingStyle.Linear), { Rotation = sun.Rotation + 45 }):Play()
				task.wait(6)
			end
		end)
	end

	local title = Instance.new("TextLabel")
	title.Position = UDim2.new(0, 0, 0, 8)
	title.Size = UDim2.new(1, 0, 0, 26)
	title.BackgroundTransparency = 1
	title.Font = UITheme.Fonts.Title
	title.TextSize = 20
	title.TextColor3 = Color3.fromRGB(30, 30, 40)
	title.Text = "DAY " .. day
	title.Parent = cell

	local body = Instance.new("TextLabel")
	body.Name = "Reward"
	body.Position = UDim2.new(0, 8, 0, 52)
	body.Size = UDim2.new(1, -16, 0, 70)
	body.BackgroundTransparency = 1
	body.Font = UITheme.Fonts.Number
	body.TextSize = 18
	body.TextColor3 = Color3.fromRGB(60, 60, 70)
	body.Text = rewardText(Config.DAILY_REWARDS[day])
	body.Parent = cell

	local state = Instance.new("TextLabel")
	state.Name = "State"
	state.Position = UDim2.new(0, 0, 1, -48)
	state.Size = UDim2.new(1, 0, 0, 40)
	state.BackgroundTransparency = 1
	state.Font = UITheme.Fonts.Button
	state.TextSize = 20
	state.Text = "LOCKED"
	state.TextColor3 = UITheme.Colors.Locked
	state.Parent = cell
	UIHelpers.ApplyTextStroke(state, 2)
end

local claimButton = Instance.new("TextButton")
claimButton.Name = "ClaimButton"
claimButton.AnchorPoint = Vector2.new(0.5, 1)
claimButton.Position = UDim2.new(0.5, 0, 1, -18)
claimButton.Size = UDim2.fromOffset(280, 60)
claimButton.BackgroundColor3 = UITheme.Colors.BuyButton
claimButton.Font = UITheme.Fonts.Button
claimButton.TextSize = 28
claimButton.TextColor3 = Color3.fromRGB(255, 255, 255)
claimButton.Text = "CLAIM!"
claimButton.AutoButtonColor = false
claimButton.Parent = window
UIHelpers.Corner(claimButton, "Button")
UIHelpers.ApplyStroke(claimButton, 3)
UIHelpers.ApplyTextStroke(claimButton, 3)
UIHelpers.BindHover(claimButton)
claimButton.Activated:Connect(function()
	UIHelpers.PlayPress(claimButton)
	ClaimDaily:FireServer()
end)

DataUpdated.OnClientEvent:Connect(function(profile: any)
	if typeof(profile) ~= "table" then return end
	local daily = profile.daily or {}
	local today = os.date("!%Y-%m-%d")
	local claimable = daily.lastClaimDay ~= today
	local nextDay = claimable and (math.min(daily.streak or 0, #Config.DAILY_REWARDS - 1) + 1) or nil

	for i, cell in ipairs(cells) do
		local state = cell:FindFirstChild("State") :: TextLabel
		if not state then continue end
		if claimable and i == nextDay then
			state.Text = "CLAIM!"
			state.TextColor3 = UITheme.Colors.BuyButton
		elseif i < (daily.streak or 0) or (not claimable and i <= (daily.streak or 0)) then
			state.Text = "✓"
			state.TextColor3 = UITheme.Colors.BuyButton
		else
			state.Text = "LOCKED"
			state.TextColor3 = UITheme.Colors.Locked
		end
	end

	claimButton.Text = claimable and "CLAIM!" or "COME BACK TOMORROW"
	claimButton.BackgroundColor3 = claimable and UITheme.Colors.BuyButton or UITheme.Colors.Locked
end)

print("[DailyRewardUI] ready")
```
