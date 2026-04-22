--// SERVIÇOS
local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local RunService = game:GetService("RunService")

local player = Players.LocalPlayer

--// VARIÁVEIS
local char, humanoid, root
local flying = false
local flySpeed = 100
local speed = 16
local infJump = false
local savedPositions = {nil,nil,nil}

--// SETUP PERSONAGEM
local function setup(c)
	char = c
	humanoid = char:WaitForChild("Humanoid")
	root = char:WaitForChild("HumanoidRootPart")
end

setup(player.Character or player.CharacterAdded:Wait())
player.CharacterAdded:Connect(setup)

--// GUI
local gui = Instance.new("ScreenGui", player.PlayerGui)
gui.ResetOnSpawn = false

local frame = Instance.new("Frame", gui)
frame.Size = UDim2.new(0, 330, 0, 380)
frame.Position = UDim2.new(0.3,0,0.3,0)
frame.BackgroundColor3 = Color3.fromRGB(18,18,22)
frame.Active = true
frame.Draggable = true
Instance.new("UICorner", frame)

-- TITULO
local title = Instance.new("TextLabel", frame)
title.Size = UDim2.new(1,0,0,35)
title.BackgroundTransparency = 1
title.Text = "💎 UNIT PANEL"
title.TextColor3 = Color3.fromRGB(0,170,255)
title.Font = Enum.Font.GothamBold
title.TextSize = 18

-- MINIMIZAR
local minimize = Instance.new("TextButton", frame)
minimize.Size = UDim2.new(0,30,0,30)
minimize.Position = UDim2.new(1,-35,0,5)
minimize.Text = "-"

local bubble = Instance.new("TextButton", gui)
bubble.Size = UDim2.new(0,50,0,50)
bubble.Position = UDim2.new(0.05,0,0.5,0)
bubble.Text = "💎"
bubble.Visible = false
bubble.Active = true
bubble.Draggable = true

minimize.MouseButton1Click:Connect(function()
	frame.Visible = false
	bubble.Visible = true
end)

bubble.MouseButton1Click:Connect(function()
	frame.Visible = true
	bubble.Visible = false
end)

--// TELEPORT / SAVE
for i = 1,3 do
	local save = Instance.new("TextButton", frame)
	save.Size = UDim2.new(0, 90, 0, 28)
	save.Position = UDim2.new(0, 15, 0, 45 + (i*35))
	save.Text = "Salvar "..i

	local tp = Instance.new("TextButton", frame)
	tp.Size = UDim2.new(0, 90, 0, 28)
	tp.Position = UDim2.new(0, 115, 0, 45 + (i*35))
	tp.Text = "TP "..i

	save.MouseButton1Click:Connect(function()
		if root then savedPositions[i] = root.CFrame end
	end)

	tp.MouseButton1Click:Connect(function()
		if root and savedPositions[i] then
			root.CFrame = savedPositions[i]
		end
	end)
end

--// FLY REAL (CFRAME)
local flyBtn = Instance.new("TextButton", frame)
flyBtn.Size = UDim2.new(0,140,0,30)
flyBtn.Position = UDim2.new(0,15,0,170)
flyBtn.Text = "FLY OFF"

local flyConn

flyBtn.MouseButton1Click:Connect(function()
	flying = not flying
	flyBtn.Text = flying and "FLY ON" or "FLY OFF"

	if flying then
		humanoid.PlatformStand = true

		flyConn = RunService.RenderStepped:Connect(function(dt)
			if not root then return end

			local cam = workspace.CurrentCamera
			local dir = Vector3.zero

			if UIS:IsKeyDown(Enum.KeyCode.W) then dir += cam.CFrame.LookVector end
			if UIS:IsKeyDown(Enum.KeyCode.S) then dir -= cam.CFrame.LookVector end
			if UIS:IsKeyDown(Enum.KeyCode.A) then dir -= cam.CFrame.RightVector end
			if UIS:IsKeyDown(Enum.KeyCode.D) then dir += cam.CFrame.RightVector end
			if UIS:IsKeyDown(Enum.KeyCode.Space) then dir += Vector3.new(0,1,0) end
			if UIS:IsKeyDown(Enum.KeyCode.LeftControl) then dir -= Vector3.new(0,1,0) end

			if dir.Magnitude > 0 then
				dir = dir.Unit
				root.CFrame = root.CFrame + (dir * flySpeed * dt)
			end
		end)

	else
		if flyConn then flyConn:Disconnect() end
		humanoid.PlatformStand = false
	end
end)

--// FLY SPEED (1–1000)
local flySpeedBtn = Instance.new("TextButton", frame)
flySpeedBtn.Size = UDim2.new(0,200,0,28)
flySpeedBtn.Position = UDim2.new(0,15,0,210)
flySpeedBtn.Text = "Fly Speed: 100"

flySpeedBtn.MouseButton1Click:Connect(function()
	flySpeed += 100
	if flySpeed > 1000 then flySpeed = 100 end
	flySpeedBtn.Text = "Fly Speed: "..flySpeed
end)

--// INF JUMP
local infBtn = Instance.new("TextButton", frame)
infBtn.Size = UDim2.new(0,140,0,30)
infBtn.Position = UDim2.new(0,170,0,170)
infBtn.Text = "INF JUMP OFF"

infBtn.MouseButton1Click:Connect(function()
	infJump = not infJump
	infBtn.Text = infJump and "INF JUMP ON" or "INF JUMP OFF"
end)

UIS.JumpRequest:Connect(function()
	if infJump and humanoid then
		humanoid:ChangeState(Enum.HumanoidStateType.Jumping)
	end
end)

--// WALK SPEED (1–1000)
local speedBtn = Instance.new("TextButton", frame)
speedBtn.Size = UDim2.new(0,200,0,28)
speedBtn.Position = UDim2.new(0,15,0,250)
speedBtn.Text = "Speed: 16"

speedBtn.MouseButton1Click:Connect(function()
	speed += 100
	if speed > 1000 then speed = 100 end
	if humanoid then humanoid.WalkSpeed = speed end
	speedBtn.Text = "Speed: "..speed
end)
