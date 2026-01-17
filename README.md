
local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local UIS = game:GetService("UserInputService")
local player = Players.LocalPlayer

local event = ReplicatedStorage:WaitForChild("AddObligation")

-- GUI
local gui = script.Parent
gui.ResetOnSpawn = false

-------------------------------------------------
-- HUB PRINCIPAL
-------------------------------------------------
local hub = Instance.new("Frame")
hub.Parent = gui
hub.Size = UDim2.fromScale(0.35, 0.4)
hub.Position = UDim2.fromScale(0.5, 0.5)
hub.AnchorPoint = Vector2.new(0.5, 0.5)
hub.BackgroundColor3 = Color3.fromRGB(170, 0, 0) -- vermelho
hub.BorderSizePixel = 0
hub.Active = true

local hubCorner = Instance.new("UICorner")
hubCorner.CornerRadius = UDim.new(0, 16)
hubCorner.Parent = hub

-------------------------------------------------
-- TÍTULO
-------------------------------------------------
local title = Instance.new("TextLabel")
title.Parent = hub
title.Size = UDim2.fromScale(1, 0.18)
title.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
title.BorderSizePixel = 0
title.Text = "DexterHub"
title.TextColor3 = Color3.fromRGB(255, 255, 255)
title.TextScaled = true
title.Font = Enum.Font.GothamBold

-------------------------------------------------
-- BOTÃO FECHAR (X)
-------------------------------------------------
local closeButton = Instance.new("TextButton")
closeButton.Parent = title
closeButton.Size = UDim2.fromScale(0.15, 1)
closeButton.Position = UDim2.fromScale(0.85, 0)
closeButton.Text = "X"
closeButton.TextScaled = true
closeButton.Font = Enum.Font.GothamBold
closeButton.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
closeButton.TextColor3 = Color3.fromRGB(255, 0, 0)
closeButton.BorderSizePixel = 0

-------------------------------------------------
-- BOTÃO AUTOFARM
-------------------------------------------------
local autofarmButton = Instance.new("TextButton")
autofarmButton.Parent = hub
autofarmButton.Size = UDim2.fromScale(0.7, 0.25)
autofarmButton.Position = UDim2.fromScale(0.5, 0.6)
autofarmButton.AnchorPoint = Vector2.new(0.5, 0.5)
autofarmButton.Text = "AutoFarm: OFF"
autofarmButton.TextScaled = true
autofarmButton.Font = Enum.Font.GothamBold
autofarmButton.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
autofarmButton.TextColor3 = Color3.fromRGB(255, 255, 255)
autofarmButton.BorderSizePixel = 0

local autoCorner = Instance.new("UICorner")
autoCorner.CornerRadius = UDim.new(0, 12)
autoCorner.Parent = autofarmButton

-------------------------------------------------
-- BOTÃO FLUTUANTE (P)
-------------------------------------------------
local openButton = Instance.new("TextButton")
openButton.Parent = gui
openButton.Size = UDim2.fromScale(0.08, 0.1)
openButton.Position = UDim2.fromScale(0.05, 0.5)
openButton.Text = "P"
openButton.TextScaled = true
openButton.Font = Enum.Font.GothamBold
openButton.BackgroundColor3 = Color3.fromRGB(170, 0, 0)
openButton.TextColor3 = Color3.fromRGB(255, 255, 255)
openButton.BorderSizePixel = 0
openButton.Visible = false
openButton.Active = true

local openCorner = Instance.new("UICorner")
openCorner.CornerRadius = UDim.new(1, 0)
openCorner.Parent = openButton

-------------------------------------------------
-- LÓGICA DO AUTOFARM
-------------------------------------------------
local autofarm = false

autofarmButton.MouseButton1Click:Connect(function()
	autofarm = not autofarm
	autofarmButton.Text = autofarm and "AutoFarm: ON" or "AutoFarm: OFF"
end)

task.spawn(function()
	while true do
		task.wait(2)
		if autofarm then
			event:FireServer(1)
		end
	end
end)

-------------------------------------------------
-- FECHAR / ABRIR HUB
-------------------------------------------------
closeButton.MouseButton1Click:Connect(function()
	hub.Visible = false
	openButton.Visible = true
end)

openButton.MouseButton1Click:Connect(function()
	hub.Visible = true
	openButton.Visible = false
end)

-------------------------------------------------
-- SISTEMA DE ARRASTAR (HUB + BOTÃO P)
-------------------------------------------------
local function makeDraggable(frame)
	local dragging = false
	local dragStart, startPos

	frame.InputBegan:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 then
			dragging = true
			dragStart = input.Position
			startPos = frame.Position
		end
	end)

	UIS.InputChanged:Connect(function(input)
		if dragging and input.UserInputType == Enum.UserInputType.MouseMovement then
			local delta = input.Position - dragStart
			frame.Position = UDim2.new(
				startPos.X.Scale,
				startPos.X.Offset + delta.X,
				startPos.Y.Scale,
				startPos.Y.Offset + delta.Y
			)
		end
	end)

	UIS.InputEnded:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 then
			dragging = false
		end
	end)
end

makeDraggable(hub)
makeDraggable(openButton)
