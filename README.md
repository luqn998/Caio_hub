-- Checa se já existe GUI
if game.CoreGui:FindFirstChild("Caio_Tp") then
    game.CoreGui.Caio_Tp:Destroy()
end

local player = game.Players.LocalPlayer
local camera = workspace.CurrentCamera

-- ScreenGui principal
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "Caio_Tp"
ScreenGui.Parent = game.CoreGui

-- Ícone de abrir menu
local openButton = Instance.new("TextButton")
openButton.Size = UDim2.new(0, 150, 0, 45)
openButton.Position = UDim2.new(0, 20, 0, 120)
openButton.BackgroundColor3 = Color3.fromRGB(50,0,80)
openButton.Text = "- Abrir Menu"
openButton.TextColor3 = Color3.fromRGB(255, 255, 255)
openButton.Font = Enum.Font.GothamBold
openButton.TextSize = 18
openButton.Parent = ScreenGui
Instance.new("UICorner", openButton).CornerRadius = UDim.new(0, 8)

-- Frame principal
local Frame = Instance.new("Frame")
Frame.Size = UDim2.new(0, 350, 0, 300)
Frame.Position = UDim2.new(0.5, -175, 0.5, -150)
Frame.BackgroundColor3 = Color3.fromRGB(60,0,90) -- Roxo Vegeta
Frame.Active = true
Frame.Draggable = true
Frame.Visible = false
Frame.Parent = ScreenGui
Instance.new("UICorner", Frame).CornerRadius = UDim.new(0, 12)

-- Toggle menu
openButton.MouseButton1Click:Connect(function()
    Frame.Visible = not Frame.Visible
end)

-- Variáveis
local positions, clickCount, anchored, cameraConnection = {}, 0, false, nil

-- Proteção Kick/Disconnect
do
    local mt = getrawmetatable(game)
    setreadonly(mt, false)

    local oldNamecall = mt.__namecall
    mt.__namecall = newcclosure(function(self, ...)
        local method = getnamecallmethod()
        if method:lower() == "kick" or method:lower() == "disconnect" then
            warn("[Caio_Tp] Protegido!")
            return nil
        end
        return oldNamecall(self, ...)
    end)

    local oldIndex = mt.__index
    mt.__index = newcclosure(function(t, k)
        if tostring(k):lower() == "kick" then
            return function() warn("[Caio_Tp] Kick bloqueado (index)") end
        end
        return oldIndex(t, k)
    end)

    setreadonly(mt, true)
end

-- Anti-death / anti-reset
local function antiKickAntiDeath()
    local function setupCharacter(char)
        local hrp = char:WaitForChild("HumanoidRootPart")
        local hum = char:WaitForChild("Humanoid")
        hum.HealthChanged:Connect(function()
            if hum.Health < hum.MaxHealth then
                hum.Health = hum.MaxHealth
            end
        end)
        game:GetService("RunService").Stepped:Connect(function()
            if anchored and hrp then hrp.Anchored = true end
        end)
    end
    if player.Character then setupCharacter(player.Character) end
    player.CharacterAdded:Connect(setupCharacter)
end
antiKickAntiDeath()

-- Função para criar botões
local function createButton(text, posY, color)
    local button = Instance.new("TextButton")
    button.Size = UDim2.new(0, 300, 0, 45)
    button.Position = UDim2.new(0, 25, 0, posY)
    button.BackgroundColor3 = color or Color3.fromRGB(120,0,200)
    button.Text = text
    button.TextColor3 = Color3.fromRGB(255,255,255)
    button.Font = Enum.Font.GothamBold
    button.TextSize = 18
    button.Parent = Frame
    Instance.new("UICorner", button).CornerRadius = UDim.new(0, 10)
    return button
end

-- Botões
local b1 = createButton("📍 Marcar Posiciones", 20, Color3.fromRGB(120,0,200))
b1.MouseButton1Click:Connect(function()
    clickCount += 1
    if clickCount <= 6 then
        table.insert(positions, player.Character.HumanoidRootPart.Position)
        b1.Text = "📍 Posición "..clickCount.." marcada"
    else
        b1.Text = "⚠️ Máx 6 posiciones"
    end
end)

local b2 = createButton("⚡ TP Instantáneo", 80, Color3.fromRGB(200,0,200))
b2.MouseButton1Click:Connect(function()
    local hrp = player.Character and player.Character:FindFirstChild("HumanoidRootPart")
    if not hrp then return end

    -- Desativa o âncora automaticamente
    if anchored then
        anchored = false
        hrp.Anchored = false
        b4.Text = "⛓ Âncora Desactivada"
        camera.CameraType = Enum.CameraType.Custom
        if cameraConnection then
            cameraConnection:Disconnect()
            cameraConnection = nil
        end
    end

    -- Teleportar para cada posição
    for _, pos in ipairs(positions) do
        if player.Character and player.Character:FindFirstChild("HumanoidRootPart") then
            player.Character.HumanoidRootPart.CFrame = CFrame.new(pos)
            wait(0.05)
        end
    end
end)

local b3 = createButton("🗑 Eliminar Posiciones", 140, Color3.fromRGB(150,0,200))
b3.MouseButton1Click:Connect(function()
    positions, clickCount = {}, 0
    b1.Text = "📍 Marcar Posiciones"
end)

local b4 = createButton("⛓ Âncora", 200, Color3.fromRGB(180,0,220))
b4.MouseButton1Click:Connect(function()
    local hrp = player.Character and player.Character:FindFirstChild("HumanoidRootPart")
    if not hrp then return end

    anchored = not anchored
    hrp.Anchored = anchored

    if anchored then
        b4.Text = "⛓ Âncora Activa"
        camera.CameraType = Enum.CameraType.Scriptable
        cameraConnection = game:GetService("RunService").RenderStepped:Connect(function()
            camera.CFrame = hrp.CFrame * CFrame.new(0,5,10)
        end)
    else
        b4.Text = "⛓ Âncora Desactivada"
        camera.CameraType = Enum.CameraType.Custom
        if cameraConnection then
            cameraConnection:Disconnect()
            cameraConnection = nil
        end
    end
end)
