# UITheme — shared "Cartoon Chunky" theme (client)

**Studio destination**: `ReplicatedStorage ▸ RobloxGameHelper ▸ Shared ▸ UITheme` (ModuleScript)

```lua
--!strict
-- UITheme.luau — art-direction repository. All client controllers read here (no hardcoded colors elsewhere).
local UITheme = {}

UITheme.Fonts = {
	Title = Enum.Font.FredokaOne,
	Button = Enum.Font.FredokaOne,
	Body = Enum.Font.MontserratExtraBold,
	Number = Enum.Font.GothamBlack,
}

UITheme.Colors = {
	StrokeBlack = Color3.fromRGB(0, 0, 0),
	TitleBand = { -- window banner per context
		Shop = Color3.fromRGB(255, 84, 112),      -- pink/red
		Index = Color3.fromRGB(124, 77, 255),     -- violet
		Daily = Color3.fromRGB(255, 176, 32),     -- gold
		Inventory = Color3.fromRGB(45, 156, 255), -- blue
		Settings = Color3.fromRGB(90, 100, 120),
		Quest = Color3.fromRGB(61, 214, 92),      -- green
	},
	BuyButton = Color3.fromRGB(46, 204, 80),     -- vivid green
	BuyButtonDark = Color3.fromRGB(32, 160, 60), -- chunky bottom edge
	CloseButton = Color3.fromRGB(235, 59, 59),
	Locked = Color3.fromRGB(140, 140, 150),
	Panel = Color3.fromRGB(28, 28, 38),
	PanelLight = Color3.fromRGB(245, 245, 250),
	HudButtonBg = Color3.fromRGB(20, 20, 28),
	HudButtonBorder = Color3.fromRGB(255, 205, 60), -- gold
	Gold = Color3.fromRGB(255, 201, 40),
}

UITheme.Corner = {
	Button = UDim.new(0.18, 0),
	Card = UDim.new(0.10, 0),
	Window = UDim.new(0.06, 0),
	Badge = UDim.new(0.5, 0),
}

UITheme.Stroke = {
	TextTitle = 4,
	TextBody = 2,
	Window = 4,
	Button = 3,
	Card = 3,
}

UITheme.Tween = {
	Open = TweenInfo.new(0.22, Enum.EasingStyle.Back, Enum.EasingDirection.Out),
	OpenAlt = TweenInfo.new(0.20, Enum.EasingStyle.Quad, Enum.EasingDirection.Out),
	Close = TweenInfo.new(0.12, Enum.EasingStyle.Quad, Enum.EasingDirection.In),
	Hover = TweenInfo.new(0.10, Enum.EasingStyle.Quad, Enum.EasingDirection.Out),
	Press = TweenInfo.new(0.06, Enum.EasingStyle.Quad, Enum.EasingDirection.Out),
}

return UITheme
```
