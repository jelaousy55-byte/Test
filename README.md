local player = game.Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

-- 1. Wadah Utama
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "AutoFishingMenu"
screenGui.Parent = playerGui
screenGui.ResetOnSpawn = false

-- 2. Frame Utama
local frame = Instance.new("Frame")
frame.Size = UDim2.new(0, 250, 0, 150)
frame.Position = UDim2.new(0.5, -125, 0.5, -75)
frame.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
frame.BorderSizePixel = 0
frame.Parent = screenGui

-- Membuat sudut melengkung agar keren
local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(0, 10)
corner.Parent = frame

-- 3. Judul Menu
local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, 0, 0, 40)
title.Text = "LYNX FISHING"
title.TextColor3 = Color3.new(1, 1, 1)
title.BackgroundColor3 = Color3.fromRGB(200, 50, 50)
title.Parent = frame

-- 4. Tombol Auto Fishing
local autoButton = Instance.new("TextButton")
autoButton.Size = UDim2.new(0, 200, 0, 50)
autoButton.Position = UDim2.new(0.5, -100, 0.6, -25)
autoButton.Text = "Auto Fishing: OFF"
autoButton.BackgroundColor3 = Color3.fromRGB(80, 80, 80)
autoButton.TextColor3 = Color3.new(1, 1, 1)
autoButton.Parent = frame

local autoFishingActive = false -- Status awal mati

-- 5. Logika Auto Fishing
autoButton.MouseButton1Click:Connect(function()
    autoFishingActive = not autoFishingActive -- Tukar status (Toggle)
    
    if autoFishingActive then
        autoButton.Text = "Auto Fishing: ON"
        autoButton.BackgroundColor3 = Color3.fromRGB(50, 200, 50) -- Hijau
        print("Sistem Memancing Dimulai...")
    else
        autoButton.Text = "Auto Fishing: OFF"
        autoButton.BackgroundColor3 = Color3.fromRGB(80, 80, 80) -- Abu-abu
        print("Sistem Memancing Berhenti.")
    end
end)

-- Loop yang berjalan di latar belakang (Background Thread)
task.spawn(function()
    while true do
        if autoFishingActive then
            -- SIMULASI MEMANCING
            -- Di game Anda, ini biasanya memanggil RemoteEvent memancing
            print("Mencoba menangkap ikan...")
            
            -- Contoh aksi: Memicu animasi atau event server
            -- game.ReplicatedStorage.FishingEvent:FireServer()
            
            task.wait(3) -- Tunggu 3 detik sebelum memancing lagi
        else
            task.wait(1) -- Cek status setiap 1 detik jika sedang OFF
        end
    end
end)
# Test
Test
