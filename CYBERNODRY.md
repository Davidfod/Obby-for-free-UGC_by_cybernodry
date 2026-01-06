--[[ 
    CHECKPOINT SMART-TOUCH BY CYBERNODRY 
    Só teleporta para o próximo após detectar o toque no atual.
]]

local player = game.Players.LocalPlayer
local checkpointsFolder = workspace:FindFirstChild("Checkpoints")

-- Interface Customizada
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "Cyber_SmartFarm"
ScreenGui.Parent = game:GetService("CoreGui")

local MainFrame = Instance.new("Frame")
MainFrame.Parent = ScreenGui
MainFrame.BackgroundColor3 = Color3.fromRGB(15, 15, 15)
MainFrame.Position = UDim2.new(0.5, -110, 0.5, -100)
MainFrame.Size = UDim2.new(0, 220, 0, 180)
MainFrame.Active = true
MainFrame.Draggable = true 
Instance.new("UICorner", MainFrame)

local Title = Instance.new("TextLabel")
Title.Parent = MainFrame
Title.Size = UDim2.new(1, 0, 0, 35)
Title.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
Title.Text = "SMART FARM 1-100"
Title.TextColor3 = Color3.fromRGB(0, 255, 150)
Title.Font = Enum.Font.GothamBold
Title.TextSize = 14
Instance.new("UICorner", Title)

local FarmBtn = Instance.new("TextButton")
FarmBtn.Parent = MainFrame
FarmBtn.Position = UDim2.new(0.05, 0, 0.3, 0)
FarmBtn.Size = UDim2.new(0.9, 0, 0, 50)
FarmBtn.Text = "INICIAR SMART TP"
FarmBtn.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
FarmBtn.TextColor3 = Color3.new(1, 1, 1)
FarmBtn.Font = Enum.Font.GothamBold
Instance.new("UICorner", FarmBtn)

local Minimize = Instance.new("TextButton")
Minimize.Parent = MainFrame
Minimize.Position = UDim2.new(0.75, 0, 0, 7)
Minimize.Size = UDim2.new(0, 20, 0, 20)
Minimize.Text = "-"
Minimize.TextColor3 = Color3.new(1, 1, 1)
Minimize.BackgroundTransparency = 1

local Close = Instance.new("TextButton")
Close.Parent = MainFrame
Close.Position = UDim2.new(0.88, 0, 0, 7)
Close.Size = UDim2.new(0, 20, 0, 20)
Close.Text = "X"
Close.TextColor3 = Color3.fromRGB(255, 50, 50)
Close.BackgroundTransparency = 1

local Credits = Instance.new("TextLabel")
Credits.Parent = MainFrame
Credits.Position = UDim2.new(0, 0, 0.82, 0)
Credits.Size = UDim2.new(1, 0, 0, 25)
Credits.Text = "cybernodry rights"
Credits.TextColor3 = Color3.fromRGB(100, 100, 100)
Credits.BackgroundTransparency = 1
Credits.Font = Enum.Font.Code

----------------------------------------------------------------------
-- LÓGICA DE TELEPORTE COM VERIFICAÇÃO DE TOQUE
----------------------------------------------------------------------
local isFarming = false

FarmBtn.MouseButton1Click:Connect(function()
    isFarming = not isFarming
    
    if isFarming then
        FarmBtn.Text = "FARMANDO..."
        FarmBtn.BackgroundColor3 = Color3.fromRGB(0, 120, 200)
        
        task.spawn(function()
            if not checkpointsFolder then 
                FarmBtn.Text = "ERRO: PASTA NÃO ACHADA"
                return 
            end

            for i = 1, 100 do
                if not isFarming then break end
                
                local cp = checkpointsFolder:FindFirstChild(tostring(i)) or checkpointsFolder:FindFirstChild("Checkpoint " .. i)
                
                if cp and player.Character and player.Character:FindFirstChild("HumanoidRootPart") then
                    local hrp = player.Character.HumanoidRootPart
                    local touched = false
                    
                    -- Teleporta exatamente em cima
                    hrp.CFrame = cp.CFrame * CFrame.new(0, 2, 0)
                    
                    -- Função temporária para detectar o toque no spawn atual
                    local connection
                    connection = hrp.Touched:Connect(function(part)
                        if part == cp or part.Parent == cp then
                            touched = true
                        end
                    end)

                    -- Espera até encostar (com timeout de segurança de 1 segundo)
                    local timer = 0
                    while not touched and timer < 1 do
                        task.wait(0.05)
                        timer = timer + 0.05
                    end
                    
                    connection:Disconnect() -- Limpa a conexão para o próximo
                    task.wait(0.1) -- Delay mínimo para o jogo processar o save
                end
            end
            
            isFarming = false
            FarmBtn.Text = "FINALIZADO!"
            task.wait(1)
            FarmBtn.Text = "INICIAR SMART TP"
            FarmBtn.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
        end)
    else
        FarmBtn.Text = "INICIAR SMART TP"
        FarmBtn.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
    end
end)

----------------------------------------------------------------------
-- FUNÇÕES DA GUI
----------------------------------------------------------------------
local isMin = false
Minimize.MouseButton1Click:Connect(function()
    isMin = not isMin
    MainFrame:TweenSize(isMin and UDim2.new(0, 220, 0, 35) or UDim2.new(0, 220, 0, 180), "Out", "Quad", 0.2, true)
    FarmBtn.Visible = not isMin
    Credits.Visible = not isMin
end)

Close.MouseButton1Click:Connect(function() ScreenGui:Destroy() end)
