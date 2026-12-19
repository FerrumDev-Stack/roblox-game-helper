# FormatNumber — K / M / B display (never store the formatted string)

**Studio destination**: `ReplicatedStorage ▸ RobloxGameHelper ▸ Shared ▸ FormatNumber` (ModuleScript)

```lua
--!strict
-- FormatNumber.luau — 999 -> "999", 1500 -> "1.5K", 2_300_000 -> "2.3M", 1.2e9 -> "1.2B"
local FormatNumber = {}

local SUFFIXES = { "", "K", "M", "B", "T", "Qa", "Qi" }

function FormatNumber.Format(value: number): string
	if typeof(value) ~= "number" or value ~= value then
		return "0"
	end
	local sign = ""
	if value < 0 then
		sign = "-"
		value = -value
	end
	if value < 1000 then
		return sign .. tostring(math.floor(value))
	end
	local tier = math.floor(math.log10(value) / 3)
	tier = math.min(tier, #SUFFIXES - 1)
	local scaled = value / (10 ^ (tier * 3))
	-- at most 1 decimal, stripping ".0"
	local text = string.format("%.1f", scaled):gsub("%.0$", "")
	return sign .. text .. SUFFIXES[tier + 1]
end

-- "+1.5K" for floating gains
function FormatNumber.FormatGain(value: number): string
	return "+" .. FormatNumber.Format(value)
end

return FormatNumber
```

**Use**: UI text only. Balances stay integer `number`s server-side (validated/bounded).
