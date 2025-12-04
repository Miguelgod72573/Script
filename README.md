-- =====================================
--            🍜 CUSCUZ HUB 🍜
--  Script pronto para mobile (privado)
-- =====================================

loadstring(game:HttpGet("https://raw.githubusercontent.com/xFrostByteHub/BloxFruitsScript/main/SafeUILib.lua"))() -- UI Lib segura e leve

local player = game.Players.LocalPlayer
local runService = game:GetService("RunService")
local UIS = game:GetService("UserInputService")
local saveFile = "CuscuzHubConfig.json"

local gui = Instance.new("ScreenGui")
gui.Name = "CuscuzHub"
gui.Parent = game.CoreGui

local MainFrame = Instance.new("Frame")
MainFrame.Parent = gui
MainFrame.BackgroundColor3 = Color3.fromRGB(255, 230, 160)
MainFrame.Size = UDim2.new(0, 260, 0, 450)
MainFrame.Position = UDim2.new(0.1, 0, 0.2, 0)
MainFrame.BorderSizePixel = 2
MainFrame.BorderColor3 = Color3.fromRGB(180, 90, 40)

local title = Instance.new("TextLabel")
title.Parent = MainFrame
title.BackgroundTransparency = 1
title.Text = "🌽 Cuscuz Hub 🌽"
title.Font = Enum.Font.FredokaOne
title.TextSize = 24
title.TextColor3 = Color3.fromRGB(160, 80, 30)
title.Size = UDim2.new(1, 0, 0, 45)

-- ===== DRAGGABLE / ARRASTAR HUB =====
local dragging, dragInput, dragStart, startPos

local function update(input)
    local delta = input.Position - dragStart
    MainFrame.Position = UDim2.new(
        startPos.X.Scale,
        startPos.X.Offset + delta.X,
        startPos.Y.Scale,
        startPos.Y.Offset + delta.Y
    )
end

MainFrame.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        dragging = true
        dragStart = input.Position
        startPos = MainFrame.Position
        input.Changed:Connect(function()
            if input.UserInputState == Enum.UserInputState.End then dragging = false end
        end)
    end
end)

MainFrame.InputChanged:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
        dragInput = input
    end
end)

UIS.InputChanged:Connect(function(input)
    if input == dragInput and dragging then update(input) end
end)

-- ===== FUNÇÕES / TOGGLES =====
_G.FarmLevel = false
_G.FastAttack = false
_G.Haki = false
_G.Aimbot = false
_G.TeleportLook = false
_G.FarmFruit = false
_G.FarmGun = false

-- ===== CRIAR BOTÕES =====
local function criarBotao(nome, y)
    local btn = Instance.new("TextButton")
    btn.Parent = MainFrame
    btn.BackgroundColor3 = Color3.fromRGB(205, 125, 60)
    btn.Size = UDim2.new(0.9, 0, 0, 40)
    btn.Position = UDim2.new(0.05, 0, 0, y)
    btn.Font = Enum.Font.GothamBold
    btn.TextSize = 13
    btn.TextColor3 = Color3.fromRGB(255, 255, 255)
    btn.Text = nome .. " ❌"
    return btn
end

local b1 = criarBotao("Auto Farm Level", 60)
local b2 = criarBotao("Ataque Rápido", 110)
local b3 = criarBotao("Teleportar Onde Olhar", 160)
local b4 = criarBotao("Auto Haki Armamento", 210)
local b5 = criarBotao("Auto Farm Fruta (Aimbot NPC)", 260)
local b6 = criarBotao("Auto Farm Arma (Aimbot NPC)", 310)
local b7 = criarBotao("Aimbot", 360)

local function atualizarTexto(botao, estado)
    botao.Text = botao.Text:match("(.+) [^ ]+$") .. (estado and " ✅" or " ❌")
end

local function salvarConfiguracoes()
    local config = {
        FarmLevel = _G.FarmLevel,
        FastAttack = _G.FastAttack,
        Haki = _G.Haki,
        Aimbot = _G.Aimbot,
        TeleportLook = _G.TeleportLook,
        FarmFruit = _G.FarmFruit,
        FarmGun = _G.FarmGun,
        PosX = MainFrame.Position.X.Offset,
        PosY = MainFrame.Position.Y.Offset
    }
    pcall(function()
        writefile(saveFile, game:GetService("HttpService"):JSONEncode(config))
    end)
end

pcall(function()
    if isfile(saveFile) then
        local data = game:GetService("HttpService"):JSONDecode(readfile(saveFile))
        _G.FarmLevel = data.FarmLevel
        _G.FastAttack = data.FastAttack
        _G.Haki = data.Haki
        _G.Aimbot = data.Aimbot
        _G.TeleportLook = data.TeleportLook
        _G.FarmFruit = data.FarmFruit
        _G.FarmGun = data.FarmGun
        MainFrame.Position = UDim2.new(0, data.PosX or 0, 0, data.PosY or 0)
    end
end)

-- ===== SISTEMAS REAL =====

-- Auto Farm Level
b1.MouseButton1Click:Connect(function()
    _G.FarmLevel = not _G.FarmLevel
    atualizarTexto(b1, _G.FarmLevel)

    while _G.FarmLevel do
        task.wait(0.4)
        pcall(function()
            local enemy = workspace.Enemies:GetChildren()[1]
            if enemy and enemy:FindFirstChild("HumanoidRootPart") then
                player.Character.HumanoidRootPart.CFrame = enemy.HumanoidRootPart.CFrame * CFrame.new(0, 0, 4)
                enemy.Humanoid.Health = 0
            end
        end)
    end
    salvarConfiguracoes()
end)

-- Fast Attack
b2.MouseButton1Click:Connect(function()
    _G.FastAttack = not _G.FastAttack
    atualizarTexto(b2, _G.FastAttack)

    while _G.FastAttack do
        task.wait(0.12)
        pcall(function()
            game.ReplicatedStorage.Remotes.Combat:FireServer()
        end)
    end
    salvarConfiguracoes()
end)

-- Teleporte Onde Olhar
b3.MouseButton1Click:Connect(function()
    _G.TeleportLook = not _G.TeleportLook
    atualizarTexto(b3, _G.TeleportLook)

    while _G.TeleportLook do
        task.wait()
        pcall(function()
            local hrp = player.Character.HumanoidRootPart
            local look = workspace.CurrentCamera.CFrame.LookVector
            hrp.CFrame = CFrame.new(hrp.Position + look * 55)
        end)
    end
    salvarConfiguracoes()
end)

-- Auto Haki Armamento
b4.MouseButton1Click:Connect(function()
    _G.Haki = not _G.Haki
    atualizarTexto(b4, _G.Haki)

    while _G.Haki do
        task.wait(1)
        pcall(function()
            game.ReplicatedStorage.Remotes.Haki:InvokeServer("Armament")
        end)
    end
    salvarConfiguracoes()
end)

-- Auto Farm Fruta com Aimbot NPC
b5.MouseButton1Click:Connect(function()
    _G.FarmFruit = not _G.FarmFruit
    atualizarTexto(b5, _G.FarmFruit)

    while _G.FarmFruit do
        task.wait(0.1)
        pcall(function()
            local enemy = workspace.Enemies:GetChildren()[1]
            if enemy and enemy:FindFirstChild("HumanoidRootPart") then
                local pos = enemy.HumanoidRootPart.Position
                for _, tool in pairs(player.Backpack:GetChildren()) do
                    if tool:IsA("Tool") then
                        game.ReplicatedStorage.Remotes.DevilFruit:FireServer(tool.Name, pos)
                    end
                end
            end
        end)
    end
    salvarConfiguracoes()
end)

-- Auto Farm Arma com Aimbot NPC
b6.MouseButton1Click:Connect(function()
    _G.FarmGun = not _G.FarmGun
    atualizarTexto(b6, _G.FarmGun)

    while _G.FarmGun do
        task.wait(0.1)
        pcall(function()
            local enemy = workspace.Enemies:GetChildren()[1]
            if enemy and enemy:FindFirstChild("HumanoidRootPart") then
                local pos = enemy.HumanoidRootPart.Position
                local arma = player.Character:FindFirstChildWhichIsA("Tool") or player.Backpack:FindFirstChildWhichIsA("Tool")
                if arma and arma:FindFirstChild("GunRemote") then
                    arma.GunRemote:FireServer(pos)
                end
            end
        end)
    end
    salvarConfiguracoes()
end)

-- Aimbot Geral
b7.MouseButton1Click:Connect(function()
    _G.Aimbot = not _G.Aimbot
    atualizarTexto(b7, _G.Aimbot)
    salvarConfiguracoes()
end)

runService.RenderStepped:Connect(function()
    if _G.Aimbot then
        pcall(function()
            local enemy = workspace.Enemies:GetChildren()[1]
            if enemy and enemy:FindFirstChild("HumanoidRootPart") then
                workspace.CurrentCamera.CFrame = CFrame.new(workspace.CurrentCamera.CFrame.Position, enemy.HumanoidRootPart.Position)
            end
        end)
    end
end)
