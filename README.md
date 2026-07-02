--[[
    ╔═══════════════════════════════════════════════════════╗
    ║          ALIEN EXPLOIT HUB - SCRIPT 3D                ║
    ║                    👽 UFO EDITION 👽                  ║
    ║                                                       ║
    ║  Controles:                                          ║
    ║  [X] = Activar/Desactivar Vuelo                      ║
    ║  [N] = Activar/Desactivar NoClip                     ║
    ║  [G] = Abrir/Cerrar GUI                              ║
    ║  [C] = ESP Jugadores                                 ║
    ╚═══════════════════════════════════════════════════════╝
    
              👽
             /|\
            / | \
           👁 👁
            \_/
]]

-- Servicios
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")

local LocalPlayer = Players.LocalPlayer
local Mouse = LocalPlayer:GetMouse()

-- Variables Globales
local Flying = false
local NoClip = false
local ESP = false
local InfiniteJump = false
local FlySpeed = 50
local WalkSpeed = 16
local JumpPower = 50

-- Objetos de Vuelo
local BodyVelocity
local BodyGyro

-- Crear GUI 3D
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "AlienExploitHub"
ScreenGui.ResetOnSpawn = false
ScreenGui.Parent = game.CoreGui

-- Frame Principal con efecto 3D
local MainFrame = Instance.new("Frame")
MainFrame.Name = "MainFrame"
MainFrame.Size = UDim2.new(0, 450, 0, 550)
MainFrame.Position = UDim2.new(0.5, -225, 0.5, -275)
MainFrame.BackgroundColor3 = Color3.fromRGB(20, 20, 30)
MainFrame.BorderSizePixel = 0
MainFrame.Active = true
MainFrame.Draggable = true
MainFrame.Parent = ScreenGui

-- Esquinas redondeadas
local Corner = Instance.new("UICorner")
Corner.CornerRadius = UDim.new(0, 15)
Corner.Parent = MainFrame

-- Sombra 3D
local Shadow = Instance.new("ImageLabel")
Shadow.Name = "Shadow"
Shadow.Size = UDim2.new(1, 30, 1, 30)
Shadow.Position = UDim2.new(0, -15, 0, -15)
Shadow.BackgroundTransparency = 1
Shadow.Image = "rbxasset://textures/ui/GuiImagePlaceholder.png"
Shadow.ImageColor3 = Color3.fromRGB(0, 0, 0)
Shadow.ImageTransparency = 0.5
Shadow.ZIndex = 0
Shadow.Parent = MainFrame

-- Borde luminoso animado
local GlowBorder = Instance.new("UIStroke")
GlowBorder.Color = Color3.fromRGB(0, 255, 0)
GlowBorder.Thickness = 3
GlowBorder.Transparency = 0.3
GlowBorder.Parent = MainFrame

-- Animación del borde
spawn(function()
    while wait(0.05) do
        local hue = tick() % 5 / 5
        GlowBorder.Color = Color3.fromHSV(hue, 1, 1)
    end
end)

-- Header con alien
local Header = Instance.new("Frame")
Header.Size = UDim2.new(1, 0, 0, 60)
Header.BackgroundColor3 = Color3.fromRGB(10, 10, 20)
Header.BorderSizePixel = 0
Header.Parent = MainFrame

local HeaderCorner = Instance.new("UICorner")
HeaderCorner.CornerRadius = UDim.new(0, 15)
HeaderCorner.Parent = Header

-- Título con efecto 3D
local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(1, -100, 1, 0)
Title.Position = UDim2.new(0, 70, 0, 0)
Title.BackgroundTransparency = 1
Title.Text = "👽 ALIEN EXPLOIT HUB"
Title.TextColor3 = Color3.fromRGB(0, 255, 0)
Title.Font = Enum.Font.GothamBold
Title.TextSize = 22
Title.Parent = Header

-- Efecto de sombra en el texto
local TitleShadow = Title:Clone()
TitleShadow.Position = UDim2.new(0, 72, 0, 2)
TitleShadow.TextColor3 = Color3.fromRGB(0, 0, 0)
TitleShadow.TextTransparency = 0.5
TitleShadow.ZIndex = 1
TitleShadow.Parent = Header
Title.ZIndex = 2

-- Alien emoji grande
local AlienIcon = Instance.new("TextLabel")
AlienIcon.Size = UDim2.new(0, 50, 0, 50)
AlienIcon.Position = UDim2.new(0, 10, 0, 5)
AlienIcon.BackgroundTransparency = 1
AlienIcon.Text = "👽"
AlienIcon.TextSize = 35
AlienIcon.Parent = Header

-- Animación de rotación del alien
spawn(function()
    while wait(0.1) do
        AlienIcon.Rotation = AlienIcon.Rotation + 5
    end
end)

-- Botón cerrar
local CloseButton = Instance.new("TextButton")
CloseButton.Size = UDim2.new(0, 40, 0, 40)
CloseButton.Position = UDim2.new(1, -50, 0, 10)
CloseButton.BackgroundColor3 = Color3.fromRGB(255, 50, 50)
CloseButton.Text = "✕"
CloseButton.TextColor3 = Color3.fromRGB(255, 255, 255)
CloseButton.Font = Enum.Font.GothamBold
CloseButton.TextSize = 20
CloseButton.Parent = Header

local CloseCorner = Instance.new("UICorner")
CloseCorner.CornerRadius = UDim.new(1, 0)
CloseCorner.Parent = CloseButton

CloseButton.MouseButton1Click:Connect(function()
    MainFrame.Visible = false
end)

-- Contenedor de botones
local ButtonContainer = Instance.new("ScrollingFrame")
ButtonContainer.Size = UDim2.new(1, -20, 1, -80)
ButtonContainer.Position = UDim2.new(0, 10, 0, 70)
ButtonContainer.BackgroundTransparency = 1
ButtonContainer.BorderSizePixel = 0
ButtonContainer.ScrollBarThickness = 6
ButtonContainer.Parent = MainFrame

-- Función para crear botones 3D
local function CreateButton(text, position, callback)
    local Button = Instance.new("TextButton")
    Button.Size = UDim2.new(1, -10, 0, 50)
    Button.Position = UDim2.new(0, 5, 0, position)
    Button.BackgroundColor3 = Color3.fromRGB(40, 40, 60)
    Button.Text = text
    Button.TextColor3 = Color3.fromRGB(255, 255, 255)
    Button.Font = Enum.Font.GothamBold
    Button.TextSize = 16
    Button.Parent = ButtonContainer
    
    local BtnCorner = Instance.new("UICorner")
    BtnCorner.CornerRadius = UDim.new(0, 10)
    BtnCorner.Parent = Button
    
    local BtnStroke = Instance.new("UIStroke")
    BtnStroke.Color = Color3.fromRGB(0, 200, 0)
    BtnStroke.Thickness = 2
    BtnStroke.Transparency = 0.5
    BtnStroke.Parent = Button
    
    -- Efecto hover 3D
    Button.MouseEnter:Connect(function()
        TweenService:Create(Button, TweenInfo.new(0.2), {
            BackgroundColor3 = Color3.fromRGB(60, 60, 80),
            Size = UDim2.new(1, -5, 0, 52)
        }):Play()
    end)
    
    Button.MouseLeave:Connect(function()
        TweenService:Create(Button, TweenInfo.new(0.2), {
            BackgroundColor3 = Color3.fromRGB(40, 40, 60),
            Size = UDim2.new(1, -10, 0, 50)
        }):Play()
    end)
    
    Button.MouseButton1Click:Connect(callback)
    
    return Button
end

-- Función para crear sliders
local function CreateSlider(text, min, max, default, position, callback)
    local SliderFrame = Instance.new("Frame")
    SliderFrame.Size = UDim2.new(1, -10, 0, 70)
    SliderFrame.Position = UDim2.new(0, 5, 0, position)
    SliderFrame.BackgroundColor3 = Color3.fromRGB(40, 40, 60)
    SliderFrame.Parent = ButtonContainer
    
    local SliderCorner = Instance.new("UICorner")
    SliderCorner.CornerRadius = UDim.new(0, 10)
    SliderCorner.Parent = SliderFrame
    
    local Label = Instance.new("TextLabel")
    Label.Size = UDim2.new(1, 0, 0, 25)
    Label.BackgroundTransparency = 1
    Label.Text = text .. ": " .. default
    Label.TextColor3 = Color3.fromRGB(255, 255, 255)
    Label.Font = Enum.Font.GothamBold
    Label.TextSize = 14
    Label.Parent = SliderFrame
    
    local Slider = Instance.new("Frame")
    Slider.Size = UDim2.new(0.9, 0, 0, 8)
    Slider.Position = UDim2.new(0.05, 0, 0, 40)
    Slider.BackgroundColor3 = Color3.fromRGB(30, 30, 50)
    Slider.Parent = SliderFrame
    
    local SliderC = Instance.new("UICorner")
    SliderC.CornerRadius = UDim.new(1, 0)
    SliderC.Parent = Slider
    
    local Fill = Instance.new("Frame")
    Fill.Size = UDim2.new((default - min) / (max - min), 0, 1, 0)
    Fill.BackgroundColor3 = Color3.fromRGB(0, 255, 0)
    Fill.Parent = Slider
    
    local FillC = Instance.new("UICorner")
    FillC.CornerRadius = UDim.new(1, 0)
    FillC.Parent = Fill
    
    local Dragging = false
    
    Slider.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 then
            Dragging = true
        end
    end)
    
    UserInputService.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 then
            Dragging = false
        end
    end)
    
    UserInputService.InputChanged:Connect(function(input)
        if Dragging and input.UserInputType == Enum.UserInputType.MouseMovement then
            local pos = math.clamp((Mouse.X - Slider.AbsolutePosition.X) / Slider.AbsoluteSize.X, 0, 1)
            Fill.Size = UDim2.new(pos, 0, 1, 0)
            local value = math.floor(min + (max - min) * pos)
            Label.Text = text .. ": " .. value
            callback(value)
        end
    end)
end

-- FUNCIONES DE HACKS

-- Vuelo
local function ToggleFly()
    Flying = not Flying
    local character = LocalPlayer.Character
    if not character then return end
    local rootPart = character:FindFirstChild("HumanoidRootPart")
    if not rootPart then return end
    
    if Flying then
        BodyVelocity = Instance.new("BodyVelocity")
        BodyVelocity.Velocity = Vector3.new(0, 0, 0)
        BodyVelocity.MaxForce = Vector3.new(9e9, 9e9, 9e9)
        BodyVelocity.Parent = rootPart
        
        BodyGyro = Instance.new("BodyGyro")
        BodyGyro.MaxTorque = Vector3.new(9e9, 9e9, 9e9)
        BodyGyro.Parent = rootPart
        
        spawn(function()
            while Flying do
                local camera = workspace.CurrentCamera
                local direction = Vector3.new(0, 0, 0)
                
                if UserInputService:IsKeyDown(Enum.KeyCode.W) then
                    direction = direction + camera.CFrame.LookVector
                end
                if UserInputService:IsKeyDown(Enum.KeyCode.S) then
                    direction = direction - camera.CFrame.LookVector
                end
                if UserInputService:IsKeyDown(Enum.KeyCode.A) then
                    direction = direction - camera.CFrame.RightVector
                end
                if UserInputService:IsKeyDown(Enum.KeyCode.D) then
                    direction = direction + camera.CFrame.RightVector
                end
                
                BodyVelocity.Velocity = direction * FlySpeed
                BodyGyro.CFrame = camera.CFrame
                
                wait()
            end
        end)
    else
        if BodyVelocity then BodyVelocity:Destroy() end
        if BodyGyro then BodyGyro:Destroy() end
    end
end

-- NoClip
RunService.Stepped:Connect(function()
    if NoClip then
        local character = LocalPlayer.Character
        if character then
            for _, part in pairs(character:GetDescendants()) do
                if part:IsA("BasePart") then
                    part.CanCollide = false
                end
            end
        end
    end
end)

-- ESP
local function ToggleESP()
    ESP = not ESP
    
    if ESP then
        for _, player in pairs(Players:GetPlayers()) do
            if player ~= LocalPlayer then
                local function addESP(character)
                    local highlight = Instance.new("Highlight")
                    highlight.FillColor = Color3.fromRGB(0, 255, 0)
                    highlight.OutlineColor = Color3.fromRGB(255, 255, 255)
                    highlight.FillTransparency = 0.5
                    highlight.OutlineTransparency = 0
                    highlight.Parent = character
                end
                
                if player.Character then
                    addESP(player.Character)
                end
                
                player.CharacterAdded:Connect(function(character)
                    if ESP then
                        addESP(character)
                    end
                end)
            end
        end
    else
        for _, player in pairs(Players:GetPlayers()) do
            if player.Character then
                for _, highlight in pairs(player.Character:GetChildren()) do
                    if highlight:IsA("Highlight") then
                        highlight:Destroy()
                    end
                end
            end
        end
    end
end

-- Infinite Jump
UserInputService.JumpRequest:Connect(function()
    if InfiniteJump then
        local character = LocalPlayer.Character
        if character then
            local humanoid = character:FindFirstChildOfClass("Humanoid")
            if humanoid then
                humanoid:ChangeState(Enum.HumanoidStateType.Jumping)
            end
        end
    end
end)

-- CREAR BOTONES Y SLIDERS

CreateButton("🚀 Vuelo (X)", 5, ToggleFly)
CreateButton("👻 NoClip (N)", 65, function()
    NoClip = not NoClip
end)
CreateButton("👁 ESP Jugadores (C)", 125, ToggleESP)
CreateButton("⬆️ Salto Infinito", 185, function()
    InfiniteJump = not InfiniteJump
end)

CreateSlider("Velocidad Vuelo", 10, 200, 50, 245, function(value)
    FlySpeed = value
end)

CreateSlider("Velocidad Caminar", 16, 200, 16, 325, function(value)
    WalkSpeed = value
    local character = LocalPlayer.Character
    if character then
        local humanoid = character:FindFirstChildOfClass("Humanoid")
        if humanoid then
            humanoid.WalkSpeed = value
        end
    end
end)

CreateSlider("Poder de Salto", 50, 200, 50, 405, function(value)
    JumpPower = value
    local character = LocalPlayer.Character
    if character then
        local humanoid = character:FindFirstChildOfClass("Humanoid")
        if humanoid then
            humanoid.JumpPower = value
        end
    end
end)

-- KEYBINDS
UserInputService.InputBegan:Connect(function(input, gameProcessed)
    if gameProcessed then return end
    
    if input.KeyCode == Enum.KeyCode.X then
        ToggleFly()
    elseif input.KeyCode == Enum.KeyCode.N then
        NoClip = not NoClip
    elseif input.KeyCode == Enum.KeyCode.G then
        MainFrame.Visible = not MainFrame.Visible
    elseif input.KeyCode == Enum.KeyCode.C then
        ToggleESP()
    end
end)

-- Notificación de carga
local function Notify(text)
    game.StarterGui:SetCore("SendNotification", {
        Title = "👽 Alien Exploit";
        Text = text;
        Duration = 3;
    })
end

Notify("Script cargado! Presiona [G] para abrir")

print("👽 Alien Exploit Hub Cargado!")
print("Controles:")
print("[X] - Vuelo")
print("[N] - NoClip")
print("[C] - ESP")
print("[G] - Abrir/Cerrar GUI")
