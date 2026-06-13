local Rayfield = loadstring(game:HttpGet('https://sirius.menu/rayfield'))()

local function PlayClickSound()
    local sound = Instance.new("Sound")
    sound.SoundId = "rbxassetid://91741510066624"
    sound.Volume = 10
    sound.Parent = game:GetService("SoundService")
    sound:Play()
    game:GetService("Debris"):AddItem(sound, 1)
end

local function PlayExecuteSound()
    local sound = Instance.new("Sound")
    sound.SoundId = "rbxassetid://71262389650741"
    sound.Volume = 15
    sound.Parent = game:GetService("SoundService")
    sound:Play()
    game:GetService("Debris"):AddItem(sound, 5)
end

PlayExecuteSound()

local Window = Rayfield:CreateWindow({
    Name = "👑 DÈÀTHDRÀGØÑ HUB V1 👑",
    LoadingTitle = "DD_ROCKY",
    LoadingSubtitle = "BEST GNG ŌF NEW SMITH",
    ConfigurationSaving = {
        Enabled = true,
        FolderName = "ENDLESS KA DADDY",
        FileName = "Main"
    },
    KeySystem = true,
    KeySettings = {
        Title = "DEATHDRAGON KEY",
        Subtitle = "Enter Key",
        Note = "ASK FOR ROCKY DAD 😝 ☠️☠️",
        FileName = "DDKey",
        SaveKey = false,
        GrabKeyFromSite = false,
        Key = {"DEATHAURA1"}
    }
})

local function sendChat(msg)
    local TextChatService = game:GetService("TextChatService")
    if TextChatService.ChatVersion == Enum.ChatVersion.TextChatService then
        local channel = TextChatService.TextChannels.RBXGeneral
        channel:SendAsync(msg)
    else
        game:GetService("ReplicatedStorage").DefaultChatSystemChatEvents.SayMessageRequest:FireServer(msg, "All")
    end
end

task.spawn(function()
    task.wait(3)
    sendChat("DEATH DRAGON 🚩🏴‍☠️ \n_____________________[THE KING 👑 LOADED 😎]____________________________FATHER OF ENDLESS 🍁🍁🍁🍁 SCRIPT BY ROCKY DEATH DRAGON OWNER")
    task.wait(3)
    sendChat(string.rep("🍁",25) .. "WAR LORD OF EGO EMPIRE 👑🤘😝😎😎👑\nENDLESS UR FATHER IS BACK")
    task.wait(3)
    sendChat("@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@\n DEATH DRAGON ☠️ ENDLESS KA PAPA LOADED 💀🚩")
end)

local TargetPlayer = nil
local BangSpeed = 1
local Toggles = {
    Bang = false, MouthBang = false, Headsit = false, FrontHeadsit = false,
    Orbit = false, Fling = false, Noclip = false, FlyWalk = false,
    AntiVoid = false, AntiBang = false, AntiFling = false, AntiSit = false,
    AntiAFK = false
}

local function GetPlayer(name)
    if not name or name == "" then return nil end
    name = name:lower()
    for _, p in pairs(game.Players:GetPlayers()) do
        if p.Name:lower():sub(1, #name) == name or p.DisplayName:lower():sub(1, #name) == name then
            return p
        end
    end
    return nil
end

local function Notify(title, text, duration)
    Rayfield:Notify({Title = title, Content = text, Duration = duration or 3})
end

local Tab1 = Window:CreateTab("INFO 👑", 4483362458)
Tab1:CreateLabel("MADE BY RØCKY 😎")
Tab1:CreateLabel("👑 DEATHDRAGON-FATHER ŌF NEW SMITH 💀😈")
Tab1:CreateLabel("ROBLOX ID-DD_ROCKY")
Tab1:CreateLabel("JO LE PANGA USKI MA CHODO NANGA LOL")
Tab1:CreateLabel("TOH MERE GNG WASIO AAG LAGA DO?🔥")
Tab1:CreateLabel("INSTAGRAM ID > R O C K Y")
Tab1:CreateLabel("━━━━━━━━━━━━━━━━━━━━")
Tab1:CreateLabel("🔥 VERSION 2.0 - FIXED & UPGRADED 🔥")
Tab1:CreateLabel("SCRIPT BY DEATHDRAGON ☠️")

local Tab2 = Window:CreateTab("TROLL 🌚", 4483362458)

Tab2:CreateInput({
    Name = "TARGET NAME",
    PlaceholderText = "Enter Name",
    Callback = function(Text)
        PlayClickSound()
        TargetPlayer = GetPlayer(Text)
        if TargetPlayer then
            Notify("✅ TARGET FOUND", TargetPlayer.Name, 2)
        else
            Notify("❌ NOT FOUND", "No player found", 2)
        end
    end
})

Tab2:CreateInput({
    Name = "SPEED",
    PlaceholderText = "Default 1",
    Callback = function(Text)
        BangSpeed = tonumber(Text) or 1
    end
})

Tab2:CreateButton({
    Name = "GOTO TARGET",
    Callback = function()
        PlayClickSound()
        if TargetPlayer and TargetPlayer.Character then
            game.Players.LocalPlayer.Character.HumanoidRootPart.CFrame = TargetPlayer.Character.HumanoidRootPart.CFrame
            Notify("🚀 TELEPORTED", "Went to " .. TargetPlayer.Name, 2)
        else
            Notify("❌ ERROR", "Target not found", 2)
        end
    end
})

local viewTargetActive = false
Tab2:CreateToggle({
    Name = "VIEW TARGET",
    CurrentValue = false,
    Callback = function(v)
        PlayClickSound()
        viewTargetActive = v
        if v and TargetPlayer and TargetPlayer.Character then
            workspace.CurrentCamera.CameraSubject = TargetPlayer.Character.Humanoid
            Notify("👁️ VIEW MODE", "Watching " .. TargetPlayer.Name, 2)
        elseif not v then
            workspace.CurrentCamera.CameraSubject = game.Players.LocalPlayer.Character.Humanoid
        end
    end
})

Tab2:CreateToggle({
    Name = "BANG",
    CurrentValue = false,
    Callback = function(v)
        PlayClickSound()
        Toggles.Bang = v
        if v and TargetPlayer then
            Notify("💥 BANG", "Target: " .. TargetPlayer.Name, 2)
        end
        spawn(function()
            while Toggles.Bang and task.wait() do
                pcall(function()
                    if TargetPlayer and TargetPlayer.Character then
                        game.Players.LocalPlayer.Character.HumanoidRootPart.CFrame = TargetPlayer.Character.HumanoidRootPart.CFrame * CFrame.new(0, 0, 1.5 + math.sin(tick()) * (BangSpeed * 15)) * 0.6
                    end
                end)
            end
        end)
    end
})

Tab2:CreateToggle({
    Name = "MOUTH BANG",
    CurrentValue = false,
    Callback = function(v)
        PlayClickSound()
        Toggles.MouthBang = v
        spawn(function()
            while Toggles.MouthBang and task.wait() do
                pcall(function()
                    if TargetPlayer and TargetPlayer.Character and TargetPlayer.Character:FindFirstChild("Head") then
                        game.Players.LocalPlayer.Character.HumanoidRootPart.CFrame = TargetPlayer.Character.Head.CFrame * CFrame.new(0, 0.2, -1.5 - math.sin(tick()) * (BangSpeed * 15)) * 0.6 * CFrame.Angles(0, math.pi, 0)
                    end
                end)
            end
        end)
    end
})

Tab2:CreateToggle({
    Name = "HEADSIT",
    CurrentValue = false,
    Callback = function(v)
        PlayClickSound()
        Toggles.Headsit = v
        spawn(function()
            while Toggles.Headsit and task.wait() do
                pcall(function()
                    if TargetPlayer and TargetPlayer.Character and TargetPlayer.Character:FindFirstChild("Head") then
                        game.Players.LocalPlayer.Character.HumanoidRootPart.CFrame = TargetPlayer.Character.Head.CFrame * CFrame.new(0, 1 + math.sin(tick()) * (BangSpeed * 15)) * 0.5
                    end
                end)
            end
        end)
    end
})

Tab2:CreateToggle({
    Name = "FRONTHEADSIT",
    CurrentValue = false,
    Callback = function(v)
        PlayClickSound()
        Toggles.FrontHeadsit = v
        spawn(function()
            while Toggles.FrontHeadsit and task.wait() do
                pcall(function()
                    if TargetPlayer and TargetPlayer.Character and TargetPlayer.Character:FindFirstChild("Head") then
                        game.Players.LocalPlayer.Character.HumanoidRootPart.CFrame = TargetPlayer.Character.Head.CFrame * CFrame.new(0, 0.4, -1 - math.sin(tick()) * (BangSpeed * 20)) * 0.5 * CFrame.Angles(0, math.pi, 0)
                    end
                end)
            end
        end)
    end
})

Tab2:CreateToggle({
    Name = "ORBIT",
    CurrentValue = false,
    Callback = function(v)
        PlayClickSound()
        Toggles.Orbit = v
        local angle = 0
        spawn(function()
            while Toggles.Orbit and task.wait() do
                pcall(function()
                    if TargetPlayer and TargetPlayer.Character then
                        angle = angle + (0.15 * BangSpeed)
                        game.Players.LocalPlayer.Character.HumanoidRootPart.CFrame = TargetPlayer.Character.HumanoidRootPart.CFrame * CFrame.Angles(0, angle, 0) * CFrame.new(0, 0, 4.5)
                    end
                end)
            end
        end)
    end
})

Tab2:CreateToggle({
    Name = "FLING",
    CurrentValue = false,
    Callback = function(v)
        PlayClickSound()
        Toggles.Fling = v
        spawn(function()
            while Toggles.Fling and task.wait() do
                pcall(function()
                    if TargetPlayer and TargetPlayer.Character then
                        local lp = game.Players.LocalPlayer.Character
                        lp.HumanoidRootPart.CFrame = TargetPlayer.Character.HumanoidRootPart.CFrame
                        lp.HumanoidRootPart.Velocity = Vector3.new(0, 3500, 0)
                        lp.HumanoidRootPart.RotVelocity = Vector3.new(0, 8000, 0)
                    end
                end)
            end
        end)
    end
})

local Tab3 = Window:CreateTab("SHIELD 🛡️", 4483362458)

Tab3:CreateToggle({
    Name = "Anti void",
    CurrentValue = false,
    Callback = function(v)
        PlayClickSound()
        Toggles.AntiVoid = v
        spawn(function()
            while Toggles.AntiVoid and task.wait() do
                pcall(function()
                    local hrp = game.Players.LocalPlayer.Character.HumanoidRootPart
                    if hrp.Position.Y < 0 then
                        hrp.Velocity = Vector3.new(0, 0, 0)
                        hrp.CFrame = CFrame.new(hrp.Position.X, 30, hrp.Position.Z)
                    end
                end)
            end
        end)
    end
})

Tab3:CreateToggle({
    Name = "Anti bang",
    CurrentValue = false,
    Callback = function(v)
        PlayClickSound()
        Toggles.AntiBang = v
        spawn(function()
            while Toggles.AntiBang and task.wait(0.05) do
                pcall(function()
                    local char = game.Players.LocalPlayer.Character
                    if char and char:FindFirstChild("HumanoidRootPart") then
                        char.HumanoidRootPart.CFrame = char.HumanoidRootPart.CFrame + Vector3.new(0, 15, 0)
                        task.wait(0.05)
                        char.HumanoidRootPart.CFrame = char.HumanoidRootPart.CFrame - Vector3.new(0, 15, 0)
                    end
                end)
            end
        end)
    end
})

Tab3:CreateToggle({
    Name = "Anti fling",
    CurrentValue = false,
    Callback = function(v)
        PlayClickSound()
        Toggles.AntiFling = v
        spawn(function()
            while Toggles.AntiFling and task.wait() do
                pcall(function()
                    local lp = game.Players.LocalPlayer.Character
                    if lp and lp:FindFirstChild("HumanoidRootPart") then
                        lp.HumanoidRootPart.Velocity = Vector3.new(0, 0, 0)
                        lp.HumanoidRootPart.RotVelocity = Vector3.new(0, 0, 0)
                        if lp:FindFirstChild("Humanoid") then
                            lp.Humanoid.PlatformStand = false
                        end
                    end
                end)
            end
        end)
    end
})

Tab3:CreateToggle({
    Name = "Anti sit",
    CurrentValue = false,
    Callback = function(v)
        PlayClickSound()
        Toggles.AntiSit = v
        spawn(function()
            while Toggles.AntiSit and task.wait(0.1) do
                pcall(function()
                    local humanoid = game.Players.LocalPlayer.Character:FindFirstChild("Humanoid")
                    if humanoid and humanoid.Sit then
                        humanoid.Sit = false
                    end
                end)
            end
        end)
    end
})

Tab3:CreateToggle({
    Name = "Anti afk",
    CurrentValue = false,
    Callback = function(v)
        PlayClickSound()
        Toggles.AntiAFK = v
        if v then
            game.Players.LocalPlayer.Character.HumanoidRootPart.Anchored = true
            Notify("🛡️ ANTI-AFK ON", "You won't be kicked", 2)
        else
            game.Players.LocalPlayer.Character.HumanoidRootPart.Anchored = false
        end
    end
})

Tab3:CreateButton({
    Name = "🚩 ANTI FAKEOUT 🚩",
    Callback = function()
        PlayClickSound()
        local ScreenGui = Instance.new("ScreenGui")
        local MainFrame = Instance.new("Frame")
        local ToggleButton = Instance.new("TextButton")
        local UIStroke = Instance.new("UIStroke")
        local Title = Instance.new("TextLabel")
        local SubTitle = Instance.new("TextLabel")
        local SpeedLabel = Instance.new("TextLabel")
        local SpeedInput = Instance.new("TextBox")
        local StartBtn = Instance.new("TextButton")
        local StopBtn = Instance.new("TextButton")
        
        ScreenGui.Parent = game.CoreGui
        ScreenGui.Name = "AutoFakeoutGUI"
        
        ToggleButton.Name = "ToggleButton"
        ToggleButton.Parent = ScreenGui
        ToggleButton.Position = UDim2.new(0.05, 0, 0.4, 0)
        ToggleButton.Size = UDim2.new(0, 50, 0, 50)
        ToggleButton.Text = "🚩"
        ToggleButton.TextSize = 30
        ToggleButton.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
        ToggleButton.BorderSizePixel = 0
        ToggleButton.Active = true
        ToggleButton.Draggable = true
        
        local ToggleStroke = Instance.new("UIStroke", ToggleButton)
        ToggleStroke.Thickness = 3
        ToggleStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
        
        MainFrame.Name = "MainFrame"
        MainFrame.Parent = ScreenGui
        MainFrame.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
        MainFrame.Position = UDim2.new(0.5, -200, 0.5, -200)
        MainFrame.Size = UDim2.new(0, 400, 0, 450)
        MainFrame.Visible = false
        MainFrame.Active = true
        MainFrame.Draggable = true
        
        local MainStroke = Instance.new("UIStroke", MainFrame)
        MainStroke.Thickness = 4
        
        spawn(function()
            while task.wait() do
                local hue = tick() % 5 / 5
                local pinkOrange = Color3.fromHSV(hue * 0.1, 0.8, 1)
                MainStroke.Color = pinkOrange
                ToggleStroke.Color = pinkOrange
            end
        end)
        
        Title.Parent = MainFrame
        Title.Size = UDim2.new(1, 0, 0, 50)
        Title.Text = "MADE BY RØÇKY 😎"
        Title.TextSize = 25
        Title.Font = Enum.Font.SourceSansBold
        Title.BackgroundTransparency = 1
        
        spawn(function()
            while task.wait() do
                local r = (math.sin(tick() * 5) * 0.5 + 0.5) * 255
                Title.TextColor3 = Color3.fromRGB(r, 0, 0)
            end
        end)
        
        SubTitle.Parent = MainFrame
        SubTitle.Position = UDim2.new(0, 0, 0.15, 0)
        SubTitle.Size = UDim2.new(1, 0, 0, 40)
        SubTitle.Text = "AUTO FAKEOUT"
        SubTitle.TextSize = 30
        SubTitle.BackgroundTransparency = 1
        
        spawn(function()
            while task.wait() do
                local color = (math.sin(tick() * 5) > 0) and Color3.new(0,0,0) or Color3.new(1,1,0)
                SubTitle.TextColor3 = color
            end
        end)
        
        SpeedLabel.Parent = MainFrame
        SpeedLabel.Position = UDim2.new(0, 0, 0.3, 0)
        SpeedLabel.Size = UDim2.new(1, 0, 0, 30)
        SpeedLabel.Text = "SET SPEED (Default: 1 - Max: 50)"
        SpeedLabel.BackgroundTransparency = 1
        
        SpeedInput.Parent = MainFrame
        SpeedInput.Position = UDim2.new(0.25, 0, 0.38, 0)
        SpeedInput.Size = UDim2.new(0.5, 0, 0, 40)
        SpeedInput.PlaceholderText = "1"
        SpeedInput.Text = "1"
        SpeedInput.BackgroundColor3 = Color3.fromRGB(40,40,40)
        SpeedInput.TextColor3 = Color3.new(1,1,1)
        SpeedInput.PlaceholderColor3 = Color3.fromRGB(200,200,200)
        
        spawn(function()
            while task.wait() do
                SpeedLabel.TextColor3 = (math.sin(tick()*5) > 0) and Color3.new(1,1,1) or Color3.new(0,1,0)
            end
        end)
        
        StartBtn.Parent = MainFrame
        StartBtn.Position = UDim2.new(0.1, 0, 0.55, 0)
        StartBtn.Size = UDim2.new(0.8, 0, 0, 50)
        StartBtn.Text = "START AUTO FAKEOUT"
        StartBtn.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
        StartBtn.Font = Enum.Font.SourceSansBold
        StartBtn.TextSize = 20
        
        spawn(function()
            while task.wait() do
                local col = (math.sin(tick()*3) > 0) and Color3.fromRGB(0,0,255) or Color3.fromRGB(100,50,0)
                StartBtn.TextColor3 = col
            end
        end)
        
        StopBtn.Parent = MainFrame
        StopBtn.Position = UDim2.new(0.1, 0, 0.75, 0)
        StopBtn.Size = UDim2.new(0.8, 0, 0, 50)
        StopBtn.Text = "STOP AUTO FAKEOUT"
        StopBtn.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
        StopBtn.TextColor3 = Color3.new(1,0,0)
        StopBtn.TextSize = 20
        
        local running = false
        local speed = 1
        
        ToggleButton.MouseButton1Click:Connect(function()
            MainFrame.Visible = not MainFrame.Visible
        end)
        
        StartBtn.MouseButton1Click:Connect(function()
            running = true
            speed = tonumber(SpeedInput.Text) or 1
            local player = game.Players.LocalPlayer
            local char = player.Character or player.CharacterAdded:Wait()
            local root = char:WaitForChild("HumanoidRootPart")
            while running do
                task.wait(0.1 / speed)
                local oldPos = root.CFrame
                root.CFrame = oldPos * CFrame.new(0, -500, 0)
                task.wait(0.01)
                root.CFrame = oldPos
                if speed >= 50 then
                    root.Velocity = Vector3.new(math.random(-500,500), 0, math.random(-500,500))
                end
            end
        end)
        
        StopBtn.MouseButton1Click:Connect(function()
            running = false
            local player = game.Players.LocalPlayer
            if player.Character and player.Character:FindFirstChild("HumanoidRootPart") then
                player.Character.HumanoidRootPart.Velocity = Vector3.new(0,0,0)
            end
        end)
    end
})

local Tab4 = Window:CreateTab("SPAM 💀", 4483362458)

-- ========== 1. DEATH DRAGON SPAM ==========
Tab4:CreateButton({
    Name = "DÈÀTHDRÀGØÑ SPAM 🏴‍☠️",
    Callback = function()
        PlayClickSound()
        
        local function send(msg)
            local TextChatService = game:GetService("TextChatService")
            if TextChatService.ChatVersion == Enum.ChatVersion.TextChatService then
                local channel = TextChatService.TextChannels.RBXGeneral
                channel:SendAsync(msg)
            else
                game:GetService("ReplicatedStorage").DefaultChatSystemChatEvents.SayMessageRequest:FireServer(msg, "All")
            end
        end
        
        task.spawn(function()
            local line = string.rep("_", 150)
            send(line.."[😎 DEATH DRAGON [THE KING] LOADED🦁]")
        end)
        
        local execMsg = [[
[☘️😎 DEATH DRAGON 🩷🔥] 
@@@@@@@@@@@@@@@@@ @@@@@@@@@@@@@@@@@ 
@@@@@@@@@@@@@@@@@ @@@@@@@@@@@@@@@@@ 
@@@@@@@@@@@@@@@@@ @@@@@@@@@@@@@@@@@ 
@@@@@@@@@@@@@@@@@ @@@@@@@@@@@@@@@@@ 
@@@@@@@@@ SPAM LOADED....💀 ]]
        print(execMsg)
        warn(execMsg)
        
        local ScreenGui = Instance.new("ScreenGui")
        local ToggleButton = Instance.new("TextButton")
        local UICorner_Toggle = Instance.new("UICorner")
        local MainFrame = Instance.new("Frame")
        local Title = Instance.new("TextLabel")
        local TargetInput = Instance.new("TextBox")
        local StyleInput = Instance.new("TextBox")
        local DelayInput = Instance.new("TextBox")
        local StartBtn = Instance.new("TextButton")
        local StopBtn = Instance.new("TextButton")
        local sound = Instance.new("Sound", game.Workspace)
        sound.SoundId = "rbxassetid://18667264971"
        sound:Play()
        
        ScreenGui.Parent = game.CoreGui
        ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
        ScreenGui.ResetOnSpawn = false
        
        ToggleButton.Name = "ToggleButton"
        ToggleButton.Parent = ScreenGui
        ToggleButton.Position = UDim2.new(0.05, 0, 0.2, 0)
        ToggleButton.Size = UDim2.new(0, 55, 0, 55)
        ToggleButton.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
        ToggleButton.Text = "🏴‍☠️"
        ToggleButton.TextSize = 30
        ToggleButton.TextColor3 = Color3.fromRGB(255, 255, 255)
        ToggleButton.Active = true
        ToggleButton.Draggable = true
        
        UICorner_Toggle.CornerRadius = UDim.new(0, 10)
        UICorner_Toggle.Parent = ToggleButton
        
        local ToggleStroke = Instance.new("UIStroke", ToggleButton)
        ToggleStroke.Thickness = 3
        
        task.spawn(function()
            while task.wait() do
                ToggleStroke.Color = Color3.fromRGB(255, 0, 0)
                task.wait(0.5)
                ToggleStroke.Color = Color3.fromRGB(255, 255, 0)
                task.wait(0.5)
            end
        end)
        
        MainFrame.Name = "MainFrame"
        MainFrame.Parent = ScreenGui
        MainFrame.BackgroundColor3 = Color3.fromRGB(15, 15, 15)
        MainFrame.Position = UDim2.new(0.35, 0, 0.25, 0)
        MainFrame.Size = UDim2.new(0, 280, 0, 430)
        MainFrame.Visible = false
        MainFrame.Active = true
        MainFrame.Draggable = true
        
        local RainbowGlow = Instance.new("UIStroke", MainFrame)
        RainbowGlow.Thickness = 3
        RainbowGlow.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
        
        task.spawn(function()
            while task.wait() do
                local hue = tick() % 5 / 5
                RainbowGlow.Color = Color3.fromHSV(hue, 1, 1)
            end
        end)
        
        Title.Parent = MainFrame
        Title.Size = UDim2.new(1, 0, 0, 40)
        Title.Text = "DÈÀTHDRÀØÑ HUB V1 👑"
        Title.TextColor3 = Color3.fromRGB(255, 255, 255)
        Title.BackgroundTransparency = 1
        Title.TextSize = 18
        Title.Font = Enum.Font.GothamBold
        
        local function CreateBox(obj, text, pos)
            obj.Parent = MainFrame
            obj.Size = UDim2.new(0, 240, 0, 38)
            obj.Position = pos
            obj.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
            obj.TextColor3 = Color3.fromRGB(255, 255, 255)
            obj.PlaceholderText = text
            obj.PlaceholderColor3 = Color3.fromRGB(150, 150, 150)
            obj.Font = Enum.Font.GothamBold
            obj.Text = ""
            obj.TextSize = 14
            local stroke = Instance.new("UIStroke", obj)
            stroke.Color = Color3.fromRGB(255, 0, 0)
            stroke.Thickness = 2
            Instance.new("UICorner", obj).CornerRadius = UDim.new(0, 8)
        end
        
        local targetLabel = Instance.new("TextLabel")
        targetLabel.Parent = MainFrame
        targetLabel.Size = UDim2.new(0, 100, 0, 20)
        targetLabel.Position = UDim2.new(0.07, 0, 0.12, 0)
        targetLabel.Text = "🎯 TARGET NAME"
        targetLabel.TextColor3 = Color3.fromRGB(255, 150, 150)
        targetLabel.BackgroundTransparency = 1
        targetLabel.TextSize = 13
        targetLabel.Font = Enum.Font.GothamBold
        
        CreateBox(TargetInput, "Enter player name", UDim2.new(0.07, 0, 0.2, 0))
        
        local styleLabel = Instance.new("TextLabel")
        styleLabel.Parent = MainFrame
        styleLabel.Size = UDim2.new(0, 100, 0, 20)
        styleLabel.Position = UDim2.new(0.07, 0, 0.42, 0)
        styleLabel.Text = "🎨 STYLE (@ or #)"
        styleLabel.TextColor3 = Color3.fromRGB(255, 200, 150)
        styleLabel.BackgroundTransparency = 1
        styleLabel.TextSize = 13
        styleLabel.Font = Enum.Font.GothamBold
        
        CreateBox(StyleInput, "e.g. @ or #", UDim2.new(0.07, 0, 0.5, 0))
        
        local delayLabel = Instance.new("TextLabel")
        delayLabel.Parent = MainFrame
        delayLabel.Size = UDim2.new(0, 100, 0, 20)
        delayLabel.Position = UDim2.new(0.07, 0, 0.72, 0)
        delayLabel.Text = "⏱️ DELAY (seconds)"
        delayLabel.TextColor3 = Color3.fromRGB(150, 255, 150)
        delayLabel.BackgroundTransparency = 1
        delayLabel.TextSize = 13
        delayLabel.Font = Enum.Font.GothamBold
        
        CreateBox(DelayInput, "1 = normal", UDim2.new(0.07, 0, 0.8, 0))
        DelayInput.Text = "1"
        
        StartBtn.Parent = MainFrame
        StartBtn.Size = UDim2.new(0, 110, 0, 40)
        StartBtn.Position = UDim2.new(0.07, 0, 0.88, 0)
        StartBtn.BackgroundColor3 = Color3.fromRGB(0, 180, 0)
        StartBtn.Text = "START SPAM"
        StartBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
        Instance.new("UICorner", StartBtn)
        
        StopBtn.Parent = MainFrame
        StopBtn.Size = UDim2.new(0, 110, 0, 40)
        StopBtn.Position = UDim2.new(0.53, 0, 0.88, 0)
        StopBtn.BackgroundColor3 = Color3.fromRGB(180, 0, 0)
        StopBtn.Text = "STOP SPAM"
        StopBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
        Instance.new("UICorner", StopBtn)
        
        local lines = {
            "TMKX MEH REACT 😃", "TMKX MEH DRAGON 🐉", "ITNA LALLU FYTER?🤣", "TMKX MEH RELATIONSHIP 🩷",
            "TMKX MEH HULK 🧌", "TMKX MEH GAS ⛽", "TMKX MEH CAT 😺", "TMKX MEH GODZILLA 💀",
            "TMKX MEH VENOM 🦂", "TMKX MEH HALWA 🎂", "DAFFN BY DD PAPA 😈", "TMKX MEH SIGMA 🗿",
            "TMKX MEH VOID 🔊", "LEAVE KARDE?😂", "TMKX MEH HAGGYS 🌚", "TMKX MEH NEW SMITH 🏠",
            "TMKX MEH DOOR 🚪", "TMKX MEH BEAST 💥", "DEATH DRAGON KA SCRIPT 😇", "TMKX MEH SEA 🌊",
            "TMKX MEH RAINBOW 🌈", "TMKX MEH SHIP 🚢", "TMKX MEH HUG 🫂", "TMKX MEH CHAIR 🪑",
            "BOL ROCKY P3PA", "TMKX MEH PARLE G 🍪", "RØCKY ON TOP👑", "TMKX MEH ALPHA",
            "TMKX MEH CHAOS", "TMKX MEH BUILDING", "TMKX ME 🧼 Soap", "TMKX ME 🪥 Toothbrush"
        }
        
        local spamming = false
        
        ToggleButton.MouseButton1Click:Connect(function()
            MainFrame.Visible = not MainFrame.Visible
        end)
        
        local function getSpamText(target, symbol)
            local s = (symbol ~= "" and symbol) or "@"
            local topSep = string.rep(s, 25)
            local midSep = string.rep(s, 35)
            local selected = lines[math.random(1, #lines)]
            if target == nil or target == "" then target = "TARGET" end
            return "DEATHDRAGON😎\n" .. topSep .. "\n" .. midSep .. "\n" .. topSep .. "\n[" .. target .. "] " .. selected
        end
        
        StartBtn.MouseButton1Click:Connect(function()
            if spamming then return end
            spamming = true
            local target = TargetInput.Text
            if target == "" or target == nil then target = "TARGET" end
            local symbol = StyleInput.Text
            task.spawn(function()
                while spamming do
                    local waitTime = tonumber(DelayInput.Text) or 1
                    if waitTime < 0.3 then waitTime = 0.3 end
                    send(getSpamText(target, symbol))
                    task.wait(waitTime)
                end
            end)
        end)
        
        StopBtn.MouseButton1Click:Connect(function()
            spamming = false
        end)
        
        local UIS = game:GetService("UserInputService")
        
        local function MakeDraggable(obj)
            local dragStart, startPos, dragging
            obj.InputBegan:Connect(function(input)
                if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
                    dragging = true
                    dragStart = input.Position
                    startPos = obj.Position
                end
            end)
            UIS.InputChanged:Connect(function(input)
                if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
                    local delta = input.Position - dragStart
                    obj.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
                end
            end)
            UIS.InputEnded:Connect(function(input)
                if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
                    dragging = false
                end
            end)
        end
        
        MakeDraggable(ToggleButton)
        MakeDraggable(MainFrame)
    end
})

-- ========== 2. ROCKY SPAM (NAYA ADD KIA) ==========
Tab4:CreateButton({
    Name = "RØCKY SPAM 👑",
    Callback = function()
        PlayClickSound()
        
        local function send(msg)
            local TextChatService = game:GetService("TextChatService")
            if TextChatService.ChatVersion == Enum.ChatVersion.TextChatService then
                local channel = TextChatService.TextChannels.RBXGeneral
                channel:SendAsync(msg)
            else
                game:GetService("ReplicatedStorage").DefaultChatSystemChatEvents.SayMessageRequest:FireServer(msg, "All")
            end
        end
        
        task.spawn(function()
            local line = string.rep("_", 150)
            send(line.."[😎 RØÇKY [THE PAP3] LOADED🦁]")
        end)
        
        local execMsg = [[
       [☘️😎 ROCKY 🩷🔥]
@@@@@@@@@@@@@@@@@
@@@@@@@@@@@@@@@@@
@@@@@@@@@@@@@@@@@
@@@@@@@@@@@@@@@@@
@@@@@@@@@@@@@@@@@
@@@@@@@@@@@@@@@@@
@@@@@@@@@@@@@@@@@
@@@@@@@@@@@@@@@@@
@@@@@@@@@
              SPAM LOADED....💀
]]
        print(execMsg)
        warn(execMsg)
        
        local ScreenGui = Instance.new("ScreenGui")
        local ToggleButton = Instance.new("TextButton")
        local UICorner_Toggle = Instance.new("UICorner")
        local MainFrame = Instance.new("Frame")
        local Title = Instance.new("TextLabel")
        local TargetInput = Instance.new("TextBox")
        local StyleInput = Instance.new("TextBox")
        local DelayInput = Instance.new("TextBox")
        local StartBtn = Instance.new("TextButton")
        local StopBtn = Instance.new("TextButton")
        local sound = Instance.new("Sound", game.Workspace)
        sound.SoundId = "rbxassetid://18667264971"
        sound:Play()
        
        ScreenGui.Parent = game.CoreGui
        ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
        ScreenGui.ResetOnSpawn = false
        
        ToggleButton.Name = "ToggleButton"
        ToggleButton.Parent = ScreenGui
        ToggleButton.Position = UDim2.new(0.05, 0, 0.2, 0)
        ToggleButton.Size = UDim2.new(0, 55, 0, 55)
        ToggleButton.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
        ToggleButton.Text = "💢"
        ToggleButton.TextSize = 30
        ToggleButton.TextColor3 = Color3.fromRGB(255, 255, 255)
        ToggleButton.Active = true
        ToggleButton.Draggable = true
        
        UICorner_Toggle.CornerRadius = UDim.new(0, 10)
        UICorner_Toggle.Parent = ToggleButton
        
        local ToggleStroke = Instance.new("UIStroke", ToggleButton)
        ToggleStroke.Thickness = 3
        
        task.spawn(function()
            while task.wait() do
                ToggleStroke.Color = Color3.fromRGB(255, 0, 0)
                task.wait(0.5)
                ToggleStroke.Color = Color3.fromRGB(255, 255, 0)
                task.wait(0.5)
            end
        end)
        
        MainFrame.Name = "MainFrame"
        MainFrame.Parent = ScreenGui
        MainFrame.BackgroundColor3 = Color3.fromRGB(15, 15, 15)
        MainFrame.Position = UDim2.new(0.35, 0, 0.25, 0)
        MainFrame.Size = UDim2.new(0, 280, 0, 350)
        MainFrame.Visible = false
        MainFrame.Active = true
        MainFrame.Draggable = true
        
        local RainbowGlow = Instance.new("UIStroke", MainFrame)
        RainbowGlow.Thickness = 3
        RainbowGlow.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
        
        task.spawn(function()
            while task.wait() do
                local hue = tick() % 5 / 5
                RainbowGlow.Color = Color3.fromHSV(hue, 1, 1)
            end
        end)
        
        Title.Parent = MainFrame
        Title.Size = UDim2.new(1, 0, 0, 40)
        Title.Text = "ROCKY DÀD 👑"
        Title.TextColor3 = Color3.fromRGB(255, 255, 255)
        Title.BackgroundTransparency = 1
        Title.TextSize = 18
        Title.Font = Enum.Font.GothamBold
        
        local function CreateBox(obj, text, pos)
            obj.Parent = MainFrame
            obj.Size = UDim2.new(0, 240, 0, 38)
            obj.Position = pos
            obj.BackgroundColor3 = Color3.fromRGB(200, 0, 0)
            obj.TextColor3 = Color3.fromRGB(255, 255, 255)
            obj.PlaceholderText = text
            obj.PlaceholderColor3 = Color3.fromRGB(255, 255, 255)
            obj.Font = Enum.Font.GothamBold
            obj.Text = ""
            local stroke = Instance.new("UIStroke", obj)
            stroke.Color = Color3.fromRGB(255, 255, 255)
            stroke.Thickness = 2
            Instance.new("UICorner", obj).CornerRadius = UDim.new(0, 6)
        end
        
        CreateBox(TargetInput, "[ENTER R4DI NAME]", UDim2.new(0.07, 0, 0.2, 0))
        CreateBox(StyleInput, "[STYLE] e.g. @", UDim2.new(0.07, 0, 0.35, 0))
        CreateBox(DelayInput, "[DELAY] + Slow / - Fast", UDim2.new(0.07, 0, 0.5, 0))
        DelayInput.Text = "1"
        
        StartBtn.Parent = MainFrame
        StartBtn.Size = UDim2.new(0, 110, 0, 45)
        StartBtn.Position = UDim2.new(0.07, 0, 0.75, 0)
        StartBtn.BackgroundColor3 = Color3.fromRGB(0, 180, 0)
        StartBtn.Text = "START"
        StartBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
        Instance.new("UICorner", StartBtn)
        
        StopBtn.Parent = MainFrame
        StopBtn.Size = UDim2.new(0, 110, 0, 45)
        StopBtn.Position = UDim2.new(0.53, 0, 0.75, 0)
        StopBtn.BackgroundColor3 = Color3.fromRGB(180, 0, 0)
        StopBtn.Text = "STOP"
        StopBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
        Instance.new("UICorner", StopBtn)
        
        local spamming = false
        
        ToggleButton.MouseButton1Click:Connect(function()
            MainFrame.Visible = not MainFrame.Visible
        end)
        
        local rockyLines = {
            "TMKX MEH REACT 😃", "TMKX MEH DRAGON 🐉", "ITNA LALLU FYTER?🤣", 
            "TMKX MEH RELATIONSHIP 🩷", "TMKX MEH HULK 🧌", "TMKX MEH GAS ⛽",
            "TMKX MEH CAT 😺", "TMKX MEH GODZILLA 💀", "TMKX MEH VENOM 🦂",
            "TMKX MEH HALWA 🎂", "DAFFN BY DD PAPA 😈", "TMKX MEH SIGMA 🗿",
            "TMKX MEH VOID 🔊", "LEAVE KARDE?😂", "TMKX MEH HAGGYS 🌚",
            "TMKX MEH NEW SMITH 🏠", "TMKX MEH DOOR 🚪", "TMKX MEH BEAST 💥",
            "RØCKY DAD KA SCRIPT 😇", "TMKX MEH SEA 🌊", "TMKX MEH RAINBOW 🌈",
            "TMKX MEH SHIP 🚢", "TMKX MEH HUG 🫂", "TMKX MEH CHAIR 🪑",
            "BOL ROCKY P3PA", "TMKX MEH PARLE G 🍪", "ROCKU ON TOP👑",
            "TMKX MEH ALPHA", "TMKX MEH CHAOS", "TMKX MEH BUILDING",
            "TMKX ME 🪑 Chair", "TMKX ME 🛋️ Sofa", "TMKX ME 🛏️ Bed", "TMKX ME 🗝️ Key",
            "TMKX ME 🚪 Door", "TMKX ME 🧼 Soap", "TMKX ME 🪥 Toothbrush", "TMKX ME 🧴 Shampoo"
        }
        
        local function getSpamText(target, symbol)
            local s = (symbol ~= "" and symbol) or "@"
            local topSep = string.rep(s, 25)
            local midSep = string.rep(s, 35)
            local selected = rockyLines[math.random(1, #rockyLines)]
            if target == nil or target == "" then target = "TARGET" end
            return "SCRIPT BY ROCKY😎\n" .. topSep .. "\n" .. midSep .. "\n" .. topSep .. "\n[" .. target .. "] " .. selected
        end
        
        StartBtn.MouseButton1Click:Connect(function()
            if spamming then return end
            spamming = true
            local target = TargetInput.Text
            if target == "" or target == nil then target = "TARGET" end
            local symbol = StyleInput.Text
            task.spawn(function()
                while spamming do
                    local waitTime = tonumber(DelayInput.Text) or 1
                    if waitTime < 0.3 then waitTime = 0.3 end
                    send(getSpamText(target, symbol))
                    task.wait(waitTime)
                end
            end)
        end)
        
        StopBtn.MouseButton1Click:Connect(function()
            spamming = false
        end)
        
        local UIS = game:GetService("UserInputService")
        
        local function MakeDraggable(obj)
            local dragStart, startPos, dragging
            obj.InputBegan:Connect(function(input)
                if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
                    dragging = true
                    dragStart = input.Position
                    startPos = obj.Position
                end
            end)
            UIS.InputChanged:Connect(function(input)
                if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
                    local delta = input.Position - dragStart
                    obj.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
                end
            end)
            UIS.InputEnded:Connect(function(input)
                if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
                    dragging = false
                end
            end)
        end
        
        MakeDraggable(ToggleButton)
        MakeDraggable(MainFrame)
    end
})

-- ========== 3. FORBID SPAMMER ==========
Tab4:CreateButton({
    Name = "FORBID SPAMMER",
    Callback = function()
        PlayClickSound()
        loadstring(game:HttpGet("https://rawscripts.net/raw/Brookhaven-RP-Forbid-Spammer-149128"))()
    end
})

-- ========== 4. SYSTEM X ROCKY ==========
Tab4:CreateButton({
    Name = "SYSTEM X ROCKY 🚀",
    Callback = function()
        PlayClickSound()
        local function send(msg)
            local TextChatService = game:GetService("TextChatService")
            if TextChatService.ChatVersion == Enum.ChatVersion.TextChatService then
                local channel = TextChatService.TextChannels.RBXGeneral
                channel:SendAsync(msg)
            else
                game:GetService("ReplicatedStorage").DefaultChatSystemChatEvents.SayMessageRequest:FireServer(msg, "All")
            end
        end
        
        task.spawn(function()
            local line = string.rep("_", 150)
            send(line.."[😎 SYSTEM [THE KING] LOADED🦁]")
        end)
        
        local execMsg = [[
[☘️😎 SYSTEM X ROCKY 🩷🔥] 
@@@@@@@@@@@@@@@@@ @@@@@@@@@@@@@@@@@ 
@@@@@@@@@@@@@@@@@ @@@@@@@@@@@@@@@@@ 
@@@@@@@@@@@@@@@@@ @@@@@@@@@@@@@@@@@ 
@@@@@@@@@@@@@@@@@ @@@@@@@@@@@@@@@@@ 
@@@@@@@@@ SPAM LOADED....💀 ]]
        print(execMsg)
        warn(execMsg)
        
        local ScreenGui = Instance.new("ScreenGui")
        local ToggleButton = Instance.new("TextButton")
        local UICorner_Toggle = Instance.new("UICorner")
        local MainFrame = Instance.new("Frame")
        local Title = Instance.new("TextLabel")
        local TargetInput = Instance.new("TextBox")
        local StyleInput = Instance.new("TextBox")
        local DelayInput = Instance.new("TextBox")
        local StartBtn = Instance.new("TextButton")
        local StopBtn = Instance.new("TextButton")
        local sound = Instance.new("Sound", game.Workspace)
        sound.SoundId = "rbxassetid://18667264971"
        sound:Play()
        
        ScreenGui.Parent = game.CoreGui
        ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
        ScreenGui.ResetOnSpawn = false
        
        ToggleButton.Name = "ToggleButton"
        ToggleButton.Parent = ScreenGui
        ToggleButton.Position = UDim2.new(0.05, 0, 0.2, 0)
        ToggleButton.Size = UDim2.new(0, 55, 0, 55)
        ToggleButton.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
        ToggleButton.Text = "🚀"
        ToggleButton.TextSize = 30
        ToggleButton.TextColor3 = Color3.fromRGB(255, 255, 255)
        ToggleButton.Active = true
        ToggleButton.Draggable = true
        
        UICorner_Toggle.CornerRadius = UDim.new(0, 10)
        UICorner_Toggle.Parent = ToggleButton
        
        local ToggleStroke = Instance.new("UIStroke", ToggleButton)
        ToggleStroke.Thickness = 3
        
        task.spawn(function()
            while task.wait() do
                ToggleStroke.Color = Color3.fromRGB(255, 0, 0)
                task.wait(0.5)
                ToggleStroke.Color = Color3.fromRGB(255, 255, 0)
                task.wait(0.5)
            end
        end)
        
        MainFrame.Name = "MainFrame"
        MainFrame.Parent = ScreenGui
        MainFrame.BackgroundColor3 = Color3.fromRGB(15, 15, 15)
        MainFrame.Position = UDim2.new(0.35, 0, 0.25, 0)
        MainFrame.Size = UDim2.new(0, 280, 0, 350)
        MainFrame.Visible = false
        MainFrame.Active = true
        MainFrame.Draggable = true
        
        local RainbowGlow = Instance.new("UIStroke", MainFrame)
        RainbowGlow.Thickness = 3
        RainbowGlow.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
        
        task.spawn(function()
            while task.wait() do
                local hue = tick() % 5 / 5
                RainbowGlow.Color = Color3.fromHSV(hue, 1, 1)
            end
        end)
        
        Title.Parent = MainFrame
        Title.Size = UDim2.new(1, 0, 0, 40)
        Title.Text = "SYSTEM X ROCKY"
        Title.TextColor3 = Color3.fromRGB(255, 255, 255)
        Title.BackgroundTransparency = 1
        Title.TextSize = 18
        Title.Font = Enum.Font.GothamBold
        
        local function CreateBox(obj, text, pos)
            obj.Parent = MainFrame
            obj.Size = UDim2.new(0, 240, 0, 38)
            obj.Position = pos
            obj.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
            obj.TextColor3 = Color3.fromRGB(255, 255, 255)
            obj.PlaceholderText = text
            obj.PlaceholderColor3 = Color3.fromRGB(150, 150, 150)
            obj.Font = Enum.Font.GothamBold
            obj.Text = ""
            obj.TextSize = 14
            local stroke = Instance.new("UIStroke", obj)
            stroke.Color = Color3.fromRGB(255, 0, 0)
            stroke.Thickness = 2
            Instance.new("UICorner", obj).CornerRadius = UDim.new(0, 8)
        end
        
        local targetLabel = Instance.new("TextLabel")
        targetLabel.Parent = MainFrame
        targetLabel.Size = UDim2.new(0, 100, 0, 20)
        targetLabel.Position = UDim2.new(0.07, 0, 0.12, 0)
        targetLabel.Text = "🎯 TARGET NAME"
        targetLabel.TextColor3 = Color3.fromRGB(255, 150, 150)
        targetLabel.BackgroundTransparency = 1
        targetLabel.TextSize = 13
        targetLabel.Font = Enum.Font.GothamBold
        
        CreateBox(TargetInput, "Enter player name", UDim2.new(0.07, 0, 0.2, 0))
        
        local styleLabel = Instance.new("TextLabel")
        styleLabel.Parent = MainFrame
        styleLabel.Size = UDim2.new(0, 100, 0, 20)
        styleLabel.Position = UDim2.new(0.07, 0, 0.42, 0)
        styleLabel.Text = "🎨 STYLE (@ or #)"
        styleLabel.TextColor3 = Color3.fromRGB(255, 200, 150)
        styleLabel.BackgroundTransparency = 1
        styleLabel.TextSize = 13
        styleLabel.Font = Enum.Font.GothamBold
        
        CreateBox(StyleInput, "e.g. @ or #", UDim2.new(0.07, 0, 0.5, 0))
        
        local delayLabel = Instance.new("TextLabel")
        delayLabel.Parent = MainFrame
        delayLabel.Size = UDim2.new(0, 100, 0, 20)
        delayLabel.Position = UDim2.new(0.07, 0, 0.72, 0)
        delayLabel.Text = "⏱️ DELAY (seconds)"
        delayLabel.TextColor3 = Color3.fromRGB(150, 255, 150)
        delayLabel.BackgroundTransparency = 1
        delayLabel.TextSize = 13
        delayLabel.Font = Enum.Font.GothamBold
        
        CreateBox(DelayInput, "1 = normal", UDim2.new(0.07, 0, 0.8, 0))
        DelayInput.Text = "1"
        
        StartBtn.Parent = MainFrame
        StartBtn.Size = UDim2.new(0, 110, 0, 40)
        StartBtn.Position = UDim2.new(0.07, 0, 0.88, 0)
        StartBtn.BackgroundColor3 = Color3.fromRGB(0, 180, 0)
        StartBtn.Text = "START SPAM"
        StartBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
        Instance.new("UICorner", StartBtn)
        
        StopBtn.Parent = MainFrame
        StopBtn.Size = UDim2.new(0, 110, 0, 40)
        StopBtn.Position = UDim2.new(0.53, 0, 0.88, 0)
        StopBtn.BackgroundColor3 = Color3.fromRGB(180, 0, 0)
        StopBtn.Text = "STOP SPAM"
        StopBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
        Instance.new("UICorner", StopBtn)
        
        local lines = {
            "TMKX MEH REACT 😃", "TMKX MEH DRAGON 🐉", "ITNA LALLU FYTER?🤣", "TMKX MEH RELATIONSHIP 🩷",
            "TMKX MEH HULK 🧌", "TMKX MEH GAS ⛽", "TMKX MEH CAT 😺", "TMKX MEH GODZILLA 💀",
            "TMKX MEH VENOM 🦂", "TMKX MEH HALWA 🎂", "DAFFN BY DD PAPA 😈", "TMKX MEH SIGMA 🗿",
            "TMKX MEH VOID 🔊", "LEAVE KARDE?😂", "TMKX MEH HAGGYS 🌚", "TMKX MEH NEW SMITH 🏠",
            "TMKX MEH DOOR 🚪", "TMKX MEH BEAST 💥", "DEATH DRAGON KA SCRIPT 😇", "TMKX MEH SEA 🌊",
            "TMKX MEH RAINBOW 🌈", "TMKX MEH SHIP 🚢", "TMKX MEH HUG 🫂", "TMKX MEH CHAIR 🪑",
            "BOL SYSTEM PAPA", "TMKX MEH PARLE G 🍪", "SYSTEM ON TOP 👑", "TMKX MEH ALPHA",
            "TMKX MEH CHAOS", "TMKX MEH BUILDING", "TMKX ME 🪑 Chair", "TMKX ME 🧼 Soap"
        }
        
        local spamming = false
        
        ToggleButton.MouseButton1Click:Connect(function()
            MainFrame.Visible = not MainFrame.Visible
        end)
        
        local function getSpamText(target, symbol)
            local s = (symbol ~= "" and symbol) or "@"
            local topSep = string.rep(s, 25)
            local midSep = string.rep(s, 35)
            local selected = lines[math.random(1, #lines)]
            if target == nil or target == "" then target = "TARGET" end
            return "SYSTEM X ROCKY😎\n" .. topSep .. "\n" .. midSep .. "\n" .. topSep .. "\n[" .. target .. "] " .. selected
        end
        
        StartBtn.MouseButton1Click:Connect(function()
            if spamming then return end
            spamming = true
            local target = TargetInput.Text
            if target == "" or target == nil then target = "TARGET" end
            local symbol = StyleInput.Text
            task.spawn(function()
                while spamming do
                    local waitTime = tonumber(DelayInput.Text) or 1
                    if waitTime < 0.3 then waitTime = 0.3 end
                    send(getSpamText(target, symbol))
                    task.wait(waitTime)
                end
            end)
        end)
        
        StopBtn.MouseButton1Click:Connect(function()
            spamming = false
        end)
        
        local UIS = game:GetService("UserInputService")
        
        local function MakeDraggable(obj)
            local dragStart, startPos, dragging
            obj.InputBegan:Connect(function(input)
                if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
                    dragging = true
                    dragStart = input.Position
                    startPos = obj.Position
                end
            end)
            UIS.InputChanged:Connect(function(input)
                if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
                    local delta = input.Position - dragStart
                    obj.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
                end
            end)
            UIS.InputEnded:Connect(function(input)
                if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
                    dragging = false
                end
            end)
        end
        
        MakeDraggable(ToggleButton)
        MakeDraggable(MainFrame)
    end
})

-- ========== 5. ADARSH X ROCKY ==========
Tab4:CreateButton({
    Name = "ADARSH X ROCKY 🤘",
    Callback = function()
        PlayClickSound()
        local function send(msg)
            local TextChatService = game:GetService("TextChatService")
            if TextChatService.ChatVersion == Enum.ChatVersion.TextChatService then
                local channel = TextChatService.TextChannels.RBXGeneral
                channel:SendAsync(msg)
            else
                game:GetService("ReplicatedStorage").DefaultChatSystemChatEvents.SayMessageRequest:FireServer(msg, "All")
            end
        end
        
        task.spawn(function()
            local line = string.rep("_", 150)
            send(line.."[😎 ADARSH [THE KING] LOADED🦁]")
        end)
        
        local execMsg = [[
[☘️😎 ADARSH X R4CKY 🩷🔥] 
@@@@@@@@@@@@@@@@@ @@@@@@@@@@@@@@@@@ 
@@@@@@@@@@@@@@@@@ @@@@@@@@@@@@@@@@@ 
@@@@@@@@@@@@@@@@@ @@@@@@@@@@@@@@@@@ 
@@@@@@@@@@@@@@@@@ @@@@@@@@@@@@@@@@@ 
@@@@@@@@@ SPAM LOADED....💀 ]]
        print(execMsg)
        warn(execMsg)
        
        local ScreenGui = Instance.new("ScreenGui")
        local ToggleButton = Instance.new("TextButton")
        local UICorner_Toggle = Instance.new("UICorner")
        local MainFrame = Instance.new("Frame")
        local Title = Instance.new("TextLabel")
        local TargetInput = Instance.new("TextBox")
        local StyleInput = Instance.new("TextBox")
        local DelayInput = Instance.new("TextBox")
        local StartBtn = Instance.new("TextButton")
        local StopBtn = Instance.new("TextButton")
        local sound = Instance.new("Sound", game.Workspace)
        sound.SoundId = "rbxassetid://18667264971"
        sound:Play()
        
        ScreenGui.Parent = game.CoreGui
        ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
        ScreenGui.ResetOnSpawn = false
        
        ToggleButton.Name = "ToggleButton"
        ToggleButton.Parent = ScreenGui
        ToggleButton.Position = UDim2.new(0.05, 0, 0.2, 0)
        ToggleButton.Size = UDim2.new(0, 55, 0, 55)
        ToggleButton.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
        ToggleButton.Text = "🤘"
        ToggleButton.TextSize = 30
        ToggleButton.TextColor3 = Color3.fromRGB(255, 255, 255)
        ToggleButton.Active = true
        ToggleButton.Draggable = true
        
        UICorner_Toggle.CornerRadius = UDim.new(0, 10)
        UICorner_Toggle.Parent = ToggleButton
        
        local ToggleStroke = Instance.new("UIStroke", ToggleButton)
        ToggleStroke.Thickness = 3
        
        task.spawn(function()
            while task.wait() do
                ToggleStroke.Color = Color3.fromRGB(255, 0, 0)
                task.wait(0.5)
                ToggleStroke.Color = Color3.fromRGB(255, 255, 0)
                task.wait(0.5)
            end
        end)
        
        MainFrame.Name = "MainFrame"
        MainFrame.Parent = ScreenGui
        MainFrame.BackgroundColor3 = Color3.fromRGB(15, 15, 15)
        MainFrame.Position = UDim2.new(0.35, 0, 0.25, 0)
        MainFrame.Size = UDim2.new(0, 280, 0, 350)
        MainFrame.Visible = false
        MainFrame.Active = true
        MainFrame.Draggable = true
        
        local RainbowGlow = Instance.new("UIStroke", MainFrame)
        RainbowGlow.Thickness = 3
        RainbowGlow.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
        
        task.spawn(function()
            while task.wait() do
                local hue = tick() % 5 / 5
                RainbowGlow.Color = Color3.fromHSV(hue, 1, 1)
            end
        end)
        
        Title.Parent = MainFrame
        Title.Size = UDim2.new(1, 0, 0, 40)
        Title.Text = "ÀDÂRSH X RØÇKY 👑"
        Title.TextColor3 = Color3.fromRGB(255, 255, 255)
        Title.BackgroundTransparency = 1
        Title.TextSize = 18
        Title.Font = Enum.Font.GothamBold
        
        local function CreateBox(obj, text, pos)
            obj.Parent = MainFrame
            obj.Size = UDim2.new(0, 240, 0, 38)
            obj.Position = pos
            obj.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
            obj.TextColor3 = Color3.fromRGB(255, 255, 255)
            obj.PlaceholderText = text
            obj.PlaceholderColor3 = Color3.fromRGB(150, 150, 150)
            obj.Font = Enum.Font.GothamBold
            obj.Text = ""
            obj.TextSize = 14
            local stroke = Instance.new("UIStroke", obj)
            stroke.Color = Color3.fromRGB(255, 0, 0)
            stroke.Thickness = 2
            Instance.new("UICorner", obj).CornerRadius = UDim.new(0, 8)
        end
        
        local targetLabel = Instance.new("TextLabel")
        targetLabel.Parent = MainFrame
        targetLabel.Size = UDim2.new(0, 100, 0, 20)
        targetLabel.Position = UDim2.new(0.07, 0, 0.12, 0)
        targetLabel.Text = "🎯 TARGET NAME"
        targetLabel.TextColor3 = Color3.fromRGB(255, 150, 150)
        targetLabel.BackgroundTransparency = 1
        targetLabel.TextSize = 13
        targetLabel.Font = Enum.Font.GothamBold
        
        CreateBox(TargetInput, "Enter player name", UDim2.new(0.07, 0, 0.2, 0))
        
        local styleLabel = Instance.new("TextLabel")
        styleLabel.Parent = MainFrame
        styleLabel.Size = UDim2.new(0, 100, 0, 20)
        styleLabel.Position = UDim2.new(0.07, 0, 0.42, 0)
        styleLabel.Text = "🎨 STYLE (@ or #)"
        styleLabel.TextColor3 = Color3.fromRGB(255, 200, 150)
        styleLabel.BackgroundTransparency = 1
        styleLabel.TextSize = 13
        styleLabel.Font = Enum.Font.GothamBold
        
        CreateBox(StyleInput, "e.g. @ or #", UDim2.new(0.07, 0, 0.5, 0))
        
        local delayLabel = Instance.new("TextLabel")
        delayLabel.Parent = MainFrame
        delayLabel.Size = UDim2.new(0, 100, 0, 20)
        delayLabel.Position = UDim2.new(0.07, 0, 0.72, 0)
        delayLabel.Text = "⏱️ DELAY (seconds)"
        delayLabel.TextColor3 = Color3.fromRGB(150, 255, 150)
        delayLabel.BackgroundTransparency = 1
        delayLabel.TextSize = 13
        delayLabel.Font = Enum.Font.GothamBold
        
        CreateBox(DelayInput, "1 = normal", UDim2.new(0.07, 0, 0.8, 0))
        DelayInput.Text = "1"
        
        StartBtn.Parent = MainFrame
        StartBtn.Size = UDim2.new(0, 110, 0, 40)
        StartBtn.Position = UDim2.new(0.07, 0, 0.88, 0)
        StartBtn.BackgroundColor3 = Color3.fromRGB(0, 180, 0)
        StartBtn.Text = "START SPAM"
        StartBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
        Instance.new("UICorner", StartBtn)
        
        StopBtn.Parent = MainFrame
        StopBtn.Size = UDim2.new(0, 110, 0, 40)
        StopBtn.Position = UDim2.new(0.53, 0, 0.88, 0)
        StopBtn.BackgroundColor3 = Color3.fromRGB(180, 0, 0)
        StopBtn.Text = "STOP SPAM"
        StopBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
        Instance.new("UICorner", StopBtn)
        
        local lines = {
            "TMKX MEH REACT 😃", "TMKX MEH DRAGON 🐉", "ITNA LALLU FYTER?🤣", "TMKX MEH RELATIONSHIP 🩷",
            "TMKX MEH HULK 🧌", "TMKX MEH GAS ⛽", "TMKX MEH CAT 😺", "TMKX MEH GODZILLA 💀",
            "TMKX MEH VENOM 🦂", "TMKX MEH HALWA 🎂", "DAFFN BY DD PAPA 😈", "TMKX MEH SIGMA 🗿",
            "TMKX MEH VOID 🔊", "LEAVE KARDE?😂", "TMKX MEH HAGGYS 🌚", "TMKX MEH NEW SMITH 🏠",
            "TMKX MEH DOOR 🚪", "TMKX MEH BEAST 💥", "DEATH DRAGON KA SCRIPT 😇", "TMKX MEH SEA 🌊",
            "TMKX MEH RAINBOW 🌈", "TMKX MEH SHIP 🚢", "TMKX MEH HUG 🫂", "TMKX MEH CHAIR 🪑",
            "BOL ADARSH P3PA", "TMKX MEH PARLE G 🍪", "ADARSH ON TOP👑", "TMKX MEH ALPHA",
            "TMKX MEH CHAOS", "TMKX MEH BUILDING"
        }
        
        local spamming = false
        
        ToggleButton.MouseButton1Click:Connect(function()
            MainFrame.Visible = not MainFrame.Visible
        end)
        
        local function getSpamText(target, symbol)
            local s = (symbol ~= "" and symbol) or "@"
            local topSep = string.rep(s, 25)
            local midSep = string.rep(s, 35)
            local selected = lines[math.random(1, #lines)]
            if target == nil or target == "" then target = "TARGET" end
            return "ADARSH X ROCKY😎\n" .. topSep .. "\n" .. midSep .. "\n" .. topSep .. "\n[" .. target .. "] " .. selected
        end
        
        StartBtn.MouseButton1Click:Connect(function()
            if spamming then return end
            spamming = true
            local target = TargetInput.Text
            if target == "" or target == nil then target = "TARGET" end
            local symbol = StyleInput.Text
            task.spawn(function()
                while spamming do
                    local waitTime = tonumber(DelayInput.Text) or 1
                    if waitTime < 0.3 then waitTime = 0.3 end
                    send(getSpamText(target, symbol))
                    task.wait(waitTime)
                end
            end)
        end)
        
        StopBtn.MouseButton1Click:Connect(function()
            spamming = false
        end)
        
        local UIS = game:GetService("UserInputService")
        
        local function MakeDraggable(obj)
            local dragStart, startPos, dragging
            obj.InputBegan:Connect(function(input)
                if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
                    dragging = true
                    dragStart = input.Position
                    startPos = obj.Position
                end
            end)
            UIS.InputChanged:Connect(function(input)
                if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
                    local delta = input.Position - dragStart
                    obj.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
                end
            end)
            UIS.InputEnded:Connect(function(input)
                if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
                    dragging = false
                end
            end)
        end
        
        MakeDraggable(ToggleButton)
        MakeDraggable(MainFrame)
    end
})

-- ========== 6. ZAKI X ROCKY ==========
Tab4:CreateButton({
    Name = "ZAKI X ROCKY 🤯",
    Callback = function()
        PlayClickSound()
        local function send(msg)
            local TextChatService = game:GetService("TextChatService")
            if TextChatService.ChatVersion == Enum.ChatVersion.TextChatService then
                local channel = TextChatService.TextChannels.RBXGeneral
                channel:SendAsync(msg)
            else
                game:GetService("ReplicatedStorage").DefaultChatSystemChatEvents.SayMessageRequest:FireServer(msg, "All")
            end
        end
        
        task.spawn(function()
            local line = string.rep("_", 150)
            send(line.."[😎 ZAKI [THE KING] LOADED🦁]")
        end)
        
        local execMsg = [[
[☘️😎 ZAKI X R4CKY 🩷🔥] 
@@@@@@@@@@@@@@@@@ @@@@@@@@@@@@@@@@@ 
@@@@@@@@@@@@@@@@@ @@@@@@@@@@@@@@@@@ 
@@@@@@@@@@@@@@@@@ @@@@@@@@@@@@@@@@@ 
@@@@@@@@@@@@@@@@@ @@@@@@@@@@@@@@@@@ 
@@@@@@@@@ SPAM LOADED....💀 ]]
        print(execMsg)
        warn(execMsg)
        
        local ScreenGui = Instance.new("ScreenGui")
        local ToggleButton = Instance.new("TextButton")
        local UICorner_Toggle = Instance.new("UICorner")
        local MainFrame = Instance.new("Frame")
        local Title = Instance.new("TextLabel")
        local TargetInput = Instance.new("TextBox")
        local StyleInput = Instance.new("TextBox")
        local DelayInput = Instance.new("TextBox")
        local StartBtn = Instance.new("TextButton")
        local StopBtn = Instance.new("TextButton")
        local sound = Instance.new("Sound", game.Workspace)
        sound.SoundId = "rbxassetid://18667264971"
        sound:Play()
        
        ScreenGui.Parent = game.CoreGui
        ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
        ScreenGui.ResetOnSpawn = false
        
        ToggleButton.Name = "ToggleButton"
        ToggleButton.Parent = ScreenGui
        ToggleButton.Position = UDim2.new(0.05, 0, 0.2, 0)
        ToggleButton.Size = UDim2.new(0, 55, 0, 55)
        ToggleButton.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
        ToggleButton.Text = "🤯"
        ToggleButton.TextSize = 30
        ToggleButton.TextColor3 = Color3.fromRGB(255, 255, 255)
        ToggleButton.Active = true
        ToggleButton.Draggable = true
        
        UICorner_Toggle.CornerRadius = UDim.new(0, 10)
        UICorner_Toggle.Parent = ToggleButton
        
        local ToggleStroke = Instance.new("UIStroke", ToggleButton)
        ToggleStroke.Thickness = 3
        
        task.spawn(function()
            while task.wait() do
                ToggleStroke.Color = Color3.fromRGB(255, 0, 0)
                task.wait(0.5)
                ToggleStroke.Color = Color3.fromRGB(255, 255, 0)
                task.wait(0.5)
            end
        end)
        
        MainFrame.Name = "MainFrame"
        MainFrame.Parent = ScreenGui
        MainFrame.BackgroundColor3 = Color3.fromRGB(15, 15, 15)
        MainFrame.Position = UDim2.new(0.35, 0, 0.25, 0)
        MainFrame.Size = UDim2.new(0, 280, 0, 350)
        MainFrame.Visible = false
        MainFrame.Active = true
        MainFrame.Draggable = true
        
        local RainbowGlow = Instance.new("UIStroke", MainFrame)
        RainbowGlow.Thickness = 3
        RainbowGlow.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
        
        task.spawn(function()
            while task.wait() do
                local hue = tick() % 5 / 5
                RainbowGlow.Color = Color3.fromHSV(hue, 1, 1)
            end
        end)
        
        Title.Parent = MainFrame
        Title.Size = UDim2.new(1, 0, 0, 40)
        Title.Text = "ZÆKĪ X RØÇKY 👑"
        Title.TextColor3 = Color3.fromRGB(255, 255, 255)
        Title.BackgroundTransparency = 1
        Title.TextSize = 18
        Title.Font = Enum.Font.GothamBold
        
        local function CreateBox(obj, text, pos)
            obj.Parent = MainFrame
            obj.Size = UDim2.new(0, 240, 0, 38)
            obj.Position = pos
            obj.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
            obj.TextColor3 = Color3.fromRGB(255, 255, 255)
            obj.PlaceholderText = text
            obj.PlaceholderColor3 = Color3.fromRGB(150, 150, 150)
            obj.Font = Enum.Font.GothamBold
            obj.Text = ""
            obj.TextSize = 14
            local stroke = Instance.new("UIStroke", obj)
            stroke.Color = Color3.fromRGB(255, 0, 0)
            stroke.Thickness = 2
            Instance.new("UICorner", obj).CornerRadius = UDim.new(0, 8)
        end
        
        local targetLabel = Instance.new("TextLabel")
        targetLabel.Parent = MainFrame
        targetLabel.Size = UDim2.new(0, 100, 0, 20)
        targetLabel.Position = UDim2.new(0.07, 0, 0.12, 0)
        targetLabel.Text = "🎯 TARGET NAME"
        targetLabel.TextColor3 = Color3.fromRGB(255, 150, 150)
        targetLabel.BackgroundTransparency = 1
        targetLabel.TextSize = 13
        targetLabel.Font = Enum.Font.GothamBold
        
        CreateBox(TargetInput, "Enter player name", UDim2.new(0.07, 0, 0.2, 0))
        
        local styleLabel = Instance.new("TextLabel")
        styleLabel.Parent = MainFrame
        styleLabel.Size = UDim2.new(0, 100, 0, 20)
        styleLabel.Position = UDim2.new(0.07, 0, 0.42, 0)
        styleLabel.Text = "🎨 STYLE (@ or #)"
        styleLabel.TextColor3 = Color3.fromRGB(255, 200, 150)
        styleLabel.BackgroundTransparency = 1
        styleLabel.TextSize = 13
        styleLabel.Font = Enum.Font.GothamBold
        
        CreateBox(StyleInput, "e.g. @ or #", UDim2.new(0.07, 0, 0.5, 0))
        
        local delayLabel = Instance.new("TextLabel")
        delayLabel.Parent = MainFrame
        delayLabel.Size = UDim2.new(0, 100, 0, 20)
        delayLabel.Position = UDim2.new(0.07, 0, 0.72, 0)
        delayLabel.Text = "⏱️ DELAY (seconds)"
        delayLabel.TextColor3 = Color3.fromRGB(150, 255, 150)
        delayLabel.BackgroundTransparency = 1
        delayLabel.TextSize = 13
        delayLabel.Font = Enum.Font.GothamBold
        
        CreateBox(DelayInput, "1 = normal", UDim2.new(0.07, 0, 0.8, 0))
        DelayInput.Text = "1"
        
        StartBtn.Parent = MainFrame
        StartBtn.Size = UDim2.new(0, 110, 0, 40)
        StartBtn.Position = UDim2.new(0.07, 0, 0.88, 0)
        StartBtn.BackgroundColor3 = Color3.fromRGB(0, 180, 0)
        StartBtn.Text = "START SPAM"
        StartBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
        Instance.new("UICorner", StartBtn)
        
        StopBtn.Parent = MainFrame
        StopBtn.Size = UDim2.new(0, 110, 0, 40)
        StopBtn.Position = UDim2.new(0.53, 0, 0.88, 0)
        StopBtn.BackgroundColor3 = Color3.fromRGB(180, 0, 0)
        StopBtn.Text = "STOP SPAM"
        StopBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
        Instance.new("UICorner", StopBtn)
        
        local lines = {
            "TMKX MEH REACT 😃", "TMKX MEH DRAGON 🐉", "ITNA LALLU FYTER?🤣", "TMKX MEH RELATIONSHIP 🩷",
            "TMKX MEH HULK 🧌", "TMKX MEH GAS ⛽", "TMKX MEH CAT 😺", "TMKX MEH GODZILLA 💀",
            "TMKX MEH VENOM 🦂", "TMKX MEH HALWA 🎂", "DAFFN BY DD PAPA 😈", "TMKX MEH SIGMA 🗿",
            "TMKX MEH VOID 🔊", "LEAVE KARDE?😂", "TMKX MEH HAGGYS 🌚", "TMKX MEH NEW SMITH 🏠",
            "TMKX MEH DOOR 🚪", "TMKX MEH BEAST 💥", "DEATH DRAGON KA SCRIPT 😇", "TMKX MEH SEA 🌊",
            "TMKX MEH RAINBOW 🌈", "TMKX MEH SHIP 🚢", "TMKX MEH HUG 🫂", "TMKX MEH CHAIR 🪑",
            "BOL ZAKI P3PA", "TMKX MEH PARLE G 🍪", "ZAKI ON TOP👑", "TMKX MEH ALPHA",
            "TMKX MEH CHAOS", "TMKX MEH BUILDING"
        }
        
        local spamming = false
        
        ToggleButton.MouseButton1Click:Connect(function()
            MainFrame.Visible = not MainFrame.Visible
        end)
        
        local function getSpamText(target, symbol)
            local s = (symbol ~= "" and symbol) or "@"
            local topSep = string.rep(s, 25)
            local midSep = string.rep(s, 35)
            local selected = lines[math.random(1, #lines)]
            if target == nil or target == "" then target = "TARGET" end
            return "ZAKI X ROCKY😎\n" .. topSep .. "\n" .. midSep .. "\n" .. topSep .. "\n[" .. target .. "] " .. selected
        end
        
        StartBtn.MouseButton1Click:Connect(function()
            if spamming then return end
            spamming = true
            local target = TargetInput.Text
            if target == "" or target == nil then target = "TARGET" end
            local symbol = StyleInput.Text
            task.spawn(function()
                while spamming do
                    local waitTime = tonumber(DelayInput.Text) or 1
                    if waitTime < 0.3 then waitTime = 0.3 end
                    send(getSpamText(target, symbol))
                    task.wait(waitTime)
                end
            end)
        end)
        
        StopBtn.MouseButton1Click:Connect(function()
            spamming = false
        end)
        
        local UIS = game:GetService("UserInputService")
        
        local function MakeDraggable(obj)
            local dragStart, startPos, dragging
            obj.InputBegan:Connect(function(input)
                if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
                    dragging = true
                    dragStart = input.Position
                    startPos = obj.Position
                end
            end)
            UIS.InputChanged:Connect(function(input)
                if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
                    local delta = input.Position - dragStart
                    obj.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
                end
            end)
            UIS.InputEnded:Connect(function(input)
                if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
                    dragging = false
                end
            end)
        end
        
        MakeDraggable(ToggleButton)
        MakeDraggable(MainFrame)
    end
})

-- ========== 7. RISHHU X ROCKY ==========
Tab4:CreateButton({
    Name = "RISHHU X ROCKY 💀",
    Callback = function()
        PlayClickSound()
        local function send(msg)
            local TextChatService = game:GetService("TextChatService")
            if TextChatService.ChatVersion == Enum.ChatVersion.TextChatService then
                local channel = TextChatService.TextChannels.RBXGeneral
                channel:SendAsync(msg)
            else
                game:GetService("ReplicatedStorage").DefaultChatSystemChatEvents.SayMessageRequest:FireServer(msg, "All")
            end
        end
        
        task.spawn(function()
            local line = string.rep("_", 150)
            send(line.."[😎 RISSHU [THE KING] LOADED🦁]")
        end)
        
        local execMsg = [[
[☘️😎 RIẞẞHU X R4CKY 🩷🔥] 
@@@@@@@@@@@@@@@@@ @@@@@@@@@@@@@@@@@ 
@@@@@@@@@@@@@@@@@ @@@@@@@@@@@@@@@@@ 
@@@@@@@@@@@@@@@@@ @@@@@@@@@@@@@@@@@ 
@@@@@@@@@@@@@@@@@ @@@@@@@@@@@@@@@@@ 
@@@@@@@@@ SPAM LOADED....💀 ]]
        print(execMsg)
        warn(execMsg)
        
        local ScreenGui = Instance.new("ScreenGui")
        local ToggleButton = Instance.new("TextButton")
        local UICorner_Toggle = Instance.new("UICorner")
        local MainFrame = Instance.new("Frame")
        local Title = Instance.new("TextLabel")
        local TargetInput = Instance.new("TextBox")
        local StyleInput = Instance.new("TextBox")
        local DelayInput = Instance.new("TextBox")
        local StartBtn = Instance.new("TextButton")
        local StopBtn = Instance.new("TextButton")
        local sound = Instance.new("Sound", game.Workspace)
        sound.SoundId = "rbxassetid://18667264971"
        sound:Play()
        
        ScreenGui.Parent = game.CoreGui
        ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
        ScreenGui.ResetOnSpawn = false
        
        ToggleButton.Name = "ToggleButton"
        ToggleButton.Parent = ScreenGui
        ToggleButton.Position = UDim2.new(0.05, 0, 0.2, 0)
        ToggleButton.Size = UDim2.new(0, 55, 0, 55)
        ToggleButton.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
        ToggleButton.Text = "💀"
        ToggleButton.TextSize = 30
        ToggleButton.TextColor3 = Color3.fromRGB(255, 255, 255)
        ToggleButton.Active = true
        ToggleButton.Draggable = true
        
        UICorner_Toggle.CornerRadius = UDim.new(0, 10)
        UICorner_Toggle.Parent = ToggleButton
        
        local ToggleStroke = Instance.new("UIStroke", ToggleButton)
        ToggleStroke.Thickness = 3
        
        task.spawn(function()
            while task.wait() do
                ToggleStroke.Color = Color3.fromRGB(255, 0, 0)
                task.wait(0.5)
                ToggleStroke.Color = Color3.fromRGB(255, 255, 0)
                task.wait(0.5)
            end
        end)
        
        MainFrame.Name = "MainFrame"
        MainFrame.Parent = ScreenGui
        MainFrame.BackgroundColor3 = Color3.fromRGB(15, 15, 15)
        MainFrame.Position = UDim2.new(0.35, 0, 0.25, 0)
        MainFrame.Size = UDim2.new(0, 280, 0, 350)
        MainFrame.Visible = false
        MainFrame.Active = true
        MainFrame.Draggable = true
        
        local RainbowGlow = Instance.new("UIStroke", MainFrame)
        RainbowGlow.Thickness = 3
        RainbowGlow.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
        
        task.spawn(function()
            while task.wait() do
                local hue = tick() % 5 / 5
                RainbowGlow.Color = Color3.fromHSV(hue, 1, 1)
            end
        end)
        
        Title.Parent = MainFrame
        Title.Size = UDim2.new(1, 0, 0, 40)
        Title.Text = "RÌSSHÛ X RØÇKY 👑"
        Title.TextColor3 = Color3.fromRGB(255, 255, 255)
        Title.BackgroundTransparency = 1
        Title.TextSize = 18
        Title.Font = Enum.Font.GothamBold
        
        local function CreateBox(obj, text, pos)
            obj.Parent = MainFrame
            obj.Size = UDim2.new(0, 240, 0, 38)
            obj.Position = pos
            obj.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
            obj.TextColor3 = Color3.fromRGB(255, 255, 255)
            obj.PlaceholderText = text
            obj.PlaceholderColor3 = Color3.fromRGB(150, 150, 150)
            obj.Font = Enum.Font.GothamBold
            obj.Text = ""
            obj.TextSize = 14
            local stroke = Instance.new("UIStroke", obj)
            stroke.Color = Color3.fromRGB(255, 0, 0)
            stroke.Thickness = 2
            Instance.new("UICorner", obj).CornerRadius = UDim.new(0, 8)
        end
        
        local targetLabel = Instance.new("TextLabel")
        targetLabel.Parent = MainFrame
        targetLabel.Size = UDim2.new(0, 100, 0, 20)
        targetLabel.Position = UDim2.new(0.07, 0, 0.12, 0)
        targetLabel.Text = "🎯 TARGET NAME"
        targetLabel.TextColor3 = Color3.fromRGB(255, 150, 150)
        targetLabel.BackgroundTransparency = 1
        targetLabel.TextSize = 13
        targetLabel.Font = Enum.Font.GothamBold
        
        CreateBox(TargetInput, "Enter player name", UDim2.new(0.07, 0, 0.2, 0))
        
        local styleLabel = Instance.new("TextLabel")
        styleLabel.Parent = MainFrame
        styleLabel.Size = UDim2.new(0, 100, 0, 20)
        styleLabel.Position = UDim2.new(0.07, 0, 0.42, 0)
        styleLabel.Text = "🎨 STYLE (@ or #)"
        styleLabel.TextColor3 = Color3.fromRGB(255, 200, 150)
        styleLabel.BackgroundTransparency = 1
        styleLabel.TextSize = 13
        styleLabel.Font = Enum.Font.GothamBold
        
        CreateBox(StyleInput, "e.g. @ or #", UDim2.new(0.07, 0, 0.5, 0))
        
        local delayLabel = Instance.new("TextLabel")
        delayLabel.Parent = MainFrame
        delayLabel.Size = UDim2.new(0, 100, 0, 20)
        delayLabel.Position = UDim2.new(0.07, 0, 0.72, 0)
        delayLabel.Text = "⏱️ DELAY (seconds)"
        delayLabel.TextColor3 = Color3.fromRGB(150, 255, 150)
        delayLabel.BackgroundTransparency = 1
        delayLabel.TextSize = 13
        delayLabel.Font = Enum.Font.GothamBold
        
        CreateBox(DelayInput, "1 = normal", UDim2.new(0.07, 0, 0.8, 0))
        DelayInput.Text = "1"
        
        StartBtn.Parent = MainFrame
        StartBtn.Size = UDim2.new(0, 110, 0, 40)
        StartBtn.Position = UDim2.new(0.07, 0, 0.88, 0)
        StartBtn.BackgroundColor3 = Color3.fromRGB(0, 180, 0)
        StartBtn.Text = "START SPAM"
        StartBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
        Instance.new("UICorner", StartBtn)
        
        StopBtn.Parent = MainFrame
        StopBtn.Size = UDim2.new(0, 110, 0, 40)
        StopBtn.Position = UDim2.new(0.53, 0, 0.88, 0)
        StopBtn.BackgroundColor3 = Color3.fromRGB(180, 0, 0)
        StopBtn.Text = "STOP SPAM"
        StopBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
        Instance.new("UICorner", StopBtn)
        
        local lines = {
            "TMKX MEH REACT 😃", "TMKX MEH DRAGON 🐉", "ITNA LALLU FYTER?🤣", "TMKX MEH RELATIONSHIP 🩷",
            "TMKX MEH HULK 🧌", "TMKX MEH GAS ⛽", "TMKX MEH CAT 😺", "TMKX MEH GODZILLA 💀",
            "TMKX MEH VENOM 🦂", "TMKX MEH HALWA 🎂", "DAFFN BY DD PAPA 😈", "TMKX MEH SIGMA 🗿",
            "TMKX MEH VOID 🔊", "LEAVE KARDE?😂", "TMKX MEH HAGGYS 🌚", "TMKX MEH NEW SMITH 🏠",
            "TMKX MEH DOOR 🚪", "TMKX MEH BEAST 💥", "DEATH DRAGON KA SCRIPT 😇", "TMKX MEH SEA 🌊",
            "TMKX MEH RAINBOW 🌈", "TMKX MEH SHIP 🚢", "TMKX MEH HUG 🫂", "TMKX MEH CHAIR 🪑",
            "BOL RISSHU P3PA", "TMKX MEH PARLE G 🍪", "RISSHU ON TOP👑", "TMKX MEH ALPHA",
            "TMKX MEH CHAOS", "TMKX MEH BUILDING"
        }
        
        local spamming = false
        
        ToggleButton.MouseButton1Click:Connect(function()
            MainFrame.Visible = not MainFrame.Visible
        end)
        
        local function getSpamText(target, symbol)
            local s = (symbol ~= "" and symbol) or "@"
            local topSep = string.rep(s, 25)
            local midSep = string.rep(s, 35)
            local selected = lines[math.random(1, #lines)]
            if target == nil or target == "" then target = "TARGET" end
            return "RÏẞẞHÚ X ROCKY😎\n" .. topSep .. "\n" .. midSep .. "\n" .. topSep .. "\n[" .. target .. "] " .. selected
        end
        
        StartBtn.MouseButton1Click:Connect(function()
            if spamming then return end
            spamming = true
            local target = TargetInput.Text
            if target == "" or target == nil then target = "TARGET" end
            local symbol = StyleInput.Text
            task.spawn(function()
                while spamming do
                    local waitTime = tonumber(DelayInput.Text) or 1
                    if waitTime < 0.3 then waitTime = 0.3 end
                    send(getSpamText(target, symbol))
                    task.wait(waitTime)
                end
            end)
        end)
        
        StopBtn.MouseButton1Click:Connect(function()
            spamming = false
        end)
        
        local UIS = game:GetService("UserInputService")
        
        local function MakeDraggable(obj)
            local dragStart, startPos, dragging
            obj.InputBegan:Connect(function(input)
                if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
                    dragging = true
                    dragStart = input.Position
                    startPos = obj.Position
                end
            end)
            UIS.InputChanged:Connect(function(input)
                if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
                    local delta = input.Position - dragStart
                    obj.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
                end
            end)
            UIS.InputEnded:Connect(function(input)
                if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
                    dragging = false
                end
            end)
        end
        
        MakeDraggable(ToggleButton)
        MakeDraggable(MainFrame)
    end
})

-- ========== 8. RON X ROCKY ==========
Tab4:CreateButton({
    Name = "RON X ROCKY 😰",
    Callback = function()
        PlayClickSound()
        local function send(msg)
            local TextChatService = game:GetService("TextChatService")
            if TextChatService.ChatVersion == Enum.ChatVersion.TextChatService then
                local channel = TextChatService.TextChannels.RBXGeneral
                channel:SendAsync(msg)
            else
                game:GetService("ReplicatedStorage").DefaultChatSystemChatEvents.SayMessageRequest:FireServer(msg, "All")
            end
        end
        
        task.spawn(function()
            local line = string.rep("_", 150)
            send(line.."[😎 RON [THE KING] LOADED🦁]")
        end)
        
        local execMsg = [[
[☘️😎 RØN X R4CKY 🩷🔥] 
@@@@@@@@@@@@@@@@@ @@@@@@@@@@@@@@@@@ 
@@@@@@@@@@@@@@@@@ @@@@@@@@@@@@@@@@@ 
@@@@@@@@@@@@@@@@@ @@@@@@@@@@@@@@@@@ 
@@@@@@@@@@@@@@@@@ @@@@@@@@@@@@@@@@@ 
@@@@@@@@@ SPAM LOADED....💀 ]]
        print(execMsg)
        warn(execMsg)
        
        local ScreenGui = Instance.new("ScreenGui")
        local ToggleButton = Instance.new("TextButton")
        local UICorner_Toggle = Instance.new("UICorner")
        local MainFrame = Instance.new("Frame")
        local Title = Instance.new("TextLabel")
        local TargetInput = Instance.new("TextBox")
        local StyleInput = Instance.new("TextBox")
        local DelayInput = Instance.new("TextBox")
        local StartBtn = Instance.new("TextButton")
        local StopBtn = Instance.new("TextButton")
        local sound = Instance.new("Sound", game.Workspace)
        sound.SoundId = "rbxassetid://18667264971"
        sound:Play()
        
        ScreenGui.Parent = game.CoreGui
        ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
        ScreenGui.ResetOnSpawn = false
        
        ToggleButton.Name = "ToggleButton"
        ToggleButton.Parent = ScreenGui
        ToggleButton.Position = UDim2.new(0.05, 0, 0.2, 0)
        ToggleButton.Size = UDim2.new(0, 55, 0, 55)
        ToggleButton.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
        ToggleButton.Text = "😰"
        ToggleButton.TextSize = 30
        ToggleButton.TextColor3 = Color3.fromRGB(255, 255, 255)
        ToggleButton.Active = true
        ToggleButton.Draggable = true
        
        UICorner_Toggle.CornerRadius = UDim.new(0, 10)
        UICorner_Toggle.Parent = ToggleButton
        
        local ToggleStroke = Instance.new("UIStroke", ToggleButton)
        ToggleStroke.Thickness = 3
        
        task.spawn(function()
            while task.wait() do
                ToggleStroke.Color = Color3.fromRGB(255, 0, 0)
                task.wait(0.5)
                ToggleStroke.Color = Color3.fromRGB(255, 255, 0)
                task.wait(0.5)
            end
        end)
        
        MainFrame.Name = "MainFrame"
        MainFrame.Parent = ScreenGui
        MainFrame.BackgroundColor3 = Color3.fromRGB(15, 15, 15)
        MainFrame.Position = UDim2.new(0.35, 0, 0.25, 0)
        MainFrame.Size = UDim2.new(0, 280, 0, 350)
        MainFrame.Visible = false
        MainFrame.Active = true
        MainFrame.Draggable = true
        
        local RainbowGlow = Instance.new("UIStroke", MainFrame)
        RainbowGlow.Thickness = 3
        RainbowGlow.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
        
        task.spawn(function()
            while task.wait() do
                local hue = tick() % 5 / 5
                RainbowGlow.Color = Color3.fromHSV(hue, 1, 1)
            end
        end)
        
        Title.Parent = MainFrame
        Title.Size = UDim2.new(1, 0, 0, 40)
        Title.Text = "RØN X RØÇKY 👑"
        Title.TextColor3 = Color3.fromRGB(255, 255, 255)
        Title.BackgroundTransparency = 1
        Title.TextSize = 18
        Title.Font = Enum.Font.GothamBold
        
        local function CreateBox(obj, text, pos)
            obj.Parent = MainFrame
            obj.Size = UDim2.new(0, 240, 0, 38)
            obj.Position = pos
            obj.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
            obj.TextColor3 = Color3.fromRGB(255, 255, 255)
            obj.PlaceholderText = text
            obj.PlaceholderColor3 = Color3.fromRGB(150, 150, 150)
            obj.Font = Enum.Font.GothamBold
            obj.Text = ""
            obj.TextSize = 14
            local stroke = Instance.new("UIStroke", obj)
            stroke.Color = Color3.fromRGB(255, 0, 0)
            stroke.Thickness = 2
            Instance.new("UICorner", obj).CornerRadius = UDim.new(0, 8)
        end
        
        local targetLabel = Instance.new("TextLabel")
        targetLabel.Parent = MainFrame
        targetLabel.Size = UDim2.new(0, 100, 0, 20)
        targetLabel.Position = UDim2.new(0.07, 0, 0.12, 0)
        targetLabel.Text = "🎯 TARGET NAME"
        targetLabel.TextColor3 = Color3.fromRGB(255, 150, 150)
        targetLabel.BackgroundTransparency = 1
        targetLabel.TextSize = 13
        targetLabel.Font = Enum.Font.GothamBold
        
        CreateBox(TargetInput, "Enter player name", UDim2.new(0.07, 0, 0.2, 0))
        
        local styleLabel = Instance.new("TextLabel")
        styleLabel.Parent = MainFrame
        styleLabel.Size = UDim2.new(0, 100, 0, 20)
        styleLabel.Position = UDim2.new(0.07, 0, 0.42, 0)
        styleLabel.Text = "🎨 STYLE (@ or #)"
        styleLabel.TextColor3 = Color3.fromRGB(255, 200, 150)
        styleLabel.BackgroundTransparency = 1
        styleLabel.TextSize = 13
        styleLabel.Font = Enum.Font.GothamBold
        
        CreateBox(StyleInput, "e.g. @ or #", UDim2.new(0.07, 0, 0.5, 0))
        
        local delayLabel = Instance.new("TextLabel")
        delayLabel.Parent = MainFrame
        delayLabel.Size = UDim2.new(0, 100, 0, 20)
        delayLabel.Position = UDim2.new(0.07, 0, 0.72, 0)
        delayLabel.Text = "⏱️ DELAY (seconds)"
        delayLabel.TextColor3 = Color3.fromRGB(150, 255, 150)
        delayLabel.BackgroundTransparency = 1
        delayLabel.TextSize = 13
        delayLabel.Font = Enum.Font.GothamBold
        
        CreateBox(DelayInput, "1 = normal", UDim2.new(0.07, 0, 0.8, 0))
        DelayInput.Text = "1"
        
        StartBtn.Parent = MainFrame
        StartBtn.Size = UDim2.new(0, 110, 0, 40)
        StartBtn.Position = UDim2.new(0.07, 0, 0.88, 0)
        StartBtn.BackgroundColor3 = Color3.fromRGB(0, 180, 0)
        StartBtn.Text = "START SPAM"
        StartBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
        Instance.new("UICorner", StartBtn)
        
        StopBtn.Parent = MainFrame
        StopBtn.Size = UDim2.new(0, 110, 0, 40)
        StopBtn.Position = UDim2.new(0.53, 0, 0.88, 0)
        StopBtn.BackgroundColor3 = Color3.fromRGB(180, 0, 0)
        StopBtn.Text = "STOP SPAM"
        StopBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
        Instance.new("UICorner", StopBtn)
        
        local lines = {
            "TMKX MEH REACT 😃", "TMKX MEH DRAGON 🐉", "ITNA LALLU FYTER?🤣", "TMKX MEH RELATIONSHIP 🩷",
            "TMKX MEH HULK 🧌", "TMKX MEH GAS ⛽", "TMKX MEH CAT 😺", "TMKX MEH GODZILLA 💀",
            "TMKX MEH VENOM 🦂", "TMKX MEH HALWA 🎂", "DAFFN BY DD PAPA 😈", "TMKX MEH SIGMA 🗿",
            "TMKX MEH VOID 🔊", "LEAVE KARDE?😂", "TMKX MEH HAGGYS 🌚", "TMKX MEH NEW SMITH 🏠",
            "TMKX MEH DOOR 🚪", "TMKX MEH BEAST 💥", "DEATH DRAGON KA SCRIPT 😇", "TMKX MEH SEA 🌊",
            "TMKX MEH RAINBOW 🌈", "TMKX MEH SHIP 🚢", "TMKX MEH HUG 🫂", "TMKX MEH CHAIR 🪑",
            "BOL RØN P3PA", "TMKX MEH PARLE G 🍪", "RØN ON TOP👑", "TMKX MEH ALPHA",
            "TMKX MEH CHAOS", "TMKX MEH BUILDING"
        }
        
        local spamming = false
        
        ToggleButton.MouseButton1Click:Connect(function()
            MainFrame.Visible = not MainFrame.Visible
        end)
        
        local function getSpamText(target, symbol)
            local s = (symbol ~= "" and symbol) or "@"
            local topSep = string.rep(s, 25)
            local midSep = string.rep(s, 35)
            local selected = lines[math.random(1, #lines)]
            if target == nil or target == "" then target = "TARGET" end
            return "RØÑ X ROCKY😎\n" .. topSep .. "\n" .. midSep .. "\n" .. topSep .. "\n[" .. target .. "] " .. selected
        end
        
        StartBtn.MouseButton1Click:Connect(function()
            if spamming then return end
            spamming = true
            local target = TargetInput.Text
            if target == "" or target == nil then target = "TARGET" end
            local symbol = StyleInput.Text
            task.spawn(function()
                while spamming do
                    local waitTime = tonumber(DelayInput.Text) or 1
                    if waitTime < 0.3 then waitTime = 0.3 end
                    send(getSpamText(target, symbol))
                    task.wait(waitTime)
                end
            end)
        end)
        
        StopBtn.MouseButton1Click:Connect(function()
            spamming = false
        end)
        
        local UIS = game:GetService("UserInputService")
        
        local function MakeDraggable(obj)
            local dragStart, startPos, dragging
            obj.InputBegan:Connect(function(input)
                if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
                    dragging = true
                    dragStart = input.Position
                    startPos = obj.Position
                end
            end)
            UIS.InputChanged:Connect(function(input)
                if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
                    local delta = input.Position - dragStart
                    obj.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
                end
            end)
            UIS.InputEnded:Connect(function(input)
                if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
                    dragging = false
                end
            end)
        end
        
        MakeDraggable(ToggleButton)
        MakeDraggable(MainFrame)
    end
})

local Tab5 = Window:CreateTab("Other 📁", 4483362458)

Tab5:CreateToggle({
    Name = "FLY WALK",
    CurrentValue = false,
    Callback = function(v)
        PlayClickSound()
        Toggles.FlyWalk = v
        spawn(function()
            local bg = Instance.new("BodyGyro")
            local bv = Instance.new("BodyVelocity")
            while Toggles.FlyWalk and task.wait() do
                pcall(function()
                    local char = game.Players.LocalPlayer.Character
                    if not char then return end
                    local hrp = char:FindFirstChild("HumanoidRootPart")
                    if not hrp then return end
                    if not bg.Parent then bg.Parent = hrp end
                    if not bv.Parent then bv.Parent = hrp end
                    bg.P = 9e4
                    bg.MaxTorque = Vector3.new(9e9, 9e9, 9e9)
                    bv.MaxForce = Vector3.new(9e9, 9e9, 9e9)
                    char.Humanoid.PlatformStand = true
                    local cam = workspace.CurrentCamera.CFrame
                    bv.Velocity = (cam.LookVector * (char.Humanoid.WalkSpeed * 2))
                    bg.CFrame = cam
                end)
            end
            bg:Destroy()
            bv:Destroy()
            if game.Players.LocalPlayer.Character then
                game.Players.LocalPlayer.Character.Humanoid.PlatformStand = false
            end
        end)
    end
})

Tab5:CreateToggle({
    Name = "Speed 300",
    CurrentValue = false,
    Callback = function(v)
        PlayClickSound()
        game.Players.LocalPlayer.Character.Humanoid.WalkSpeed = v and 300 or 16
    end
})

local infJumpConn = nil
Tab5:CreateToggle({
    Name = "Inf jump",
    CurrentValue = false,
    Callback = function(v)
        PlayClickSound()
        if v then
            if infJumpConn then infJumpConn:Disconnect() end
            infJumpConn = game:GetService("UserInputService").JumpRequest:Connect(function()
                local humanoid = game.Players.LocalPlayer.Character:FindFirstChildOfClass("Humanoid")
                if humanoid and humanoid:GetState() ~= Enum.HumanoidStateType.Jumping then
                    humanoid:ChangeState("Jumping")
                end
            end)
        else
            if infJumpConn then infJumpConn:Disconnect() end
        end
    end
})

Tab5:CreateToggle({
    Name = "Noclip",
    CurrentValue = false,
    Callback = function(v)
        PlayClickSound()
        Toggles.Noclip = v
        game:GetService("RunService").Stepped:Connect(function()
            if Toggles.Noclip then
                for _, part in pairs(game.Players.LocalPlayer.Character:GetDescendants()) do
                    if part:IsA("BasePart") then
                        part.CanCollide = false
                    end
                end
            end
        end)
    end
})

Tab5:CreateButton({
    Name = "3F STALKER",
    Callback = function()
        PlayClickSound()
        loadstring(game:HttpGet("https://rawscripts.net/raw/Universal-Script-3F-Stalker-Hub-147717"))()
    end
})

Tab5:CreateButton({
    Name = "Sky destroyer",
    Callback = function()
        PlayClickSound()
        loadstring(game:HttpGet("https://rawscripts.net/raw/Universal-Script-sky-destroyer-V2-AXEZZ-110640"))()
    end
})

Tab5:CreateButton({
    Name = "Emote",
    Callback = function()
        PlayClickSound()
        loadstring(game:HttpGet("https://rawscripts.net/raw/Universal-Script-Gaze-emote-74592"))()
    end
})

Tab5:CreateButton({
    Name = "Rejoin",
    Callback = function()
        PlayClickSound()
        game:GetService("TeleportService"):Teleport(game.PlaceId, game.Players.LocalPlayer)
    end
})

Tab5:CreateButton({
    Name = "Server hop",
    Callback = function()
        PlayClickSound()
        loadstring(game:HttpGet("https://pastebin.com/raw/m888X7p3"))()
    end
})

Tab5:CreateButton({
    Name = "📜 CREDITS",
    Callback = function()
        PlayClickSound()
        Rayfield:Notify({
            Title = "👑 DEATH DRAGON HUB",
            Content = "Made by ROCKY | Instagram: R O C K Y",
            Duration = 5
        })
    end
})
