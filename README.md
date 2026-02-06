-- 🌧️ CHUVA FORTE DUPLA (2x) SEM FOG / SEM NEBLINA

local RunService = game:GetService("RunService")
local Lighting = game:GetService("Lighting")
local Debris = game:GetService("Debris")
local TweenService = game:GetService("TweenService")

local camera = workspace.CurrentCamera

-- =====================
-- LIMPA FOG / NEBLINA
-- =====================
Lighting.FogStart = 0
Lighting.FogEnd = 1e9

for _, v in ipairs(Lighting:GetChildren()) do
	if v:IsA("Atmosphere") or v:IsA("Sky") then
		v:Destroy()
	end
end

Lighting.Brightness = 1
Lighting.ExposureCompensation = -0.2

-- =====================
-- CÉU CINZA NUBLADO (SEM FOG)
-- =====================
local sky = Instance.new("Sky")
sky.SkyboxBk = "rbxassetid://48015300"
sky.SkyboxDn = "rbxassetid://48015387"
sky.SkyboxFt = "rbxassetid://48015324"
sky.SkyboxLf = "rbxassetid://48015370"
sky.SkyboxRt = "rbxassetid://48015356"
sky.SkyboxUp = "rbxassetid://48015342"
sky.SunAngularSize = 0
sky.StarCount = 0
sky.Parent = Lighting

-- =====================
-- CONFIG CHUVA
-- =====================
local AREA = 120
local HEIGHT = 100

local NEAR_DROPS = 650
local FAR_DROPS = 650

local NEAR_SPEED = 540
local FAR_SPEED = 380

local SPLASH_RATE = 0.02

-- =====================
-- SPLASH
-- =====================
local function splash(pos)
	local p = Instance.new("Part")
	p.Anchored = true
	p.CanCollide = false
	p.CastShadow = false
	p.Material = Enum.Material.SmoothPlastic
	p.Color = Color3.fromRGB(230,230,230)
	p.Transparency = 0.25
	p.Size = Vector3.new(0.35, 0.02, 0.35)
	p.CFrame = CFrame.new(pos)
	p.Parent = workspace

	TweenService:Create(
		p,
		TweenInfo.new(0.15, Enum.EasingStyle.Quad),
		{ Size = Vector3.new(1.2, 0.02, 1.2), Transparency = 1 }
	):Play()

	Debris:AddItem(p, 0.18)
end

-- =====================
-- GOTAS
-- =====================
local function createDrops(count, sizeY, transparency)
	local t = table.create(count)
	for i = 1, count do
		local d = Instance.new("Part")
		d.Size = Vector3.new(0.03, sizeY, 0.03)
		d.Color = Color3.fromRGB(230,230,230)
		d.Material = Enum.Material.SmoothPlastic
		d.Transparency = transparency
		d.Anchored = true
		d.CanCollide = false
		d.CastShadow = false
		d.Parent = workspace
		t[i] = d
	end
	return t
end

local nearDrops = createDrops(NEAR_DROPS, 3.6, 0.5)
local farDrops  = createDrops(FAR_DROPS, 2.8, 0.65)

-- =====================
-- RESET
-- =====================
local function resetDrop(drop, camPos)
	drop.Position = camPos + Vector3.new(
		math.random(-AREA, AREA),
		math.random(HEIGHT * 0.5, HEIGHT),
		math.random(-AREA, AREA)
	)
end

-- =====================
-- LOOP ÚNICO
-- =====================
local splashTimer = 0

RunService.RenderStepped:Connect(function(dt)
	local camPos = camera.CFrame.Position
	splashTimer += dt

	for _, d in ipairs(nearDrops) do
		d.Position -= Vector3.new(0, NEAR_SPEED * dt, 0)
		if d.Position.Y < camPos.Y - 10 then
			resetDrop(d, camPos)
		end
	end

	for _, d in ipairs(farDrops) do
		d.Position -= Vector3.new(0, FAR_SPEED * dt, 0)
		if d.Position.Y < camPos.Y - 10 then
			resetDrop(d, camPos)
		end
	end

	if splashTimer >= SPLASH_RATE then
		splashTimer = 0
		for i = 1, 2 do
			splash(camPos + Vector3.new(
				math.random(-AREA, AREA),
				-6,
				math.random(-AREA, AREA)
			))
		end
	end
end)

print("🌧️ Chuva forte ativa — SEM fog / SEM neblina")
