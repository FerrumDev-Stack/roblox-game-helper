# UIHelpers — chunky client helpers (stroke, corner, pop, badge)

**Studio destination**: `ReplicatedStorage ▸ RobloxGameHelper ▸ Shared ▸ UIHelpers` (ModuleScript, used by LocalScripts)

```lua
--!strict
-- UIHelpers.luau — builds the visual standards: thick black outline, strong corners, pop tweens, badges.
local TweenService = game:GetService("TweenService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local Shared = ReplicatedStorage:WaitForChild("RobloxGameHelper"):WaitForChild("Shared")
local UITheme = require(Shared:WaitForChild("UITheme"))

local UIHelpers = {}

function UIHelpers.ApplyStroke(gui: GuiObject, thickness: number, color: Color3?)
	local stroke = Instance.new("UIStroke")
	stroke.Thickness = thickness
	stroke.Color = color or UITheme.Colors.StrokeBlack
	stroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
	stroke.LineJoinMode = Enum.LineJoinMode.Round
	stroke.Parent = gui
	return stroke
end

function UIHelpers.ApplyTextStroke(label: TextLabel, thickness: number?)
	label.TextStrokeColor3 = Color3.new(0, 0, 0)
	label.TextStrokeTransparency = 0 -- fallback on TextLabels
	if thickness then
		-- prefer a real UIStroke for adjustable thickness:
		UIHelpers.ApplyStroke(label, thickness)
		label.TextStrokeTransparency = 1
	end
end

function UIHelpers.Corner(gui: GuiObject, kind: string)
	local c = Instance.new("UICorner")
	c.CornerRadius = UITheme.Corner[kind] or UDim.new(0.12, 0)
	c.Parent = gui
	return c
end

-- Standard title bar: colored band + icon left + title + square X button
function UIHelpers.MakeTitleBar(parent: GuiObject, bandColor: Color3, iconId: string, title: string, onClose: () -> ())
	local bar = Instance.new("Frame")
	bar.Name = "TitleBar"
	bar.Size = UDim2.new(1, 0, 0, 64)
	bar.BackgroundColor3 = bandColor
	bar.BorderSizePixel = 0
	bar.Parent = parent
	UIHelpers.Corner(bar, "Window")

	local icon = Instance.new("ImageLabel")
	icon.Name = "MenuIcon"
	icon.AnchorPoint = Vector2.new(0, 0.5)
	icon.Position = UDim2.new(0, 12, 0.5, 0)
	icon.Size = UDim2.fromOffset(44, 44)
	icon.BackgroundTransparency = 1
	icon.Image = iconId
	icon.ScaleType = Enum.ScaleType.Fit
	icon.Parent = bar

	local label = Instance.new("TextLabel")
	label.Name = "Title"
	label.AnchorPoint = Vector2.new(0, 0.5)
	label.Position = UDim2.new(0, 68, 0.5, 0)
	label.Size = UDim2.new(1, -140, 1, 0)
	label.BackgroundTransparency = 1
	label.Font = UITheme.Fonts.Title
	label.TextSize = 28
	label.TextXAlignment = Enum.TextXAlignment.Left
	label.TextColor3 = Color3.fromRGB(255, 255, 255)
	label.Text = title
	label.Parent = bar
	UIHelpers.ApplyStroke(label, UITheme.Stroke.TextTitle)

	local close = Instance.new("TextButton")
	close.Name = "CloseButton"
	close.AnchorPoint = Vector2.new(1, 0.5)
	close.Position = UDim2.new(1, -10, 0.5, 0)
	close.Size = UDim2.fromOffset(48, 48)
	close.BackgroundColor3 = UITheme.Colors.CloseButton
	close.Text = "X"
	close.Font = UITheme.Fonts.Title
	close.TextSize = 26
	close.TextColor3 = Color3.fromRGB(255, 255, 255)
	close.AutoButtonColor = false
	close.Parent = bar
	UIHelpers.Corner(close, "Button")
	UIHelpers.ApplyStroke(close, UITheme.Stroke.Button)
	UIHelpers.ApplyTextStroke(close, 3)
	close.Activated:Connect(function()
		UIHelpers.PlayPress(close)
		if onClose then onClose() end
	end)
	return bar
end

-- Corner-overhanging badge (FREE / NEW / LIMITED / !)
function UIHelpers.MakeBadge(parent: GuiObject, text: string, bgColor: Color3)
	local badge = Instance.new("TextLabel")
	badge.Name = "Badge"
	badge.AnchorPoint = Vector2.new(0.5, 0.5)
	badge.Position = UDim2.new(1, 4, 0, 2)
	badge.Size = UDim2.fromOffset(math.max(44, #text * 11 + 16), 26)
	badge.BackgroundColor3 = bgColor
	badge.Rotation = -8
	badge.Font = UITheme.Fonts.Button
	badge.TextSize = 16
	badge.TextColor3 = Color3.fromRGB(255, 255, 255)
	badge.Text = text
	badge.ZIndex = parent.ZIndex + 5
	badge.Parent = parent
	UIHelpers.Corner(badge, "Badge")
	UIHelpers.ApplyStroke(badge, 2)
	UIHelpers.ApplyTextStroke(badge, 2)
	return badge
end

-- Opening/closing pop for a centered window
function UIHelpers.PopIn(frame: GuiObject)
	frame.Visible = true
	local original = frame.Size
	frame.Size = UDim2.new(original.X.Scale * 0.85, original.X.Offset * 0.85, original.Y.Scale * 0.85, original.Y.Offset * 0.85)
	local tween = TweenService:Create(frame, UITheme.Tween.Open, { Size = original })
	tween:Play()
	return tween
end

function UIHelpers.PopOut(frame: GuiObject, onDone: () -> ()?)
	local original = frame.Size
	local tween = TweenService:Create(frame, UITheme.Tween.Close, {
		Size = UDim2.new(original.X.Scale * 0.85, original.X.Offset * 0.85, original.Y.Scale * 0.85, original.Y.Offset * 0.85),
	})
	tween.Completed:Connect(function()
		frame.Visible = false
		if onDone then onDone() end
	end)
	tween:Play()
	return tween
end

function UIHelpers.PlayPress(button: GuiButton)
	local original = button.Size
	TweenService:Create(button, UITheme.Tween.Press, {
		Size = UDim2.new(original.X.Scale * 0.92, original.X.Offset * 0.92, original.Y.Scale * 0.92, original.Y.Offset * 0.92),
	}):Play()
	task.delay(0.07, function()
		if button.Parent then
			TweenService:Create(button, UITheme.Tween.Hover, { Size = original }):Play()
		end
	end)
end

function UIHelpers.BindHover(button: GuiButton)
	local original = button.Size
	button.MouseEnter:Connect(function()
		TweenService:Create(button, UITheme.Tween.Hover, {
			Size = UDim2.new(original.X.Scale * 1.03, original.X.Offset * 1.03, original.Y.Scale * 1.03, original.Y.Offset * 1.03),
		}):Play()
	end)
	button.MouseLeave:Connect(function()
		TweenService:Create(button, UITheme.Tween.Hover, { Size = original }):Play()
	end)
end

return UIHelpers
```
