loadstring([[
local Players = game:GetService("Players")
local player = Players.LocalPlayer
local char = player.Character or player.CharacterAdded:Wait()
local UserInputService = game:GetService("UserInputService")
local Humanoid = char:WaitForChild("Humanoid")

local PASSWORD = "emiltop"

-- Создаем ScreenGui
local gui = Instance.new("ScreenGui")
gui.Name = "MiniHubGUI"
gui.Parent = player:WaitForChild("PlayerGui")

-- 1️⃣ Парольное окно
local passwordFrame = Instance.new("Frame")
passwordFrame.Size = UDim2.new(0, 300, 0, 150)
passwordFrame.Position = UDim2.new(0.5, -150, 0.4, -75)
passwordFrame.BackgroundColor3 = Color3.fromRGB(40,40,40)
passwordFrame.BorderSizePixel = 2
passwordFrame.Parent = gui

local textbox = Instance.new("TextBox")
textbox.Size = UDim2.new(0, 280, 0, 50)
textbox.Position = UDim2.new(0, 10, 0, 20)
textbox.PlaceholderText = "PvP Premium Script"
textbox.ClearTextOnFocus = false
textbox.TextColor3 = Color3.fromRGB(255,255,255)
textbox.BackgroundColor3 = Color3.fromRGB(60,60,60)
textbox.Parent = passwordFrame

local checkBtn = Instance.new("TextButton")
checkBtn.Size = UDim2.new(0, 280, 0, 40)
checkBtn.Position = UDim2.new(0, 10, 0, 80)
checkBtn.Text = "Submit"
checkBtn.BackgroundColor3 = Color3.fromRGB(64,224,208)
checkBtn.TextColor3 = Color3.fromRGB(0,0,0)
checkBtn.Parent = passwordFrame

-- 2️⃣ Кнопки GUI (скрыты до ввода пароля)
local eyeBtn = Instance.new("TextButton")
eyeBtn.Size = UDim2.new(0, 50, 0, 50)
eyeBtn.Position = UDim2.new(0.5, -25, 0, 10) -- центр сверху
eyeBtn.BackgroundColor3 = Color3.fromRGB(0,200,200)
eyeBtn.BackgroundTransparency = 0.5
eyeBtn.Text = "👁️"
eyeBtn.TextScaled = true
eyeBtn.Font = Enum.Font.SourceSansBold
eyeBtn.TextColor3 = Color3.fromRGB(255,255,255)
eyeBtn.Visible = false
eyeBtn.Parent = gui
local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(0.5,0)
corner.Parent = eyeBtn

local noAnimBtn = Instance.new("TextButton")
noAnimBtn.Size = UDim2.new(0, 120, 0, 30)
noAnimBtn.Position = UDim2.new(1, -130, 0, 10)
noAnimBtn.Text = "NoAnim"
noAnimBtn.BackgroundColor3 = Color3.fromRGB(64,224,208)
noAnimBtn.TextColor3 = Color3.fromRGB(0,0,0)
noAnimBtn.Visible = false
noAnimBtn.Parent = gui

local animateScript = char:FindFirstChild("Animate")
local noAnim = false
noAnimBtn.MouseButton1Click:Connect(function()
    noAnim = not noAnim
    if noAnim then
        if animateScript then animateScript.Disabled = true end
        noAnimBtn.Text = "NoAnim ON"
    else
        if animateScript then animateScript.Disabled = false end
        noAnimBtn.Text = "NoAnim OFF"
    end
end)

local speedBtn = Instance.new("TextButton")
speedBtn.Size = UDim2.new(0, 120, 0, 30)
speedBtn.Position = UDim2.new(1, -130, 0, 50)
speedBtn.Text = "Speed 24"
speedBtn.BackgroundColor3 = Color3.fromRGB(0,191,255)
speedBtn.TextColor3 = Color3.fromRGB(0,0,0)
speedBtn.Visible = false
speedBtn.Parent = gui

speedBtn.MouseButton1Click:Connect(function()
    if Humanoid then
        Humanoid.WalkSpeed = 24
    end
end)

-- Новая кнопка Hitbox All
local hitboxBtn = Instance.new("TextButton")
hitboxBtn.Size = UDim2.new(0, 120, 0, 30)
hitboxBtn.Position = UDim2.new(1, -130, 0, 90)
hitboxBtn.Text = "Hitbox All"
hitboxBtn.BackgroundColor3 = Color3.fromRGB(255,165,0)
hitboxBtn.TextColor3 = Color3.fromRGB(0,0,0)
hitboxBtn.Visible = false
hitboxBtn.Parent = gui

local hitboxEnabled = false
hitboxBtn.MouseButton1Click:Connect(function()
    hitboxEnabled = not hitboxEnabled
    for _, p in pairs(Players:GetPlayers()) do
        if p.Character and p.Character:FindFirstChild("HumanoidRootPart") then
            local part = p.Character:FindFirstChild("HumanoidRootPart")
            if hitboxEnabled then
                part.Size = Vector3.new(5,5,5)
                part.Transparency = 0.5
                part.BrickColor = BrickColor.new("Bright red")
            else
                part.Size = Vector3.new(2,2,1)
                part.Transparency = 0
                part.BrickColor = BrickColor.new("Medium stone grey")
            end
        end
    end
end)

-- Переключение видимости кнопок через глаз
local buttonsVisible = true
eyeBtn.MouseButton1Click:Connect(function()
    buttonsVisible = not buttonsVisible
    noAnimBtn.Visible = buttonsVisible
    speedBtn.Visible = buttonsVisible
    hitboxBtn.Visible = buttonsVisible
end)

-- Проверка пароля
checkBtn.MouseButton1Click:Connect(function()
    if string.lower(textbox.Text) == PASSWORD then
        passwordFrame:Destroy()
        eyeBtn.Visible = true
        noAnimBtn.Visible = true
        speedBtn.Visible = true
        hitboxBtn.Visible = true
    else
        textbox.Text = ""
        textbox.PlaceholderText = "Wrong password!"
    end
end)

-- Сброс WalkSpeed и Animate при респавне
player.CharacterAdded:Connect(function(newChar)
    char = newChar
    Humanoid = char:WaitForChild("Humanoid")
    animateScript = char:WaitForChild("Animate")
    if noAnim and animateScript then
        animateScript.Disabled = true
    end
end)
]])()

