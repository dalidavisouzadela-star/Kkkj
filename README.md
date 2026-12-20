local RS = game:GetService("RunService")
local player = game.Players.LocalPlayer
local bombado = false

local gui = Instance.new("ScreenGui")
gui.ResetOnSpawn = false
gui.Parent = player:WaitForChild("PlayerGui")

local function botao(texto, y)
	local b = Instance.new("TextButton")
	b.Size = UDim2.fromOffset(90, 90)
	b.Position = UDim2.new(1, -110, 1, y)
	b.Text, b.TextScaled, b.Parent = texto, true, gui
	Instance.new("UICorner", b).CornerRadius = UDim.new(1, 0)
	return b
end

local b1, b2 = botao("BOMBADO", -230), botao("VARADA", -120)
local function toque(i) return i.UserInputType == Enum.UserInputType.Touch end
b1.InputBegan:Connect(function(i) if toque(i) then bombado = true end end)
b1.InputEnded:Connect(function(i) if toque(i) then bombado = false end end)

b2.Activated:Connect(function() -- varada: um toque
	local r = player.Character and player.Character:FindFirstChild("HumanoidRootPart")
	if r then r.AssemblyLinearVelocity = r.CFrame.LookVector * 80 + Vector3.new(0, r.AssemblyLinearVelocity.Y, 0) end
end)

RS.Heartbeat:Connect(function() -- bombado: pula sozinho enquanto segura
	local h = player.Character and player.Character:FindFirstChildOfClass("Humanoid")
	if bombado and h and h.FloorMaterial ~= Enum.Material.Air then h.Jump = true end
end)
