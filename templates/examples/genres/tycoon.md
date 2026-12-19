# Example — Complete Tycoon

## Tree added to the base (`references/04-architecture.md`)
```
ServerScriptService ▸ Server ▸ Services ▸ TycoonService (Script)
StarterPlayerScripts ▸ Client ▸ TycoonUI (LocalScript, plot upgrade buttons)
Workspace ▸ Plots ▸ Plot1..PlotN (per-player Model, buttons: Button1, Button2...)
```

## Systems
- **Plot**: assigned on `PlayerAdded`, freed on `PlayerRemoving` (owner server-side). Buying a machine = `BuyMachine` Remote (plot itemId) → server verifies: player's plot, machine not already bought, balance, distance to the button (≤ 12 studs) → debits via `EconomyService:Spend`, credits income into the profile (`tycoonOwned[plotIndex][machineId] = true`), save-ready.
- **Passive income**: server loop every 60s (or `task.spawn` per plot): `EconomyService:Add(player, "Coins", totalPerMinute, "tycoon_income")` with the server-re-read GamePass multiplier. Bounded by `MAX_CURRENCY`.
- **Collector**: server ProximityPrompt or server `Touched` zone — credit only if the player owns the plot and the server-stored amount > 0; empty the stock in the same sequence.
- **Rebirth/Prestige** (optional): data-driven growing cost, machine reset, permanent bonus stored in the versioned profile (`rebirthCount`, server-re-read multiplier).

## UI
- Standard HUD + `Income/min` line under Coins (formatted).
- Machine buttons **in the world** on the plot (BillboardGui: machine name + price + coin icon), big and promptable/clickable.
- Global upgrade shop = `templates/ui-specs/Shop.md` pattern.

## Key code (pattern to adapt in TycoonService)
```lua
-- Plot machine purchase — full validation
BuyMachine.OnServerEvent:Connect(function(player, machineId)
	if typeof(machineId) ~= "string" then return end
	local data = DataManager:Get(player)
	local plot = Plots[player] -- server table: plotIndex per player
	if not data or not plot or plot.Owner ~= player then return end
	local machine = MACHINES[machineId] -- server table: { price, incomePerMin, buttonPart }
	if not machine or data.tycoonOwned[machineId] then return end
	local hrp = player.Character and player.Character:FindFirstChild("HumanoidRootPart")
	if not hrp or (hrp.Position - machine.buttonPart.Position).Magnitude > 15 then return end
	if not EconomyService:Spend(player, "Coins", machine.price, "tycoon:" .. machineId) then return end
	data.tycoonOwned[machineId] = true
	DataManager:MarkDirty(player)
	EconomyService:PushData(player)
end)
```

## Specific checklist
- [ ] 2 clients: separate plots, independent incomes, no cross-crediting.
- [ ] Double-buy of the same button (spam): single debit.
- [ ] Disconnect/reconnect: machines and income restored from the profile.
