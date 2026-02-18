local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UIS = game:GetService("UserInputService")

local player = Players.LocalPlayer
local camera = workspace.CurrentCamera

-- ================= GUI =================
local gui = Instance.new("ScreenGui")
gui.Parent = player:WaitForChild("PlayerGui")

local main = Instance.new("Frame", gui)
main.Size = UDim2.fromOffset(380,340)
main.Position = UDim2.fromScale(0.5,0.5)
main.AnchorPoint = Vector2.new(0.5,0.5)
main.BackgroundColor3 = Color3.fromRGB(15,15,15)
main.Active = true
main.Draggable = true
Instance.new("UICorner", main).CornerRadius = UDim.new(0,20)

local title = Instance.new("TextLabel", main)
title.Size = UDim2.fromOffset(300,50)
title.Position = UDim2.fromOffset(10,5)
title.BackgroundTransparency = 1
title.Text = "SOUSA SCRIPTS"
title.TextColor3 = Color3.fromRGB(180,0,255)
title.Font = Enum.Font.GothamBlack
title.TextScaled = true

local minimize = Instance.new("TextButton", main)
minimize.Size = UDim2.fromOffset(50,40)
minimize.Position = UDim2.fromOffset(320,10)
minimize.Text = "-"
minimize.Font = Enum.Font.GothamBlack
minimize.TextScaled = true
minimize.BackgroundColor3 = Color3.fromRGB(30,30,30)
minimize.TextColor3 = Color3.fromRGB(180,0,255)
Instance.new("UICorner", minimize).CornerRadius = UDim.new(0,12)

local content = Instance.new("Frame", main)
content.Position = UDim2.fromOffset(0,60)
content.Size = UDim2.fromOffset(380,280)
content.BackgroundTransparency = 1

local function createButton(text, y)
	local btn = Instance.new("TextButton", content)
	btn.Size = UDim2.fromOffset(330,45)
	btn.Position = UDim2.fromOffset(25,y)
	btn.Text = text
	btn.Font = Enum.Font.GothamBold
	btn.TextScaled = true
	btn.BackgroundColor3 = Color3.fromRGB(30,30,30)
	btn.TextColor3 = Color3.fromRGB(255,255,255)
	Instance.new("UICorner", btn).CornerRadius = UDim.new(0,15)
	return btn
end

local aimbotBtn = createButton("AIM: OFF",10)
local espBtn = createButton("ESP: OFF",60)
local fovBtn = createButton("FOV: OFF",110)

-- Slider
local sliderFrame = Instance.new("Frame", content)
sliderFrame.Size = UDim2.fromOffset(330,20)
sliderFrame.Position = UDim2.fromOffset(25,170)
sliderFrame.BackgroundColor3 = Color3.fromRGB(40,40,40)
Instance.new("UICorner", sliderFrame).CornerRadius = UDim.new(1,0)

local fill = Instance.new("Frame", sliderFrame)
fill.Size = UDim2.fromScale(0.5,1) -- Valor inicial FOV 150
fill.BackgroundColor3 = Color3.fromRGB(0,255,0)
Instance.new("UICorner", fill).CornerRadius = UDim.new(1,0)

local fovText = Instance.new("TextLabel", content)
fovText.Position = UDim2.fromOffset(25,200)
fovText.Size = UDim2.fromOffset(330,30)
fovText.BackgroundTransparency = 1
fovText.Text = "FOV: 150"
fovText.TextColor3 = Color3.fromRGB(255,255,255)
fovText.Font = Enum.Font.GothamBold
fovText.TextScaled = true

-- Círculo FOV
local circle = Instance.new("Frame", gui)
circle.AnchorPoint = Vector2.new(0.5,0.5)
circle.Position = UDim2.fromScale(0.5,0.5)
circle.Size = UDim2.fromOffset(300,300)
circle.BackgroundTransparency = 1
circle.Visible = false
Instance.new("UICorner", circle).CornerRadius = UDim.new(1,0)
local stroke = Instance.new("UIStroke", circle)
stroke.Color = Color3.fromRGB(0,255,0)
stroke.Thickness = 2

-- ================= VARIÁVEIS =================
local aimbotOn = false
local espOn = false
local fovOn = false
local FOV = 150
local minFOV = 50
local maxFOV = 200
local boxes = {}

-- ================= FUNÇÕES =================
local function getClosestNPC()
	local closest
	local shortest = FOV

	for _, m in pairs(workspace:GetChildren()) do
		local hum = m:FindFirstChild("Humanoid")
		local head = m:FindFirstChild("Head")
		if hum and head and hum.Health > 0 and not Players:GetPlayerFromCharacter(m) then
			local pos, onScreen = camera:WorldToViewportPoint(head.Position)
			if onScreen then
				local dist = (Vector2.new(pos.X,pos.Y) - Vector2.new(camera.ViewportSize.X/2,camera.ViewportSize.Y/2)).Magnitude
				if dist < shortest then
					shortest = dist
					closest = m
				end
			end
		end
	end
	return closest
end

-- ================= ESP =================
local function criarBox(npc)
	if boxes[npc] then return end
	if not npc:FindFirstChild("HumanoidRootPart") then return end

	local box = Instance.new("BoxHandleAdornment")
	box.Name = "NPCBox"
	box.Adornee = npc:FindFirstChild("HumanoidRootPart")
	box.AlwaysOnTop = true
	box.ZIndex = 10
	box.Size = npc:GetExtentsSize()
	box.Transparency = 0.5
	box.Color3 = Color3.fromRGB(255,0,0)
	box.Parent = npc

	boxes[npc] = box
end

local function removerBox(npc)
	if boxes[npc] then
		boxes[npc]:Destroy()
		boxes[npc] = nil
	end
end

local function atualizarESP()
	for _, npc in pairs(workspace:GetChildren()) do
		local hum = npc:FindFirstChildOfClass("Humanoid")
		if hum and hum.Health > 0 and not Players:GetPlayerFromCharacter(npc) then
			if espOn then
				criarBox(npc)
			else
				removerBox(npc)
			end
		end
	end
end

workspace.ChildAdded:Connect(function(child)
	task.wait(0.5)
	if espOn then
		atualizarESP()
	end
end)

-- ================= BOTÕES =================
aimbotBtn.MouseButton1Click:Connect(function()
	aimbotOn = not aimbotOn
	aimbotBtn.Text = aimbotOn and "AIM: ON" or "AIM: OFF"
end)

espBtn.MouseButton1Click:Connect(function()
	espOn = not espOn
	espBtn.Text = espOn and "ESP: ON" or "ESP: OFF"
	atualizarESP()
end)

fovBtn.MouseButton1Click:Connect(function()
	fovOn = not fovOn
	fovBtn.Text = fovOn and "FOV: ON" or "FOV: OFF"
	circle.Visible = fovOn
end)

-- ================= LOCK-ON =================
RunService.RenderStepped:Connect(function()
	if aimbotOn then
		local npc = getClosestNPC()
		if npc and npc:FindFirstChild("Head") then
			camera.CFrame = CFrame.new(camera.CFrame.Position, npc.Head.Position)
		end
	end
end)

-- ================= SLIDER =================
local dragging = false
local function updateSlider(xPos)
	local pos = (xPos - sliderFrame.AbsolutePosition.X) / sliderFrame.AbsoluteSize.X
	pos = math.clamp(pos, 0, 1)
	fill.Size = UDim2.fromScale(pos, 1)

	FOV = math.floor(minFOV + (maxFOV - minFOV) * pos)
	fovText.Text = "FOV: "..FOV
	circle.Size = UDim2.fromOffset(FOV*2, FOV*2)
end

sliderFrame.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1
	or input.UserInputType == Enum.UserInputType.Touch then
		dragging = true
		updateSlider(input.Position.X)
	end
end)

UIS.InputChanged:Connect(function(input)
	if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
		updateSlider(input.Position.X)
	end
end)

UIS.InputEnded:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
		dragging = false
	end
end)

-- ================= MINIMIZAR =================
local minimized = false
minimize.MouseButton1Click:Connect(function()
	minimized = not minimized
	if minimized then
		content.Visible = false
		main.Size = UDim2.fromOffset(380,60)
		minimize.Text = "+"
	else
		content.Visible = true
		main.Size = UDim2.fromOffset(380,340)
		minimize.Text = "-"
	end
end)
