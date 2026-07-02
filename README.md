-- Glare Grim (Mobile) — Orbit + Smart Void (Bigger Menu)
-- LocalScript in StarterPlayerScripts

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local Workspace = game:GetService("Workspace")
local player = Players.LocalPlayer
local pg = player:WaitForChild("PlayerGui")

-- Void spots
local voids = {
    Vector3.new(50,-520,100), Vector3.new(-120,-480,-80), Vector3.new(250,-550,150),
    Vector3.new(-200,-490,200), Vector3.new(180,-600,-150), Vector3.new(-90,-450,300),
    Vector3.new(300,-510,-50), Vector3.new(-150,-580,120), Vector3.new(120,-530,-220),
    Vector3.new(-250,-495,80), Vector3.new(160,-565,-180), Vector3.new(-50,-500,-300),
    Vector3.new(350,-540,50), Vector3.new(-300,-470,-100), Vector3.new(80,-610,250),
}

local function root()
    local c = player.Character
    return c and c:FindFirstChild("HumanoidRootPart")
end

local function getVoid()
    return voids[math.random(#voids)] + Vector3.new(math.random(-120,120), math.random(-60,30), math.random(-120,120))
end

-- GUI (Bigger Menu)
local gui = Instance.new("ScreenGui")
gui.Name = "GlareGrim"
gui.Parent = pg

local frame = Instance.new("Frame")
frame.Size = UDim2.new(0, 280, 0, 360)
frame.Position = UDim2.new(0.5, -140, 0.25, 0)
frame.BackgroundColor3 = Color3.fromRGB(15, 15, 20)
frame.BackgroundTransparency = 0.05
frame.Active = true
frame.Draggable = true
frame.Parent = gui
Instance.new("UICorner", frame).CornerRadius = UDim.new(0, 16)

local stroke = Instance.new("UIStroke")
stroke.Color = Color3.fromRGB(120, 60, 220)
stroke.Thickness = 2
stroke.Parent = frame

local title = Instance.new("Frame")
title.Size = UDim2.new(1, 0, 0, 50)
title.BackgroundColor3 = Color3.fromRGB(25, 10, 50)
title.Parent = frame
Instance.new("UICorner", title).CornerRadius = UDim.new(0, 16)

local lbl = Instance.new("TextLabel")
lbl.Size = UDim2.new(1, -50, 1, 0)
lbl.Position = UDim2.new(0, 16, 0, 0)
lbl.BackgroundTransparency = 1
lbl.Text = "✦ GLARE GRIM"
lbl.TextColor3 = Color3.fromRGB(180, 100, 255)
lbl.TextSize = 22
lbl.Font = Enum.Font.GothamBold
lbl.TextXAlignment = Enum.TextXAlignment.Left
lbl.Parent = title

local close = Instance.new("TextButton")
close.Size = UDim2.new(0, 36, 0, 36)
close.Position = UDim2.new(1, -44, 0, 7)
close.BackgroundColor3 = Color3.fromRGB(180, 40, 80)
close.Text = "✕"
close.TextColor3 = Color3.fromRGB(255, 255, 255)
close.TextSize = 18
close.Font = Enum.Font.GothamBold
close.Parent = title
Instance.new("UICorner", close).CornerRadius = UDim.new(0, 10)

local container = Instance.new("Frame")
container.Size = UDim2.new(1, -24, 1, -60)
container.Position = UDim2.new(0, 12, 0, 54)
container.BackgroundTransparency = 1
container.Parent = frame

local layout = Instance.new("UIListLayout")
layout.Padding = UDim.new(0, 10)
layout.SortOrder = Enum.SortOrder.LayoutOrder
layout.Parent = container

-- Toggle button (bigger)
local function makeToggle(name, order, cb)
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(1, 0, 0, 52)
    btn.LayoutOrder = order
    btn.BackgroundColor3 = Color3.fromRGB(50, 50, 70)
    btn.Text = name .. ": OFF"
    btn.TextColor3 = Color3.fromRGB(220, 220, 240)
    btn.TextSize = 18
    btn.Font = Enum.Font.GothamBold
    btn.Parent = container
    Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 12)
    local state = false
    btn.MouseButton1Click:Connect(function()
        state = not state
        btn.BackgroundColor3 = state and Color3.fromRGB(120, 60, 220) or Color3.fromRGB(50, 50, 70)
        btn.Text = name .. (state and ": ON" or ": OFF")
        cb(state)
    end)
    return btn
end

-- Orbit
local orbitOn = false
local angle, radius, speed = 0, 8, 3

RunService.RenderStepped:Connect(function(dt)
    if not orbitOn then return end
    local r = root()
    local target = nil
    local best = math.huge
    for _, p in pairs(Players:GetPlayers()) do
        if p ~= player then
            local pr = p.Character and p.Character:FindFirstChild("HumanoidRootPart")
            if pr then
                local d = (pr.Position - r.Position).Magnitude
                if d < best then best, target = d, pr end
            end
        end
    end
    if r and target then
        angle = angle + speed * dt
        local off = Vector3.new(math.cos(angle)*radius, 0, math.sin(angle)*radius)
        r.CFrame = CFrame.new(target.Position + off, target.Position)
    end
end)

makeToggle("Orbit", 1, function(v) orbitOn = v end)

-- Void
local voidOn = false
local conn

makeToggle("Void", 2, function(v)
    voidOn = v
    if conn then conn:Disconnect() conn = nil end
    if v then
        conn = RunService.Heartbeat:Connect(function()
            local r = root()
            if r then
                r.CFrame = CFrame.new(getVoid())
                r.Velocity = Vector3.new(0, -20, 0)
            end
        end)
    end
end)

-- Manual void button (bigger)
local voidBtn = Instance.new("TextButton")
voidBtn.Size = UDim2.new(1, 0, 0, 52)
voidBtn.LayoutOrder = 3
voidBtn.BackgroundColor3 = Color3.fromRGB(80, 30, 80)
voidBtn.Text = "⚡ VOID TELEPORT"
voidBtn.TextColor3 = Color3.fromRGB(255, 150, 255)
voidBtn.TextSize = 18
voidBtn.Font = Enum.Font.GothamBold
voidBtn.Parent = container
Instance.new("UICorner", voidBtn).CornerRadius = UDim.new(0, 12)

voidBtn.MouseButton1Click:Connect(function()
    local r = root()
    if r then
        r.CFrame = CFrame.new(getVoid())
        r.Velocity = Vector3.new(0, -25, 0)
    end
end)

-- Status indicator
local status = Instance.new("TextLabel")
status.Size = UDim2.new(1, 0, 0, 30)
status.LayoutOrder = 4
status.BackgroundColor3 = Color3.fromRGB(20, 10, 40)
status.BackgroundTransparency = 0.4
status.BorderSizePixel = 0
status.Text = "✦ READY"
status.TextColor3 = Color3.fromRGB(200, 200, 255)
status.TextSize = 14
status.Font = Enum.Font.GothamBold
status.Parent = container
Instance.new("UICorner", status).CornerRadius = UDim.new(0, 10)

spawn(function()
    while true do
        task.wait(0.15)
        if voidOn or orbitOn then
            status.Text = "✦ ACTIVE"
            status.TextColor3 = Color3.fromRGB(100, 255, 100)
            status.BackgroundColor3 = Color3.fromRGB(0, 50, 20)
        else
            status.Text = "✦ READY"
            status.TextColor3 = Color3.fromRGB(200, 200, 255)
            status.BackgroundColor3 = Color3.fromRGB(20, 10, 40)
        end
    end
end)

-- Close toggle
local toggleBtn = Instance.new("TextButton")
toggleBtn.Size = UDim2.new(0, 160, 0, 44)
toggleBtn.Position = UDim2.new(0, 12, 0, 12)
toggleBtn.BackgroundColor3 = Color3.fromRGB(25, 10, 50)
toggleBtn.Text = "✦ GLARE GRIM"
toggleBtn.TextColor3 = Color3.fromRGB(180, 100, 255)
toggleBtn.TextSize = 16
toggleBtn.Font = Enum.Font.GothamBold
toggleBtn.Visible = false
toggleBtn.Parent = gui
Instance.new("UICorner", toggleBtn).CornerRadius = UDim.new(0, 12)

close.MouseButton1Click:Connect(function()
    frame.Visible = false
    toggleBtn.Visible = true
end)
toggleBtn.MouseButton1Click:Connect(function()
    frame.Visible = true
    toggleBtn.Visible = false
end)

print("✦ Glare Grim loaded — Bigger Menu | Orbit + Void")
