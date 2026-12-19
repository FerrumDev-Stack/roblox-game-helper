# SoundHelper — client sounds (click, buy, error, open)

**Studio destination**: `ReplicatedStorage ▸ RobloxGameHelper ▸ Shared ▸ SoundHelper` (ModuleScript, used by LocalScripts)

```lua
--!strict
-- SoundHelper.luau — REPLACE the audio ids with your game's (or free Roblox sounds).
local SoundHelper = {}

SoundHelper.Sounds = {
	Click = "rbxassetid://REPLACE_ME_CLICK",
	Open = "rbxassetid://REPLACE_ME_OPEN",
	Buy = "rbxassetid://REPLACE_ME_BUY",
	Error = "rbxassetid://REPLACE_ME_ERROR",
	Reward = "rbxassetid://REPLACE_ME_REWARD",
}

local function play(playerGui: PlayerGui, id: string, volume: number)
	if id == "" or string.find(id, "REPLACE_ME") then return end -- silent until replaced
	local sound = Instance.new("Sound")
	sound.SoundId = id
	sound.Volume = volume
	sound.Parent = playerGui
	sound:Play()
	game:GetService("Debris"):AddItem(sound, 3)
end

function SoundHelper.Click(playerGui: PlayerGui) play(playerGui, SoundHelper.Sounds.Click, 0.5) end
function SoundHelper.Open(playerGui: PlayerGui) play(playerGui, SoundHelper.Sounds.Open, 0.4) end
function SoundHelper.Buy(playerGui: PlayerGui) play(playerGui, SoundHelper.Sounds.Buy, 0.6) end
function SoundHelper.Error(playerGui: PlayerGui) play(playerGui, SoundHelper.Sounds.Error, 0.5) end
function SoundHelper.Reward(playerGui: PlayerGui) play(playerGui, SoundHelper.Sounds.Reward, 0.6) end

return SoundHelper
```

**Note**: play sounds from the player's client (`PlayerGui`) — never from the server for UI feedback.
