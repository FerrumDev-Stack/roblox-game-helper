# RarityConfig — rarity colors & order (everywhere: cards, Index, BillboardGuis)

**Studio destination**: `ReplicatedStorage ▸ RobloxGameHelper ▸ Shared ▸ RarityConfig` (ModuleScript)

```lua
--!strict
local RarityConfig = {}

RarityConfig.Order = {
	"Common", "Uncommon", "Rare", "Epic", "Legendary", "Mythic", "Limited",
}

RarityConfig.Labels = {
	Common = "COMMON",
	Uncommon = "UNCOMMON",
	Rare = "RARE",
	Epic = "EPIC",
	Legendary = "LEGENDARY",
	Mythic = "MYTHIC",
	Limited = "LIMITED",
}

RarityConfig.Colors = {
	Common = Color3.fromRGB(184, 189, 196),    -- #B8BDC4
	Uncommon = Color3.fromRGB(61, 214, 92),    -- #3DD65C
	Rare = Color3.fromRGB(58, 155, 255),       -- #3A9BFF
	Epic = Color3.fromRGB(164, 77, 255),       -- #A44DFF
	Legendary = Color3.fromRGB(255, 181, 46),  -- #FFB52E
	Mythic = Color3.fromRGB(255, 61, 110),     -- #FF3D6E
	Limited = Color3.fromRGB(17, 17, 17),      -- black, gold border in UI
}

RarityConfig.BorderColors = {
	Limited = Color3.fromRGB(255, 217, 77), -- gold for Limiteds
}

function RarityConfig.Color(rarity: string): Color3
	return RarityConfig.Colors[rarity] or RarityConfig.Colors.Common
end

function RarityConfig.Border(rarity: string): Color3
	return RarityConfig.BorderColors[rarity] or Color3.fromRGB(0, 0, 0)
end

function RarityConfig.IndexOf(rarity: string): number
	for i, name in RarityConfig.Order do
		if name == rarity then return i end
	end
	return 0
end

return RarityConfig
```
