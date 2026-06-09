-- 🛡️ BROKEN BLADE TRADE ROLLBACK (Thê Đĩ Hub Style)
print("✅ Thê Đĩ Hub Rollback Helper Loaded! Nhấn RightShift")

local sg = Instance.new("ScreenGui")
sg.ResetOnSpawn = false
sg.Parent = game.Players.LocalPlayer.PlayerGui

local f = Instance.new("Frame")
f.Size = UDim2.new(0, 380, 0, 380)
f.Position = UDim2.new(0.5, -190, 0.5, -190)
f.BackgroundColor3 = Color3.fromRGB(10,10,20)
f.Visible = false
f.Parent = sg
Instance.new("UICorner", f).CornerRadius = UDim.new(0, 14)

local title = Instance.new("TextLabel", f)
title.Size = UDim2.new(1,0,0,55)
title.Text = "🛡️ TRADE ROLLBACK"
title.TextColor3 = Color3.fromRGB(255, 60, 60)
title.TextScaled = true
title.Font = Enum.Font.GothamBold
title.BackgroundTransparency = 1
title.Position = UDim2.new(0,0,0,5)

local info = Instance.new("TextLabel", f)
info.Size = UDim2.new(1,-30,0,160)
info.Position = UDim2.new(0,15,0,70)
info.BackgroundTransparency = 1
info.TextColor3 = Color3.fromRGB(200,200,200)
info.Text = "braindeadyz\nKato_riowo\nTouka\n\nTrade Request Sent"
info.TextScaled = true
info.TextWrapped = true
info.Font = Enum.Font.Gotham

-- Nút chức năng
local saveBtn = Instance.new("TextButton", f)
saveBtn.Size = UDim2.new(0.45,0,0,40)
saveBtn.Position = UDim2.new(0.05,0,0.62,0)
saveBtn.BackgroundColor3 = Color3.fromRGB(40, 160, 40)
saveBtn.Text = "💾 LƯU TRADE"
saveBtn.TextColor3 = Color3.new(1,1,1)
saveBtn.TextScaled = true
saveBtn.Font = Enum.Font.GothamBold
Instance.new("UICorner", saveBtn).CornerRadius = UDim.new(0,10)

local loadBtn = Instance.new("TextButton", f)
loadBtn.Size = UDim2.new(0.45,0,0,40)
loadBtn.Position = UDim2.new(0.52,0,0.62,0)
loadBtn.BackgroundColor3 = Color3.fromRGB(30, 120, 200)
loadBtn.Text = "📂 LOAD"
loadBtn.TextColor3 = Color3.new(1,1,1)
loadBtn.TextScaled = true
loadBtn.Font = Enum.Font.GothamBold
Instance.new("UICorner", loadBtn).CornerRadius = UDim.new(0,10)

local rbBtn = Instance.new("TextButton", f)
rbBtn.Size = UDim2.new(0.9,0,0,55)
rbBtn.Position = UDim2.new(0.05,0,0.78,0)
rbBtn.BackgroundColor3 = Color3.fromRGB(200, 30, 30)
rbBtn.Text = "🚨 ROLLBACK NGAY"
rbBtn.TextColor3 = Color3.new(1,1,1)
rbBtn.TextScaled = true
rbBtn.Font = Enum.Font.GothamBold
Instance.new("UICorner", rbBtn).CornerRadius = UDim.new(0,12)

-- Toggle
game:GetService("UserInputService").InputBegan:Connect(function(i)
    if i.KeyCode == Enum.KeyCode.RightShift then
        f.Visible = not f.Visible
    end
end)

-- Save
saveBtn.MouseButton1Click:Connect(function()
    local data = {time = os.date("%H:%M %d/%m"), players = "braindeadyz | Kato_riowo | Touka", note = "Trade Request Sent"}
    writefile("BB_Trade_Save.txt", game:GetService("HttpService"):JSONEncode(data))
    game.StarterGui:SetCore("SendNotification", {Title="💾 SAVED", Text="Đã lưu thông tin trade!", Duration=4})
end)

-- Load
loadBtn.MouseButton1Click:Connect(function()
    if isfile("BB_Trade_Save.txt") then
        local data = game:GetService("HttpService"):JSONDecode(readfile("BB_Trade_Save.txt"))
        info.Text = "📂 SAVED TRADE\n"..data.time.."\n"..data.players.."\n"..data.note
        game.StarterGui:SetCore("SendNotification", {Title="📂 LOADED", Text="Đã load trade!", Duration=4})
    end
end)

-- Rollback
rbBtn.MouseButton1Click:Connect(function()
    game.StarterGui:SetCore("SendNotification", {Title="🚨 ROLLBACK", Text="Mở menu Trade → Nhấn nút Rollback ngay!", Duration=6})
end)
