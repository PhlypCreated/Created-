--[[
    Script Roblox Blox Fruits (Lua Local Script)
    Recursos:
    - Notifica quando frutas aparecem no mapa.
    - Auto coleta frutas encontradas.
    - Auto Farm (ataque automático inimigos próximos).
    - Botão "Skip" para fechar o menu inicial do script.
    ⚠️ Use apenas para fins educacionais.
]]

--// Serviços
local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Workspace = game:GetService("Workspace")
local LocalPlayer = Players.LocalPlayer

--// GUI Skip
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "BloxFruitsAutoFarmGui"
ScreenGui.Parent = game.CoreGui

local MainFrame = Instance.new("Frame")
MainFrame.Size = UDim2.new(0, 250, 0, 80)
MainFrame.Position = UDim2.new(0.5, -125, 0.5, -40)
MainFrame.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
MainFrame.Parent = ScreenGui

local Title = Instance.new("TextLabel")
Title.Text = "Blox Fruits Script"
Title.Size = UDim2.new(1, 0, 0, 40)
Title.BackgroundTransparency = 1
Title.Font = Enum.Font.GothamBold
Title.TextColor3 = Color3.fromRGB(255,255,255)
Title.TextSize = 18
Title.Parent = MainFrame

local SkipBtn = Instance.new("TextButton")
SkipBtn.Text = "SKIP"
SkipBtn.Size = UDim2.new(0, 80, 0, 32)
SkipBtn.Position = UDim2.new(0.5, -40, 1, -42)
SkipBtn.BackgroundColor3 = Color3.fromRGB(200, 40, 40)
SkipBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
SkipBtn.Font = Enum.Font.GothamBold
SkipBtn.TextSize = 16
SkipBtn.Parent = MainFrame

SkipBtn.MouseButton1Click:Connect(function()
    ScreenGui:Destroy()
end)

--// Notificação frutas + auto coleta
function Notify(msg)
    game.StarterGui:SetCore("SendNotification", {
        Title = "Blox Fruits!";
        Text = msg;
        Duration = 4;
    })
end

function CollectFruit(fruit)
    if fruit and fruit:IsA("Tool") then
        -- Move até a fruta
        LocalPlayer.Character.HumanoidRootPart.CFrame = fruit.Handle.CFrame + Vector3.new(0, 2, 0)
        wait(0.5)
        firetouchinterest(LocalPlayer.Character.HumanoidRootPart, fruit.Handle, 0)
        wait(0.2)
        firetouchinterest(LocalPlayer.Character.HumanoidRootPart, fruit.Handle, 1)
        Notify("Fruta coletada: " .. fruit.Name)
    end
