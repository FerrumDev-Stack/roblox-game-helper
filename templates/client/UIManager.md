# UIManager — one menu open at a time, tweened open/close

**Studio destination**: `StarterPlayer ▸ StarterPlayerScripts ▸ Client ▸ UIManager` (LocalScript, or ModuleScript if shared — see note below)

```lua
--!strict
-- UIManager.client.luau — central registry of windows. Other controllers register here.
local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local ROOT = ReplicatedStorage:WaitForChild("RobloxGameHelper")
local UIHelpers = require(ROOT:WaitForChild("Shared"):WaitForChild("UIHelpers"))

local UIManager = {}

local windows: { [string]: { frame: GuiObject, backdrop: Frame? } } = {}
local openName: string? = nil

function UIManager.Register(name: string, frame: GuiObject, backdrop: Frame?)
	windows[name] = { frame = frame, backdrop = backdrop }
	frame.Visible = false
	if backdrop then backdrop.Visible = false end
end

function UIManager.Open(name: string)
	local entry = windows[name]
	if not entry then return end
	if openName and openName ~= name then
		UIManager.Close(openName, true)
	end
	openName = name
	if entry.backdrop then entry.backdrop.Visible = true end
	UIHelpers.PopIn(entry.frame)
end

function UIManager.Close(name: string, instant: boolean?)
	local entry = windows[name]
	if not entry then return end
	if openName == name then openName = nil end
	if instant then
		entry.frame.Visible = false
		if entry.backdrop then entry.backdrop.Visible = false end
	else
		UIHelpers.PopOut(entry.frame, function()
			if entry.backdrop then entry.backdrop.Visible = false end
		end)
	end
end

function UIManager.Toggle(name: string)
	if openName == name then
		UIManager.Close(name)
	else
		UIManager.Open(name)
	end
end

function UIManager.IsOpen(name: string): boolean
	return openName == name
end

return UIManager
```

> **Studio adaptation**: if several LocalScripts must share the registry, make this a **ModuleScript** `UIManager` in `StarterPlayerScripts/Client/` and `require` it from each controller. The code above stays identical.
