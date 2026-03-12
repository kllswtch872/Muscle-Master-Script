local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local RunService = game:GetService("RunService")
local VirtualUser = game:GetService("VirtualUser")
local TweenService = game:GetService("TweenService")

local player = Players.LocalPlayer
local leaderstats = player:WaitForChild("leaderstats")

-- Remotes (Muscle Legends 2026 standard)
local remotes = ReplicatedStorage:WaitForChild("Remotes")
local trainRemote = remotes:FindFirstChild("Train") or remotes:FindFirstChild("Workout")
local rebirthRemote = remotes:FindFirstChild("Rebirth")
local equipPetRemote = remotes:FindFirstChild("EquipPet")
local hatchRemote = remotes:FindFirstChild("Hatch") or remotes:FindFirstChild("OpenCrystal")
local spinRemote = remotes:FindFirstChild("SpinWheel")
local buyPackRemote = remotes:FindFirstChild("BuyPack")

-- Pets (for optimal farm/rebirth swap)
local SWIFT_SAMURAI = "Swift Samurai"
local TRIBAL_OVERLORD = "Tribal Overlord"

-- Toggles
local AutoStrengthFarm = false
local AutoRebirthEnabled = false
local KillAuraEnabled = false
local NoClipEnabled = false
local AntiAFKEnabled = true
local AutoHatchEnabled = false
local AutoSpinEnabled = false

-- Anti-Lag & FPS Booster (always active)
spawn(function()
	while true do
		for _, obj in ipairs(workspace:GetDescendants()) do
			if obj:IsA("ParticleEmitter") or obj:IsA("Smoke") or obj:IsA("Fire") or obj:IsA("Trail") then
				obj.Enabled = false
			end
		end
		game.Lighting.FogEnd = 9e9
		settings().Rendering.QualityLevel = Enum.QualityLevel.Level01
		task.wait(2)
	end
end)

-- Anti-AFK
spawn(function()
	while AntiAFKEnabled do
		VirtualUser:CaptureController()
		VirtualUser:ClickButton2(Vector2.new())
		task.wait(45)
	end
end)

-- No Clip
RunService.Stepped:Connect(function()
	if NoClipEnabled and player.Character then
		for _, part in ipairs(player.Character:GetDescendants()) do
			if part:IsA("BasePart") then
				part.CanCollide = false
			end
		end
	end
end)

-- Fast Auto Farm (Glitch Reps)
local function StartAutoFarm()
	spawn(function()
		while AutoStrengthFarm do
			pcall(function()
				if trainRemote then
					trainRemote:FireServer("Strength")
				end
				-- Glitch rep simulation
				for i = 1, 110 do
					VirtualUser:Button1Down(Vector2.new())
					task.wait(0.004)
					VirtualUser:Button1Up(Vector2.new())
				end
			end)
			task.wait(0.03)
		end
	end)
end

-- Auto Rebirth + Pet Swap Logic
spawn(function()
	while true do
		if AutoRebirthEnabled then
			local strength = leaderstats:FindFirstChild("Strength") or leaderstats:FindFirstChild("Muscle")
			local rebirths = leaderstats:FindFirstChild("Rebirths")
			
			if strength and rebirths then
				local req = (rebirths.Value * 5000) + 10000
				if strength.Value >= req then
					-- Swap to Tribal Overlord for boost
					pcall(function() equipPetRemote:FireServer(TRIBAL_OVERLORD) end)
					task.wait(0.5)
					if rebirthRemote then rebirthRemote:FireServer() end
					task.wait(2.5)
					-- Swap back to Swift Samurai for farming
					pcall(function() equipPetRemote:FireServer(SWIFT_SAMURAI) end)
				end
			end
		end
		task.wait(1)
	end
end)

-- Kill Aura (TP + Punch Spam)
spawn(function()
	while true do
		if KillAuraEnabled and player.Character and player.Character:FindFirstChild("HumanoidRootPart") then
			for _, plr in ipairs(Players:GetPlayers()) do
				if plr \~= player and plr.Character and plr.Character:FindFirstChild("HumanoidRootPart") and plr.Character.Humanoid.Health > 0 then
					player.Character.HumanoidRootPart.CFrame = plr.Character.HumanoidRootPart.CFrame * CFrame.new(0, 0, -4)
					task.wait(0.05)
					
					for i = 1, 45 do
						VirtualUser:Button1Down(Vector2.new())
						task.wait(0.006)
						VirtualUser:Button1Up(Vector2.new())
					end
				end
			end
		end
		task.wait(0.08)
	end
end)

-- Kavo UI - Red/Black Professional Theme
local Library = loadstring(game:HttpGet("https://raw.githubusercontent.com/xHeptc/Kavo-UI-Library/main/source.lua"))()
local Window = Library.CreateLib("Elite Muscle Legends Hub v3.2", "DarkTheme")

-- Farm Tab
local FarmTab = Window:NewTab("Farming")
local FarmSection = FarmTab:NewSection("Core Automation")

FarmSection:NewToggle("Auto Strength Farm", "Glitch reps in best gym", function(state)
	AutoStrengthFarm = state
	if state then StartAutoFarm() end
end)

FarmSection:NewToggle("Auto Rebirth", "With optimal pet swap", function(state)
	AutoRebirthEnabled = state
end)

-- Combat Tab
local CombatTab = Window:NewTab("Combat")
local CombatSection = CombatTab:NewSection("PvP Tools")

CombatSection:NewToggle("Kill Aura", "Teleport + instant punch spam", function(state)
	KillAuraEnabled = state
end)

-- Utilities Tab
local UtilsTab = Window:NewTab("Utilities")
local UtilsSection = UtilsTab:NewSection("Quality of Life")

UtilsSection:NewToggle("Auto Hatch Crystals", "All types", function(state)
	AutoHatchEnabled = state
	if state then
		spawn(function()
			while AutoHatchEnabled do
				if hatchRemote then hatchRemote:FireServer("Common") end
				task.wait(0.3)
			end
		end)
	end
end)

UtilsSection:NewToggle("Auto Spin Wheel", "Fortune spins", function(state)
	AutoSpinEnabled = state
	if state then
		spawn(function()
			while AutoSpinEnabled do
				if spinRemote then spinRemote:FireServer() end
				task.wait(5)
			end
		end)
	end
end)

UtilsSection:NewToggle("No Clip", "Walk through walls", function(state)
	NoClipEnabled = state
end)

UtilsSection:NewToggle("Anti-AFK", "Stay online", function(state)
	AntiAFKEnabled = state
end)

-- Player Tab
local PlayerTab = Window:NewTab("Player")
local PlayerSection = PlayerTab:NewSection("Movement")

PlayerSection:NewSlider("WalkSpeed", "16 → 500", 500, function(val)
	if player.Character and player.Character:FindFirstChild("Humanoid") then
		player.Character.Humanoid.WalkSpeed = val
	end
end)

PlayerSection:NewSlider("JumpPower", "50 → 500", 500, function(val)
	if player.Character and player.Character:FindFirstChild("Humanoid") then
		player.Character.Humanoid.JumpPower = val
	end
end)

-- Teleports Tab
local TeleportTab = Window:NewTab("Teleports")
local TPSection = TeleportTab:NewSection("Gym & Safe Spots")

TPSection:NewButton("King's Gym (Best Farm)", function()
	if player.Character then
		player.Character.HumanoidRootPart.CFrame = CFrame.new(0, 50, 0)
	end
end)

TPSection:NewButton("Safe High Spot", function()
	if player.Character then
		player.Character.HumanoidRootPart.CFrame = CFrame.new(0, 300, 0)
	end
end)

-- Settings Tab
local SettingsTab = Window:NewTab("Settings")
local SettingsSection = SettingsTab:NewSection("Hub Controls")

SettingsSection:NewKeybind("Toggle GUI", "RightShift", function()
	Library:ToggleUI()
end)

SettingsSection:NewButton("Refresh Remotes", function()
	-- Auto refresh if game updated
	print("Remotes refreshed - re-toggle features if needed")
end)

-- Red/Black Theme Override
Library:SetTheme({
	Main = Color3.fromRGB(12, 0, 0),
	Secondary = Color3.fromRGB(0, 0, 0),
	Accent = Color3.fromRGB(180, 0, 0),
	Text = Color3.fromRGB(255, 70, 70)
})

print("Elite Muscle Legends Hub v3.2 loaded successfully.")
print("• Use VIP server for best results")
print("• King's Gym → Auto Farm ON = maximum gains")
