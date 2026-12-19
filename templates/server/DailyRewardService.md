# DailyRewardService — daily rewards (1 claim / UTC day)

**Studio destination**: `ServerScriptService ▸ Server ▸ Services ▸ DailyRewardService` (Script)

```lua
--!strict
-- DailyRewardService.server.luau — calendar based on the server's UTC date.
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local ServerScriptService = game:GetService("ServerScriptService")

local ROOT = ReplicatedStorage:WaitForChild("RobloxGameHelper")
local Shared = ROOT:WaitForChild("Shared")
local Remotes = ROOT:WaitForChild("Remotes")

local Config = require(Shared:WaitForChild("Config"))
local Services = ServerScriptService:WaitForChild("Server"):WaitForChild("Services")
local DataManager = require(Services:WaitForChild("DataManager"))
local EconomyService = require(Services:WaitForChild("EconomyService"))

local ClaimDaily: RemoteEvent = Remotes:WaitForChild("ClaimDaily")
local PurchaseResult: RemoteEvent = Remotes:WaitForChild("PurchaseResult") -- reused as claim feedback

local cooldowns: { [Player]: number } = {}

local function todayUtc(): string
	local t = os.date("!*t") :: { year: number, month: number, day: number }
	return string.format("%04d-%02d-%02d", t.year, t.month, t.day)
end

local function yesterdayUtc(fromDay: string): string
	local y, m, d = string.match(fromDay, "(%d+)-(%d+)-(%d+)")
	local base = os.time({ year = tonumber(y), month = tonumber(m), day = tonumber(d), hour = 12 })
	local t = os.date("!*t", base - 86400) :: { year: number, month: number, day: number }
	return string.format("%04d-%02d-%02d", t.year, t.month, t.day)
end

ClaimDaily.OnServerEvent:Connect(function(player: Player)
	local now = os.clock()
	if cooldowns[player] and now - cooldowns[player] < Config.COOLDOWNS.ClaimDaily then return end
	cooldowns[player] = now

	local data = DataManager:Get(player)
	if not data then return end

	local today = todayUtc()
	if data.daily.lastClaimDay == today then
		PurchaseResult:FireClient(player, { ok = false, reason = "already_claimed", itemId = "daily" })
		return
	end

	-- Streak: continues if yesterday, otherwise resets to 1
	if data.daily.lastClaimDay == yesterdayUtc(today) then
		data.daily.streak = math.min((data.daily.streak or 0) + 1, #Config.DAILY_REWARDS)
	else
		data.daily.streak = 1
	end
	data.daily.lastClaimDay = today

	local reward = Config.DAILY_REWARDS[(data.daily.streak - 1) % #Config.DAILY_REWARDS + 1]
	for currency, amount in reward do
		EconomyService:Add(player, currency, amount, "daily_day_" .. tostring(data.daily.streak))
	end

	DataManager:MarkDirty(player)
	EconomyService:PushData(player)
	PurchaseResult:FireClient(player, { ok = true, reason = "daily_claimed", itemId = "daily", day = data.daily.streak })
end)

game:GetService("Players").PlayerRemoving:Connect(function(player)
	cooldowns[player] = nil
end)

print("[DailyRewardService] ready")
```

**Rules**: server UTC date only (never the client's local `os.time`); one claim per day guaranteed by `lastClaimDay`; broken streak if a day is skipped.
