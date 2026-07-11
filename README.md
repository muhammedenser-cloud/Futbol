local p = game.Players.LocalPlayer
local c = p.Character or p.CharacterAdded:Wait()
local h = c:WaitForChild("Humanoid")
local r = c:WaitForChild("HumanoidRootPart")

local f = false
local s = 50
local bv = nil
local bg = nil
local gui = nil
local fr = nil

local function m()
    gui = Instance.new("ScreenGui")
    gui.Parent = p.PlayerGui
    fr = Instance.new("Frame")
    fr.Size = UDim2.new(0, 280, 0, 180)
    fr.Position = UDim2.new(0.5, -140, 0.5, -90)
    fr.BackgroundColor3 = Color3.fromRGB(15, 15, 25)
    fr.BackgroundTransparency = 0.1
    fr.BorderSizePixel = 0
    fr.Active = true
    fr.Draggable = true
    fr.Parent = gui
    Instance.new("UICorner").CornerRadius = UDim.new(0, 10)
    Instance.new("UICorner").Parent = fr
    local st = Instance.new("UIStroke")
    st.Color = Color3.fromRGB(0, 180, 255)
    st.Thickness = 1.5
    st.Parent = fr

    local t = Instance.new("TextLabel")
    t.Size = UDim2.new(1, 0, 0, 30)
    t.Position = UDim2.new(0, 0, 0, 0)
    t.BackgroundColor3 = Color3.fromRGB(0, 120, 220)
    t.Text = "ByEnserHub"
    t.TextColor3 = Color3.fromRGB(255, 255, 255)
    t.TextSize = 18
    t.Font = Enum.Font.GothamBold
    t.Parent = fr

    local tb = Instance.new("TextButton")
    tb.Size = UDim2.new(0, 30, 0, 30)
    tb.Position = UDim2.new(1, -35, 0, 0)
    tb.BackgroundColor3 = Color3.fromRGB(200, 30, 30)
    tb.Text = "X"
    tb.TextColor3 = Color3.fromRGB(255, 255, 255)
    tb.TextSize = 16
    tb.Font = Enum.Font.GothamBold
    tb.Parent = fr
    tb.MouseButton1Click:Connect(function() gui:Destroy() end)

    local lb = Instance.new("TextLabel")
    lb.Size = UDim2.new(0, 80, 0, 20)
    lb.Position = UDim2.new(0, 15, 0, 45)
    lb.BackgroundTransparency = 1
    lb.Text = "Hiz: " .. s
    lb.TextColor3 = Color3.fromRGB(200, 200, 255)
    lb.TextSize = 14
    lb.Font = Enum.Font.Gotham
    lb.Parent = fr

    local sl = Instance.new("TextBox")
    sl.Size = UDim2.new(0, 60, 0, 22)
    sl.Position = UDim2.new(0, 100, 0, 43)
    sl.BackgroundColor3 = Color3.fromRGB(40, 40, 60)
    sl.Text = tostring(s)
    sl.TextColor3 = Color3.fromRGB(255, 255, 255)
    sl.TextSize = 14
    sl.Font = Enum.Font.Gotham
    sl.Parent = fr
    sl.FocusLost:Connect(function()
        local n = tonumber(sl.Text)
        if n and n > 0 then s = n lb.Text = "Hiz: " .. s end
    end)

    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(0, 100, 0, 30)
    btn.Position = UDim2.new(0, 15, 0, 80)
    btn.BackgroundColor3 = Color3.fromRGB(0, 150, 80)
    btn.Text = "UCMAYI BASLAT"
    btn.TextColor3 = Color3.fromRGB(255, 255, 255)
    btn.TextSize = 14
    btn.Font = Enum.Font.GothamBold
    btn.Parent = fr
    Instance.new("UICorner").CornerRadius = UDim.new(0, 6)
    Instance.new("UICorner").Parent = btn

    local function t()
        f = not f
        if f then
            btn.Text = "DURDUR"
            btn.BackgroundColor3 = Color3.fromRGB(200, 40, 40)
            h.PlatformStand = true
            bv = Instance.new("BodyVelocity")
            bv.MaxForce = Vector3.new(1e9, 1e9, 1e9)
            bv.Velocity = Vector3.new(0, 0, 0)
            bv.Parent = r
            bg = Instance.new("BodyGyro")
            bg.MaxTorque = Vector3.new(1e9, 1e9, 1e9)
            bg.CFrame = r.CFrame
            bg.Parent = r
            game:GetService("RunService").RenderStepped:Connect(function()
                if f then
                    local keys = game:GetService("UserInputService"):GetKeysPressed()
                    local v = Vector3.new(0, 0, 0)
                    for _, k in pairs(keys) do
                        if k.KeyCode == Enum.KeyCode.W then v = v + Vector3.new(0, 0, -s) end
                        if k.KeyCode == Enum.KeyCode.S then v = v + Vector3.new(0, 0, s) end
                        if k.KeyCode == Enum.KeyCode.A then v = v + Vector3.new(-s, 0, 0) end
                        if k.KeyCode == Enum.KeyCode.D then v = v + Vector3.new(s, 0, 0) end
                        if k.KeyCode == Enum.KeyCode.Space then v = v + Vector3.new(0, s, 0) end
                        if k.KeyCode == Enum.KeyCode.LeftShift then v = v + Vector3.new(0, -s, 0) end
                    end
                    bv.Velocity = r.CFrame:VectorToWorldSpace(v)
                    bg.CFrame = r.CFrame
                end
            end)
        else
            btn.Text = "UCMAYI BASLAT"
            btn.BackgroundColor3 = Color3.fromRGB(0, 150, 80)
            h.PlatformStand = false
            if bv then bv:Destroy() bv = nil end
            if bg then bg:Destroy() bg = nil end
        end
    end
    btn.MouseButton1Click:Connect(t)
end
m()
