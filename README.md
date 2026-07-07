--[[
    Testing Hub - LocalScript
    Place in: StarterPlayer > StarterPlayerScripts (or StarterGui)
    Features:
      - Aimbot toggle
      - FOV slider (50-500)
      - Smoothness slider (1-20)
      - Target lock (right-click to lock)
      - Auto Play (AI moves and attacks enemies)
]]--

local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")

local player = Players.LocalPlayer
local camera = workspace.CurrentCamera

-- GUI Creation
local gui = Instance.new("ScreenGui")
gui.Name = "TestingHub"
gui.ResetOnSpawn = false
gui.Parent = player:WaitForChild("PlayerGui")

local main = Instance.new("Frame")
main.Size = UDim2.new(0, 260, 0, 350)
main.Position = UDim2.new(0.5, -130, 0.3, 0)
main.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
main.BorderSizePixel = 0
main.Active = true
main.Draggable = true
main.Parent = gui

local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(0, 8)
corner.Parent = main

-- Title
local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, 0, 0, 30)
title.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
title.BorderSizePixel = 0
title.Text = "Testing Hub"
title.TextColor3 = Color3.fromRGB(255, 255, 255)
title.Font = Enum.Font.GothamBold
title.TextSize = 16
title.Parent = main

local titleCorner = Instance.new("UICorner")
titleCorner.CornerRadius = UDim.new(0, 8)
titleCorner.Parent = title

local closeBtn = Instance.new("TextButton")
closeBtn.Size = UDim2.new(0, 28, 0, 28)
closeBtn.Position = UDim2.new(1, -30, 0, 1)
closeBtn.BackgroundColor3 = Color3.fromRGB(200, 40, 40)
closeBtn.BorderSizePixel = 0
closeBtn.Text = "X"
closeBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
closeBtn.Font = Enum.Font.GothamBold
closeBtn.TextSize = 14
closeBtn.Parent = title

local closeCorner = Instance.new("UICorner")
closeCorner.CornerRadius = UDim.new(0, 4)
closeCorner.Parent = closeBtn

closeBtn.MouseButton1Click:Connect(function()
    gui:Destroy()
end)

-- Container for options
local content = Instance.new("Frame")
content.Size = UDim2.new(1, -20, 1, -50)
content.Position = UDim2.new(0, 10, 0, 40)
content.BackgroundTransparency = 1
content.Parent = main

local layout = Instance.new("UIListLayout")
layout.Padding = UDim.new(0, 6)
layout.HorizontalAlignment = Enum.HorizontalAlignment.Center
layout.SortOrder = Enum.SortOrder.LayoutOrder
layout.Parent = content

-- Helper to create a toggle button
local function createToggle(name, callback)
    local frame = Instance.new("Frame")
    frame.Size = UDim2.new(1, 0, 0, 36)
    frame.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
    frame.BorderSizePixel = 0
    frame.Parent = content
    
    local fCorner = Instance.new("UICorner")
    fCorner.CornerRadius = UDim.new(0, 4)
    fCorner.Parent = frame
    
    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(0, 100, 1, 0)
    label.Position = UDim2.new(0, 10, 0, 0)
    label.BackgroundTransparency = 1
    label.Text = name
    label.TextColor3 = Color3.fromRGB(220, 220, 220)
    label.Font = Enum.Font.GothamSemibold
    label.TextSize = 14
    label.TextXAlignment = Enum.TextXAlignment.Left
    label.Parent = frame
    
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(0, 44, 0, 22)
    btn.Position = UDim2.new(1, -54, 0.5, -11)
    btn.BackgroundColor3 = Color3.fromRGB(180, 40, 40)
    btn.BorderSizePixel = 0
    btn.Text = "OFF"
    btn.TextColor3 = Color3.fromRGB(255, 255, 255)
    btn.Font = Enum.Font.GothamBold
    btn.TextSize = 12
    btn.AutoButtonColor = false
    btn.Parent = frame
    
    local btnCorner = Instance.new("UICorner")
    btnCorner.CornerRadius = UDim.new(0, 4)
    btnCorner.Parent = btn
    
    local toggled = false
    btn.MouseButton1Click:Connect(function()
        toggled = not toggled
        if toggled then
            btn.BackgroundColor3 = Color3.fromRGB(40, 180, 40)
            btn.Text = "ON"
        else
            btn.BackgroundColor3 = Color3.fromRGB(180, 40, 40)
            btn.Text = "OFF"
        end
        callback(toggled)
    end)
    
    return frame
end

-- Helper to create a slider
local function createSlider(name, min, max, default, callback)
    local frame = Instance.new("Frame")
    frame.Size = UDim2.new(1, 0, 0, 55)
    frame.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
    frame.BorderSizePixel = 0
    frame.Parent = content
    
    local fCorner = Instance.new("UICorner")
    fCorner.CornerRadius = UDim.new(0, 4)
    fCorner.Parent = frame
    
    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(1, -20, 0, 20)
    label.Position = UDim2.new(0, 10, 0, 4)
    label.BackgroundTransparency = 1
    label.Text = name .. ": " .. default
    label.TextColor3 = Color3.fromRGB(220, 220, 220)
    label.Font = Enum.Font.GothamSemibold
    label.TextSize = 14
    label.TextXAlignment = Enum.TextXAlignment.Left
    label.Parent = frame
    
    local bar = Instance.new("Frame")
    bar.Size = UDim2.new(1, -20, 0, 6)
    bar.Position = UDim2.new(0, 10, 0, 30)
    bar.BackgroundColor3 = Color3.fromRGB(80, 80, 80)
    bar.BorderSizePixel = 0
    bar.Parent = frame
    
    local barCorner = Instance.new("UICorner")
    barCorner.CornerRadius = UDim.new(0, 3)
    barCorner.Parent = bar
    
    local fill = Instance.new("Frame")
    local initialPercent = (default - min) / (max - min)
    fill.Size = UDim2.new(initialPercent, 0, 1, 0)
    fill.BackgroundColor3 = Color3.fromRGB(0, 130, 255)
    fill.BorderSizePixel = 0
    fill.Parent = bar
    
    local fillCorner = Instance.new("UICorner")
    fillCorner.CornerRadius = UDim.new(0, 3)
    fillCorner.Parent = fill
    
    local knob = Instance.new("TextButton")
    knob.Size = UDim2.new(0, 16, 0, 16)
    knob.Position = UDim2.new(initialPercent, -8, 0.5, -8)
    knob.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
    knob.BorderSizePixel = 0
    knob.Text = ""
    knob.AutoButtonColor = false
    knob.Parent = bar
    
    local knobCorner = Instance.new("UICorner")
    knobCorner.CornerRadius = UDim.new(1, 0)
    knobCorner.Parent = knob
    
    local value = default
    local dragging = false
    
    local function update(input)
        local barAbsSize = bar.AbsoluteSize.X
        local relative = math.clamp((input.Position.X - bar.AbsolutePosition.X) / barAbsSize, 0, 1)
        value = math.floor((min + (max - min) * relative) * 10) / 10
        fill.Size = UDim2.new(relative, 0, 1, 0)
        knob.Position = UDim2.new(relative, -8, 0.5, -8)
        label.Text = name .. ": " .. value
        callback(value)
    end
    
    knob.MouseButton1Down:Connect(function()
        dragging = true
    end)
    
    bar.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 then
            dragging = true
            update(input)
        end
    end)
    
    UserInputService.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 then
            dragging = false
        end
    end)
    
    UserInputService.InputChanged:Connect(function(input)
        if dragging and input.UserInputType == Enum.UserInputType.MouseMovement then
            update(input)
        end
    end)
    
    return frame
end

-- Helper to create a regular button
local function createButton(name, callback)
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(1, 0, 0, 36)
    btn.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
    btn.BorderSizePixel = 0
    btn.Text = name
    btn.TextColor3 = Color3.fromRGB(220, 220, 220)
    btn.Font = Enum.Font.GothamSemibold
    btn.TextSize = 14
    btn.Parent = content
    
    local btnCorner = Instance.new("UICorner")
    btnCorner.CornerRadius = UDim.new(0, 4)
    btnCorner.Parent = btn
    
    btn.MouseButton1Click:Connect(callback)
    return btn
end

-- State variables
local aimbotActive = false
local targetLockActive = false
local fovValue = 200
local smoothnessValue = 5
local lockedTarget = nil

local aimbotConnection = nil
local autoPlayConnection = nil
local autoPlayActive = false

-- Get closest player within FOV
local function getClosestPlayer()
    local closest = nil
    local shortestDist = fovValue
    local center = Vector2.new(camera.ViewportSize.X / 2, camera.ViewportSize.Y / 2)
    
    for _, otherPlayer in ipairs(Players:GetPlayers()) do
        if otherPlayer ~= player and otherPlayer.Character then
            local head = otherPlayer.Character:FindFirstChild("Head")
            local humanoid = otherPlayer.Character:FindFirstChild("Humanoid")
            if head and humanoid and humanoid.Health > 0 then
                local screenPos, onScreen = camera:WorldToViewportPoint(head.Position)
                if onScreen then
                    local dist = (Vector2.new(screenPos.X, screenPos.Y) - center).Magnitude
                    if dist < shortestDist then
                        shortestDist = dist
                        closest = otherPlayer
                    end
                end
            end
        end
    end
    return closest
end

-- Aim at player
local function aimAtTarget(target)
    if target and target.Character and target.Character:FindFirstChild("Head") then
        local headPos = target.Character.Head.Position
        local camPos = camera.CFrame.Position
        local targetDir = (headPos - camPos).Unit
        local s = math.max(smoothnessValue, 1)
        local newLook = camera.CFrame.LookVector:Lerp(targetDir, 1 / s)
        camera.CFrame = CFrame.new(camPos, camPos + newLook)
    end
end

-- Start aimbot
local function startAimbot()
    aimbotConnection = RunService.RenderStepped:Connect(function()
        if not aimbotActive then return end
        local target = nil
        if targetLockActive and lockedTarget and lockedTarget.Character and lockedTarget.Character:FindFirstChild("Humanoid") and lockedTarget.Character.Humanoid.Health > 0 then
            target = lockedTarget
        else
            target = getClosestPlayer()
        end
        if target then
            aimAtTarget(target)
        end
    end)
end

-- Stop aimbot
local function stopAimbot()
    if aimbotConnection then
        aimbotConnection:Disconnect()
        aimbotConnection = nil
    end
end

-- Auto Play AI
local function startAutoPlay()
    if autoPlayActive then return end
    autoPlayActive = true
    local character = player.Character or player.CharacterAdded:Wait()
    local humanoid = character:WaitForChild("Humanoid")
    local rootPart = character:WaitForChild("HumanoidRootPart")
    
    autoPlayConnection = RunService.Heartbeat:Connect(function()
        if not autoPlayActive or not character or not humanoid or humanoid.Health <= 0 then return end
        local nearestEnemy = nil
        local nearestDist = math.huge
        for _, otherPlayer in ipairs(Players:GetPlayers()) do
            if otherPlayer ~= player and otherPlayer.Character then
                local enemyHumanoid = otherPlayer.Character:FindFirstChild("Humanoid")
                local enemyRoot = otherPlayer.Character:FindFirstChild("HumanoidRootPart")
                if enemyHumanoid and enemyHumanoid.Health > 0 and enemyRoot then
                    local dist = (rootPart.Position - enemyRoot.Position).Magnitude
                    if dist < nearestDist then
                        nearestDist = dist
                        nearestEnemy = otherPlayer
                    end
                end
            end
        end
        if nearestEnemy then
            local targetRoot = nearestEnemy.Character.HumanoidRootPart
            humanoid:MoveTo(targetRoot.Position)
            -- Attack when close
            if nearestDist < 5 then
                local tool = character:FindFirstChildOfClass("Tool")
                if tool and tool:IsA("Tool") then
                    tool:Activate()
                end
            end
        end
    end)
end

local function stopAutoPlay()
    autoPlayActive = false
    if autoPlayConnection then
        autoPlayConnection:Disconnect()
        autoPlayConnection = nil
    end
end

-- UI Elements
createToggle("Aimbot", function(state)
    aimbotActive = state
    if state then
        startAimbot()
    else
        stopAimbot()
    end
end)

createSlider("FOV", 50, 500, 200, function(val)
    fovValue = val
end)

createSlider("Smoothness", 1, 20, 5, function(val)
    smoothnessValue = val
end)

createToggle("Target Lock", function(state)
    targetLockActive = state
    if state then
        -- Set up right-click locking
        UserInputService.InputBegan:Connect(function(input, gameProcessed)
            if gameProcessed then return end
            if input.UserInputType == Enum.UserInputType.MouseButton2 and aimbotActive then
                lockedTarget = getClosestPlayer()
            end
        end)
    else
        lockedTarget = nil
    end
end)

local autoPlayBtn = createButton("Auto Play", function()
    if autoPlayActive then
        stopAutoPlay()
        autoPlayBtn.Text = "Auto Play"
        autoPlayBtn.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
    else
        startAutoPlay()
        autoPlayBtn.Text = "Auto Play: ON"
        autoPlayBtn.BackgroundColor3 = Color3.fromRGB(40, 180, 40)
    end
end)

-- Cleanup on death or character change
player.CharacterAdded:Connect(function(char)
    if autoPlayActive then
        stopAutoPlay()
        autoPlayBtn.Text = "Auto Play"
        autoPlayBtn.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
        task.wait(0.5)
        startAutoPlay()
        autoPlayBtn.Text = "Auto Play: ON"
        autoPlayBtn.BackgroundColor3 = Color3.fromRGB(40, 180, 40)
    end
end)
