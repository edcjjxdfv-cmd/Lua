-- โหลด Rayfield UI Library (เวอร์ชัน Official ล่าสุด)
local Rayfield = loadstring(game:HttpGet('https://sirius.menu/rayfield'))()

-- เรียกใช้งาน Services ของ Roblox
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local Lighting = game:GetService("Lighting")
local LocalPlayer = Players.LocalPlayer
local Camera = workspace.CurrentCamera

-- ตัวแปรเก็บสถานะการตั้งค่า
local Config = {
    AimbotEnabled = false,
    AimbotFOV = 100,
    ShowFOVCircle = false,
    ESPEnabled = false,
    NoclipEnabled = false,
    WalkSpeed = 16,
    JumpPower = 50,
    SpeedToggle = false,
    JumpToggle = false,
    ChestFarm = false,
    FPSBoost = false
}

-------------------------------------------------------------------
-- 1. ระบบฟาร์มกล่องสมบัติ (Chest Farm)
-------------------------------------------------------------------
task.spawn(function()
    while true do
        task.wait(0.5)
        if Config.ChestFarm and LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart") then
            -- ค้นหากล่องสมบัติในเกม (ส่วนใหญ่จะอยู่ในโฟลเดอร์ Workspace หรือมีชื่อว่า Chest / TouchInterest)
            for _, obj in ipairs(workspace:GetDescendants()) do
                if not Config.ChestFarm then break end
                if obj.Name:lower():find("chest") and obj:IsA("BasePart") then
                    -- วาร์ปตัวละครไปหากล่อง
                    LocalPlayer.Character.HumanoidRootPart.CFrame = obj.CFrame
                    task.wait(0.3) -- หน่วงเวลานิดหน่อยเพื่อให้เก็บกล่องทัน
                end
            end
        end
    end
end)

-------------------------------------------------------------------
-- 2. ระบบลดความแล็ค (FPS Boost / Low Graphics)
-------------------------------------------------------------------
local function ToggleFPSBoost(state)
    if state then
        -- ปิดเอฟเฟกต์แสงเงา
        Lighting.GlobalShadows = false
        Lighting.FogEnd = 999999
        for _, v in ipairs(Lighting:GetChildren()) do
            if v:IsA("PostEffect") then
                v.Enabled = false
            end
        end
        -- ลดภาระกราฟิกของชิ้นส่วนในแมพ
        for _, v in ipairs(workspace:GetDescendants()) do
            if v:IsA("BasePart") then
                v.Material = Enum.Material.SmoothPlastic
                v.Reflectance = 0
            elseif v:IsA("Decal") or v:IsA("Texture") then
                v.Transparency = 1
            end
        end
    else
        Lighting.GlobalShadows = true
        for _, v in ipairs(Lighting:GetChildren()) do
            if v:IsA("PostEffect") then
                v.Enabled = true
            end
        end
    end
end

-------------------------------------------------------------------
-- ระบบ FOV Circle (วงกลมแสดงขอบเขตการล็อก)
-------------------------------------------------------------------
local FOVCircle = Drawing.new("Circle")
FOVCircle.Thickness = 2
FOVCircle.Color = Color3.fromRGB(0, 255, 128)
FOVCircle.Filled = false
FOVCircle.Transparency = 1
FOVCircle.Visible = false
FOVCircle.Radius = Config.AimbotFOV

RunService.RenderStepped:Connect(function()
    local mousePos = UserInputService:GetMouseLocation()
    FOVCircle.Position = Vector2.new(mousePos.X, mousePos.Y)
    FOVCircle.Radius = Config.AimbotFOV
    FOVCircle.Visible = Config.ShowFOVCircle
end)

-------------------------------------------------------------------
-- ระบบ Aimbot (ล็อกเป้าหมายในวง FOV)
-------------------------------------------------------------------
local function GetClosestHeadInFOV()
    local closestHead = nil
    local shortestDistance = Config.AimbotFOV
    local mousePos = UserInputService:GetMouseLocation()

    for _, player in ipairs(Players:GetPlayers()) do
        if player ~= LocalPlayer and player.Character and player.Character:FindFirstChild("Head") and player.Character:FindFirstChild("Humanoid") and player.Character.Humanoid.Health > 0 then
            local head = player.Character.Head
            local screenPos, onScreen = Camera:WorldToViewportPoint(head.Position)

            if onScreen then
                local distance = (Vector2.new(screenPos.X, screenPos.Y) - mousePos).Magnitude
                if distance < shortestDistance then
                    shortestDistance = distance
                    closestHead = head
                end
            end
        end
    end

    return closestHead
end

RunService.RenderStepped:Connect(function()
    if Config.AimbotEnabled then
        local targetHead = GetClosestHeadInFOV()
        if targetHead then
            Camera.CFrame = CFrame.new(Camera.CFrame.Position, targetHead.Position)
        end
    end
end)

-------------------------------------------------------------------
-- ระบบ Noclip & Speed/Jump
-------------------------------------------------------------------
RunService.Stepped:Connect(function()
    if Config.NoclipEnabled and LocalPlayer.Character then
        for _, part in ipairs(LocalPlayer.Character:GetDescendants()) do
            if part:IsA("BasePart") and part.CanCollide then
                part.CanCollide = false
            end
        end
    end

    if LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("Humanoid") then
        local humanoid = LocalPlayer.Character.Humanoid
        if Config.SpeedToggle then
            humanoid.WalkSpeed = Config.WalkSpeed
        end
        if Config.JumpToggle then
            humanoid.UseJumpPower = true
            humanoid.JumpPower = Config.JumpPower
        end
    end
end)

-------------------------------------------------------------------
-- ระบบ ESP (มองทะลุผู้เล่น)
-------------------------------------------------------------------
local function ApplyESP(player)
    if player == LocalPlayer then return end

    local function setupHighlight(character)
        if not character then return end
        
        local oldHighlight = character:FindFirstChild("BloxESP")
        if oldHighlight then oldHighlight:Destroy() end

        local highlight = Instance.new("Highlight")
        highlight.Name = "BloxESP"
        highlight.FillColor = Color3.fromRGB(255, 50, 50)
        highlight.OutlineColor = Color3.fromRGB(255, 255, 255)
        highlight.FillTransparency = 0.5
        highlight.OutlineTransparency = 0
        highlight.Enabled = Config.ESPEnabled
        highlight.Adornee = character
        highlight.Parent = character
    end

    if player.Character then
        setupHighlight(player.Character)
    end

    player.CharacterAdded:Connect(setupHighlight)
end

for _, player in ipairs(Players:GetPlayers()) do
    ApplyESP(player)
end

Players.PlayerAdded:Connect(ApplyESP)

local function UpdateESPStatus()
    for _, player in ipairs(Players:GetPlayers()) do
        if player.Character and player.Character:FindFirstChild("BloxESP") then
            player.Character.BloxESP.Enabled = Config.ESPEnabled
        end
    end
end

-------------------------------------------------------------------
-- UI สร้างด้วย Rayfield Library (ภาษาไทยทั้งหมด)
-------------------------------------------------------------------
local Window = Rayfield:CreateWindow({
   Name = "บล็อกฟุต - เมนูภาษาไทย",
   LoadingTitle = "กำลังโหลดระบบบล็อกฟุต...",
   LoadingSubtitle = "โดย Rayfield UI",
   ConfigurationSaving = { Enabled = false },
   KeySystem = false
})

-- Tab 1: ระบบฟาร์มและออโต้ (Farm)
local FarmTab = Window:CreateTab("ระบบฟาร์ม", 4483362458)

FarmTab:CreateSection("ระบบหาเงิน / เก็บของ")

FarmTab:CreateToggle({
   Name = "เปิดฟาร์มกล่องสมบัติอัตโนมัติ (Chest Farm)",
   CurrentValue = false,
   Flag = "ChestFarmToggle",
   Callback = function(Value)
       Config.ChestFarm = Value
   end,
})

-- Tab 2: ระบบต่อสู้ (Combat)
local CombatTab = Window:CreateTab("การต่อสู้", 4483362458)

CombatTab:CreateSection("ระบบล็อกเป้าหมาย (Aimbot)")

CombatTab:CreateToggle({
   Name = "เปิดใช้งาน ล็อกหัว (Aimbot)",
   CurrentValue = false,
   Flag = "AimbotToggle",
   Callback = function(Value)
       Config.AimbotEnabled = Value
   end,
})

CombatTab:CreateToggle({
   Name = "แสดงวงกลม FOV",
   CurrentValue = false,
   Flag = "ShowFOVToggle",
   Callback = function(Value)
       Config.ShowFOVCircle = Value
   end,
})

CombatTab:CreateSlider({
   Name = "ขนาด FOV (ปรับได้สูงสุด 360)",
   Range = {10, 360},
   Increment = 1,
   Suffix = " พิกเซล",
   CurrentValue = 100,
   Flag = "FOVSlider",
   Callback = function(Value)
       Config.AimbotFOV = Value
   end,
})

-- Tab 3: ตัวละครและการตั้งค่า (Player & Settings)
local PlayerTab = Window:CreateTab("ตัวละคร & ตั้งค่า", 4483362458)

PlayerTab:CreateSection("การมองเห็น & ลดแล็ค")

PlayerTab:CreateToggle({
   Name = "เปิดมองทะลุผู้เล่น (ESP)",
   CurrentValue = false,
   Flag = "ESPToggle",
   Callback = function(Value)
       Config.ESPEnabled = Value
       UpdateESPStatus()
   end,
})

PlayerTab:CreateToggle({
   Name = "เปิดโหมดลดความแล็ค (FPS Boost / ลบเงา)",
   CurrentValue = false,
   Flag = "FPSBoostToggle",
   Callback = function(Value)
       Config.FPSBoost = Value
       ToggleFPSBoost(Value)
   end,
})

PlayerTab:CreateSection("การเคลื่อนที่")

PlayerTab:CreateToggle({
   Name = "เปิดใช้งาน เดินทะลุกำแพง (Noclip)",
   CurrentValue = false,
   Flag = "NoclipToggle",
   Callback = function(Value)
       Config.NoclipEnabled = Value
   end,
})

PlayerTab:CreateToggle({
   Name = "เปิดใช้งาน เพิ่มความเร็วการเดิน",
   CurrentValue = false,
   Flag = "SpeedToggle",
   Callback = function(Value)
       Config.SpeedToggle = Value
   end,
})

PlayerTab:CreateSlider({
   Name = "ความเร็วในการเดิน (WalkSpeed)",
   Range = {16, 300},
   Increment = 1,
   Suffix = " สปีด",
   CurrentValue = 16,
   Flag = "SpeedSlider",
   Callback = function(Value)
       Config.WalkSpeed = Value
   end,
})

PlayerTab:CreateToggle({
   Name = "เปิดใช้งาน เพิ่มความสูงการกระโดด",
   CurrentValue = false,
   Flag = "JumpToggle",
   Callback = function(Value)
       Config.JumpToggle = Value
   end,
})

PlayerTab:CreateSlider({
   Name = "ความสูงการกระโดด (JumpPower)",
   Range = {50, 300},
   Increment = 1,
   Suffix = " พาวเวอร์",
   CurrentValue = 50,
   Flag = "JumpSlider",
   Callback = function(Value)
       Config.JumpPower = Value
   end,
})

Rayfield:Notify({
   Title = "บล็อกฟุตสคริปต์",
   Content = "โหลดเมนูภาษาไทยพร้อมฟาร์มกล่องและลดแล็คเรียบร้อย!",
   Duration = 3,
   Image = 4483362458,
})
