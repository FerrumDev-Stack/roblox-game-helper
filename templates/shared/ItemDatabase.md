# ItemDatabase — single catalog (prices re-read on the server)

**Studio destination**: `ReplicatedStorage ▸ RobloxGameHelper ▸ Shared ▸ ItemDatabase` (ModuleScript)

```lua
--!strict
-- ItemDatabase.luau — source of truth for items. The server ALWAYS re-reads prices here.
export type Item = {
	Id: string,
	Name: string,
	Rarity: string, -- "Common" | "Uncommon" | "Rare" | "Epic" | "Legendary" | "Mythic" | "Limited"
	Category: string, -- "Pet" | "Tool" | "Cosmetic" | "Machine" ...
	Icon: string, -- rbxassetid:// REPLACE_ME
	PriceCurrency: string?, -- "Coins" | "Gems" | nil if Robux-only
	Price: number?,
	RobuxProductId: number?, -- Developer Product, nil if not sold for Robux
	Stat: number?, -- gameplay value (pet power, machine income...)
	Stock: number?, -- Limited: total stock (see single-server limit, references/08)
	World: string?, -- for the Index (tabs/filters)
}

local ItemDatabase = {}

ItemDatabase.Items = {
	-- Example common pet "cat"
	cat_common = {
		Id = "cat_common", Name = "Cute Cat", Rarity = "Common",
		Category = "Pet", Icon = "rbxassetid://REPLACE_ME",
		PriceCurrency = "Coins", Price = 250, Stat = 5, World = "Spawn",
	},
	-- Example limited legendary pet
	dragon_limited = {
		Id = "dragon_limited", Name = "Rainbow Dragon", Rarity = "Limited",
		Category = "Pet", Icon = "rbxassetid://REPLACE_ME",
		PriceCurrency = "Gems", Price = 5000, Stat = 500, Stock = 100, World = "Limited",
	},
	-- Example tool
	speed_boost = {
		Id = "speed_boost", Name = "Speed Boost", Rarity = "Rare",
		Category = "Tool", Icon = "rbxassetid://REPLACE_ME",
		PriceCurrency = "Coins", Price = 1000, Stat = 10,
	},
} :: { [string]: Item }

function ItemDatabase.Get(itemId: string): Item?
	return ItemDatabase.Items[itemId]
end

-- Public list for the Shop / Index (sorted by rarity then price)
local RARITY_ORDER = {
	Common = 1, Uncommon = 2, Rare = 3, Epic = 4, Legendary = 5, Mythic = 6, Limited = 7,
}
function ItemDatabase.ListPublic(): { Item }
	local list = {}
	for _, item in ItemDatabase.Items do
		table.insert(list, item)
	end
	table.sort(list, function(a, b)
		local ra, rb = RARITY_ORDER[a.Rarity] or 0, RARITY_ORDER[b.Rarity] or 0
		if ra ~= rb then return ra < rb end
		return (a.Price or 0) < (b.Price or 0)
	end)
	return list
end

return ItemDatabase
```

**To replace**: your game's items, icon ids, prices, stats, stocks.
For a tycoon: `Category = "Machine"`, `Stat` = income/sec. For a simulator: `Category = "Pet"`.
