--[[ Protected by Lua Guard ]]

(function(...) 
--"\091\010\032\032\032\10024\032\080\082\069\077\073\085\077\032\065\078\073\077\065\084\069\068\032\071\085\073\032\040\067\072\073\073\080\032\069\100\105\116\105\111\110\041\032\10024\010\032\032\032\1060\1091\1085\1082\1094\1080\1080\058\032\070\108\105\110\103\044\032\065\100\109\105\110\032\080\097\110\101\108\044\032\070\108\121\044\032\083\112\101\101\100\044\032\074\117\109\112\032\080\111\119\101\114\044\032\083\097\118\101\047\076\111\097\100\032\115\101\116\116\105\110\103\115\010\032\032\032\077\111\098\105\108\101\032\114\101\097\100\121\032\8211\032\1073\1086\1083\1100\1096\1080\1077\032\1082\1085\1086\1087\1082\1080\044\032\1087\1086\1076\1076\1077\1088\1078\1082\1072\032\1090\1072\1095\045\1074\1074\1086\1076\1072\010\093"

-- Сервисы
local Players = game:GetService("\080\108\097\121\101\114\115")
local RunService = game:GetService("\082\117\110\083\101\114\118\105\099\101")
local UserInputService = game:GetService("\085\115\101\114\073\110\112\117\116\083\101\114\118\105\099\101")
local TweenService = game:GetService("\084\119\101\101\110\083\101\114\118\105\099\101")
local _llllIlIlIl = Players.LocalPlayer
local _llIlIlIIII = _llllIlIlIl:GetMouse()
local _lIlIlllllI = workspace.CurrentCamera

-- Проверка на мобильное устройство (для адаптации размера)
local _IIllIllllI = UserInputService.TouchEnabled and not UserInputService.KeyboardEnabled

-- Настройки GUI (цвета, размеры)
local _llIIlIllII = {
    bg = Color3.fromRGB(0x19, 0x19, 0x23),
    accent = Color3.fromRGB(0x64, 0x96, 0xFF),
    accentDark = Color3.fromRGB(0x46, 0x64, 0xC8),
    text = Color3.fromRGB(0xFF, 0xFF, 0xFF),
    danger = Color3.fromRGB(0xFF, 0x50, 0x50),
    _IlIIIIIlll = Color3.fromRGB(0x50, 0xFF, 0x50)
}

-- Параметры по умолчанию
local _lllIllIllI = {
    flySpeed = 0x4B,
    walkSpeed = 0x32,
    jumpPower = 0x64,
    flingPower = 0x1388,
    flyEnabled = false,
    espEnabled = false,
    antiFling = false
}

-- Загружаем сохранённые настройки (если есть)
local _lllIIlllll = {}
local function _llIllIlIII()
    local _IlIIIIIlll, data = pcall(function()
        return game:GetService("\072\116\116\112\083\101\114\118\105\099\101"):JSONDecode(readfile("\080\114\101\109\105\117\109\071\085\073\095\083\101\116\116\105\110\103\115\046\106\115\111\110"))
    end)
    if _IlIIIIIlll and type(data) == "\116\097\098\108\101" then
        _lllIIlllll = data
    else
        _lllIIlllll = table.clone(_lllIllIllI)
    end
end

local function _IIlIlIIIll()
    local _IlIIIIIlll = pcall(function()
        writefile("\080\114\101\109\105\117\109\071\085\073\095\083\101\116\116\105\110\103\115\046\106\115\111\110", game:GetService("\072\116\116\112\083\101\114\118\105\099\101"):JSONEncode(_lllIIlllll))
    end)
    if not _IlIIIIIlll then
        warn("\1053\1077\032\1091\1076\1072\1083\1086\1089\1100\032\1089\1086\1093\1088\1072\1085\1080\1090\1100\032\1085\1072\1089\1090\1088\1086\1081\1082\1080\032\040\119\114\105\116\101\102\105\108\101\032\1085\1077\1076\1086\1089\1090\1091\1087\1077\1085\041")
    end
end

_llIllIlIII()

-- Состояния для тоглов
local _lIIlIlllll = {
    fly = _lllIIlllll.flyEnabled,
    esp = _lllIIlllll.espEnabled,
    antiFling = _lllIIlllll.antiFling
}

-- Переменные для физики
local _IIIllIIllI, flyBodyVelocity, flyConnection
local _IlIlllIlIl = {}
local _IlIIlIlIII = {}

-- Создание GUI
local _lIlIlIIllI = Instance.new("\083\099\114\101\101\110\071\117\105")
_lIlIlIIllI.Name = "\080\114\101\109\105\117\109\067\104\105\116\071\085\073"
_lIlIlIIllI.ResetOnSpawn = false
_lIlIlIIllI.Parent = _llllIlIlIl:WaitForChild("\080\108\097\121\101\114\071\117\105")

-- Основное окно
local _IIIIlIIIII = Instance.new("\070\114\097\109\101")
_IIIIlIIIII.Size = UDim2.new(0x0, _IIllIllllI and 0x15E or 0x12C, 0x0, _IIllIllllI and 0x258 or 0x1F4)
_IIIIlIIIII.Position = UDim2.new(0.5, - (_IIllIllllI and 0xAF or 0x96), 0.5, - (_IIllIllllI and 0x12C or 0xFA))
_IIIIlIIIII.BackgroundColor3 = _llIIlIllII.bg
_IIIIlIIIII.BackgroundTransparency = 0.1
_IIIIlIIIII.ClipsDescendants = true
_IIIIlIIIII.Active = true
_IIIIlIIIII.Draggable = true
_IIIIlIIIII.Parent = _lIlIlIIllI

-- Скругление углов и тень
local _lIIllIIlIl = Instance.new("\085\073\067\111\114\110\101\114")
_lIIllIIlIl.CornerRadius = UDim.new(0x0, 0xF)
_lIIllIIlIl.Parent = _IIIIlIIIII

local _IllIlllIll = Instance.new("\073\109\097\103\101\076\097\098\101\108")
_IllIlllIll.Name = "\083\104\097\100\111\119"
_IllIlllIll.Size = UDim2.new(0x1, 0x28, 0x1, 0x28)
_IllIlllIll.Position = UDim2.new(0x0, -0x14, 0x0, -0x14)
_IllIlllIll.BackgroundTransparency = 0x1
_IllIlllIll.Image = "\114\098\120\097\115\115\101\116\105\100\058\047\047\054\048\049\052\050\054\049\057\057\051" -- прозрачная тень
_IllIlllIll.ImageColor3 = Color3.new(0x0, 0x0, 0x0)
_IllIlllIll.ImageTransparency = 0.6
_IllIlllIll.ScaleType = Enum.ScaleType.Slice
_IllIlllIll.SliceCenter = Rect.new(0x14, 0x14, 0x14, 0x14)
_IllIlllIll.Parent = _IIIIlIIIII

-- Заголовок с градиентом
local _lIllllIIlI = Instance.new("\070\114\097\109\101")
_lIllllIIlI.Size = UDim2.new(0x1, 0x0, 0x0, 0x28)
_lIllllIIlI.BackgroundColor3 = _llIIlIllII.accent
_lIllllIIlI.BorderSizePixel = 0x0
_lIllllIIlI.Parent = _IIIIlIIIII

local _lIIIIlllIl = Instance.new("\085\073\067\111\114\110\101\114")
_lIIIIlllIl.CornerRadius = UDim.new(0x0, 0xF)
_lIIIIlllIl.Parent = _lIllllIIlI

local _llIlIlIIll = Instance.new("\085\073\071\114\097\100\105\101\110\116")
_llIlIlIIll.Color = ColorSequence.new({
    ColorSequenceKeypoint.new(0x0, _llIIlIllII.accent),
    ColorSequenceKeypoint.new(0x1, _llIIlIllII.accentDark)
})
_llIlIlIIll.Parent = _lIllllIIlI

local _lIIlllllIl = Instance.new("\084\101\120\116\076\097\098\101\108")
_lIIlllllIl.Size = UDim2.new(0x1, -0x32, 0x1, 0x0)
_lIIlllllIl.Position = UDim2.new(0x0, 0xF, 0x0, 0x0)
_lIIlllllIl.BackgroundTransparency = 0x1
_lIIlllllIl.Text = "\10024\032\080\082\069\077\073\085\077\032\080\065\078\069\076\032\10024"
_lIIlllllIl.TextColor3 = _llIIlIllII.text
_lIIlllllIl.Font = Enum.Font.GothamBold
_lIIlllllIl.TextSize = _IIllIllllI and 0x14 or 0x12
_lIIlllllIl.TextXAlignment = Enum.TextXAlignment.Left
_lIIlllllIl.Parent = _lIllllIIlI

local _IIlIIIllll = Instance.new("\084\101\120\116\066\117\116\116\111\110")
_IIlIIIllll.Size = UDim2.new(0x0, 0x1E, 0x0, 0x1E)
_IIlIIIllll.Position = UDim2.new(0x1, -0x23, 0x0, 0x5)
_IIlIIIllll.BackgroundTransparency = 0x1
_IIlIIIllll.Text = "\10005"
_IIlIIIllll.TextColor3 = _llIIlIllII.text
_IIlIIIllll.TextSize = 0x14
_IIlIIIllll.Font = Enum.Font.GothamBold
_IIlIIIllll.Parent = _lIllllIIlI
_IIlIIIllll.MouseButton1Click:Connect(function()
    _lIlIlIIllI.Enabled = false
end)

-- Вкладки (Tab buttons)
local _lIIIllIIll = Instance.new("\070\114\097\109\101")
_lIIIllIIll.Size = UDim2.new(0x1, 0x0, 0x0, 0x28)
_lIIIllIIll.Position = UDim2.new(0x0, 0x0, 0x0, 0x28)
_lIIIllIIll.BackgroundTransparency = 0x1
_lIIIllIIll.Parent = _IIIIlIIIII

local _IIllIIllIl = Instance.new("\085\073\076\105\115\116\076\097\121\111\117\116")
_IIllIIllIl.FillDirection = Enum.FillDirection.Horizontal
_IIllIIllIl.HorizontalAlignment = Enum.HorizontalAlignment.Center
_IIllIIllIl.VerticalAlignment = Enum.VerticalAlignment.Center
_IIllIIllIl.Padding = UDim.new(0x0, 0xA)
_IIllIIllIl.Parent = _lIIIllIIll

-- Контейнер для содержимого вкладок
local _IIIIlllllI = Instance.new("\070\114\097\109\101")
_IIIIlllllI.Size = UDim2.new(0x1, -0x14, 0x1, -0x64)
_IIIIlllllI.Position = UDim2.new(0x0, 0xA, 0x0, 0x5A)
_IIIIlllllI.BackgroundTransparency = 0x1
_IIIIlllllI.Parent = _IIIIlIIIII

-- Функция создания вкладки
local function _IIIllIllII(name, icon)
    local _lllllIlIlI = Instance.new("\084\101\120\116\066\117\116\116\111\110")
    _lllllIlIlI.Size = UDim2.new(0x0, 0x50, 0x0, 0x1E)
    _lllllIlIlI.BackgroundColor3 = _llIIlIllII.bg
    _lllllIlIlI.BackgroundTransparency = 0.5
    _lllllIlIlI.Text = icon .. "\032" .. name
    _lllllIlIlI.TextColor3 = _llIIlIllII.text
    _lllllIlIlI.Font = Enum.Font.GothamBold
    _lllllIlIlI.TextSize = _IIllIllllI and 0x12 or 0xE
    _lllllIlIlI.Parent = _lIIIllIIll
    
    local _IIlllllIlI = Instance.new("\085\073\067\111\114\110\101\114")
    _IIlllllIlI.CornerRadius = UDim.new(0x0, 0xA)
    _IIlllllIlI.Parent = _lllllIlIlI
    
    -- Анимация при наведении (для ПК)
    _lllllIlIlI.MouseEnter:Connect(function()
        if not _IIllIllllI then
            TweenService:Create(_lllllIlIlI, TweenInfo.new(0.2), {BackgroundTransparency = 0.2}):Play()
        end
    end)
    _lllllIlIlI.MouseLeave:Connect(function()
        if not _IIllIllllI then
            TweenService:Create(_lllllIlIlI, TweenInfo.new(0.2), {BackgroundTransparency = 0.5}):Play()
        end
    end)
    
    return _lllllIlIlI
end

-- Функция очистки контента
local function _lIIIIlIIII()
    for _, child in ipairs(_IIIIlllllI:GetChildren()) do
        if child:IsA("\070\114\097\109\101") or child:IsA("\083\099\114\111\108\108\105\110\103\070\114\097\109\101") then
            child:Destroy()
        end
    end
end

-- ========== ВКЛАДКА MAIN ==========
local _IlIIIIIlIl = _IIIllIllII("\077\097\105\110", "\9889")
_IlIIIIIlIl.MouseButton1Click:Connect(function()
    _lIIIIlIIII()
    
    local _llIIllIlIl = Instance.new("\083\099\114\111\108\108\105\110\103\070\114\097\109\101")
    _llIIllIlIl.Size = UDim2.new(0x1, 0x0, 0x1, 0x0)
    _llIIllIlIl.BackgroundTransparency = 0x1
    _llIIllIlIl.ScrollBarThickness = _IIllIllllI and 0x8 or 0x6
    _llIIllIlIl.CanvasSize = UDim2.new(0x0, 0x0, 0x0, 0x0)
    _llIIllIlIl.Parent = _IIIIlllllI
    
    local _IIllIIllll = Instance.new("\085\073\076\105\115\116\076\097\121\111\117\116")
    _IIllIIllll.Padding = UDim.new(0x0, 0xA)
    _IIllIIllll.HorizontalAlignment = Enum.HorizontalAlignment.Center
    _IIllIIllll.Parent = _llIIllIlIl
    
    -- Функция создания переключателя
    local function _lllllllIll(text, settingKey, color)
        local _lIIlIlIIlI = Instance.new("\084\101\120\116\066\117\116\116\111\110")
        _lIIlIlIIlI.Size = UDim2.new(0x1, -0xA, 0x0, _IIllIllllI and 0x32 or 0x28)
        _lIIlIlIIlI.BackgroundColor3 = color or _llIIlIllII.accent
        _lIIlIlIIlI.Text = text .. "\058\032" .. (_lIIlIlllll[settingKey] and "\079\078" or "\079\070\070")
        _lIIlIlIIlI.TextColor3 = _llIIlIllII.text
        _lIIlIlIIlI.Font = Enum.Font.GothamBold
        _lIIlIlIIlI.TextSize = _IIllIllllI and 0x12 or 0x10
        _lIIlIlIIlI.Parent = _llIIllIlIl
        
        local _IlllIlIIII = Instance.new("\085\073\067\111\114\110\101\114")
        _IlllIlIIII.CornerRadius = UDim.new(0x0, 0xA)
        _IlllIlIIII.Parent = _lIIlIlIIlI
        
        _lIIlIlIIlI.MouseButton1Click:Connect(function()
            _lIIlIlllll[settingKey] = not _lIIlIlllll[settingKey]
            _lIIlIlIIlI.Text = text .. "\058\032" .. (_lIIlIlllll[settingKey] and "\079\078" or "\079\070\070")
            _lIIlIlIIlI.BackgroundColor3 = _lIIlIlllll[settingKey] and (color or _llIIlIllII.success) or _llIIlIllII.accent
            if settingKey == "\102\108\121" then
                toggleFly(_lIIlIlllll.fly)
            elseif settingKey == "\101\115\112" then
                toggleESP(_lIIlIlllll.esp)
            elseif settingKey == "\097\110\116\105\070\108\105\110\103" then
                toggleAntiFling(_lIIlIlllll.antiFling)
            end
            _lllIIlllll[settingKey .. "\069\110\097\098\108\101\100"] = _lIIlIlllll[settingKey]
            _IIlIlIIIll()
        end)
    end
    
    -- Функция создания ползунка
    local function _IIllIllIll(text, settingKey, min, max, suffix, callback)
        local _IlIlIIlIll = Instance.new("\070\114\097\109\101")
        _IlIlIIlIll.Size = UDim2.new(0x1, -0xA, 0x0, _IIllIllllI and 0x46 or 0x3C)
        _IlIlIIlIll.BackgroundTransparency = 0x1
        _IlIlIIlIll.Parent = _llIIllIlIl
        
        local _IlIlIIIIII = Instance.new("\084\101\120\116\076\097\098\101\108")
        _IlIlIIIIII.Size = UDim2.new(0x1, 0x0, 0x0, 0x14)
        _IlIlIIIIII.BackgroundTransparency = 0x1
        _IlIlIIIIII.Text = text .. "\058\032" .. math.floor(_lllIIlllll[settingKey] * 0xA) / 0xA .. (suffix or "")
        _IlIlIIIIII.TextColor3 = _llIIlIllII.text
        _IlIlIIIIII.Font = Enum.Font.Gotham
        _IlIlIIIIII.TextSize = _IIllIllllI and 0x10 or 0xE
        _IlIlIIIIII.Parent = _IlIlIIlIll
        
        local _IllIIlIIII = Instance.new("\070\114\097\109\101")
        _IllIIlIIII.Size = UDim2.new(0x1, 0x0, 0x0, 0xA)
        _IllIIlIIII.Position = UDim2.new(0x0, 0x0, 0x0, 0x19)
        _IllIIlIIII.BackgroundColor3 = Color3.fromRGB(0x3C, 0x3C, 0x3C)
        _IllIIlIIII.Parent = _IlIlIIlIll
        
        local _lIIIlIIIlI = Instance.new("\070\114\097\109\101")
        _lIIIlIIIlI.Size = UDim2.new((_lllIIlllll[settingKey] - min) / (max - min), 0x0, 0x1, 0x0)
        _lIIIlIIIlI.BackgroundColor3 = _llIIlIllII.accent
        _lIIIlIIIlI.BorderSizePixel = 0x0
        _lIIIlIIIlI.Parent = _IllIIlIIII
        
        local _lIIIlIlIlI = Instance.new("\084\101\120\116\066\117\116\116\111\110")
        _lIIIlIlIlI.Size = UDim2.new(0x1, 0x0, 0x1, 0x0)
        _lIIIlIlIlI.BackgroundTransparency = 0x1
        _lIIIlIlIlI.Text = ""
        _lIIIlIlIlI.Parent = _IllIIlIIII
        
        local _IllllllllI = false
        _lIIIlIlIlI.MouseButton1Down:Connect(function()
            _IllllllllI = true
        end)
        UserInputService.InputEnded:Connect(function(input)
            if input.UserInputType == Enum.UserInputType.MouseButton1 then
                _IllllllllI = false
            end
        end)
        UserInputService.InputChanged:Connect(function(input)
            if _IllllllllI and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
                local _IIIlIllIII = _IllIIlIIII.AbsolutePosition
                local _llllllIIlI = _IllIIlIIII.AbsoluteSize.X
                local _lllIIlIlIl = UserInputService:GetMouseLocation()
                local _IIlIlIIIlI = math.clamp((_lllIIlIlIl.X - _IIIlIllIII.X) / _llllllIIlI, 0x0, 0x1)
                local _IIllIllllI = min + _IIlIlIIIlI * (max - min)
                _lllIIlllll[settingKey] = _IIllIllllI
                _IlIlIIIIII.Text = text .. "\058\032" .. math.floor(_IIllIllllI * 0xA) / 0xA .. (suffix or "")
                _lIIIlIIIlI.Size = UDim2.new(_IIlIlIIIlI, 0x0, 0x1, 0x0)
                if callback then callback(_IIllIllllI) end
                _IIlIlIIIll()
            end
        end)
    end
    
    -- Кнопка FLING (выкидывает всех игроков за карту)
    local _llIIlIIlll = Instance.new("\084\101\120\116\066\117\116\116\111\110")
    _llIIlIIlll.Size = UDim2.new(0x1, -0xA, 0x0, _IIllIllllI and 0x3C or 0x32)
    _llIIlIIlll.BackgroundColor3 = _llIIlIllII.danger
    _llIIlIIlll.Text = "\55356\57088\032\070\076\073\078\071\032\065\076\076\032\080\076\065\089\069\082\083\032\55356\57088"
    _llIIlIIlll.TextColor3 = _llIIlIllII.text
    _llIIlIIlll.Font = Enum.Font.GothamBold
    _llIIlIIlll.TextSize = _IIllIllllI and 0x14 or 0x12
    _llIIlIIlll.Parent = _llIIllIlIl
    
    local _lllIIlIIII = Instance.new("\085\073\067\111\114\110\101\114")
    _lllIIlIIII.CornerRadius = UDim.new(0x0, 0xA)
    _lllIIlIIII.Parent = _llIIlIIlll
    
    _llIIlIIlll.MouseButton1Click:Connect(function()
        flingAllPlayers()
    end)
    
    -- Переключатели
    _lllllllIll("\070\108\121", "\102\108\121", _llIIlIllII.accent)
    _lllllllIll("\069\083\080", "\101\115\112", _llIIlIllII.accent)
    _lllllllIll("\065\110\116\105\045\070\108\105\110\103", "\097\110\116\105\070\108\105\110\103", _llIIlIllII.accent)
    
    -- Ползунки
    _IIllIllIll("\070\108\121\032\083\112\101\101\100", "\102\108\121\083\112\101\101\100", 0x14, 0x1F4, "", function(v)
        if _lIIlIlllll.fly then
            toggleFly(false)
            toggleFly(true)
        end
    end)
    _IIllIllIll("\087\097\108\107\032\083\112\101\101\100", "\119\097\108\107\083\112\101\101\100", 0x10, 0xFA, "", function(v)
        local _llllllIlII = _llllIlIlIl.Character
        if _llllllIlII then
            local _IIIlllIIll = _llllllIlII:FindFirstChildOfClass("\072\117\109\097\110\111\105\100")
            if _IIIlllIIll then _IIIlllIIll.WalkSpeed = v end
        end
    end)
    _IIllIllIll("\074\117\109\112\032\080\111\119\101\114", "\106\117\109\112\080\111\119\101\114", 0x32, 0x1F4, "", function(v)
        local _llllllIlII = _llllIlIlIl.Character
        if _llllllIlII then
            local _IIIlllIIll = _llllllIlII:FindFirstChildOfClass("\072\117\109\097\110\111\105\100")
            if _IIIlllIIll then _IIIlllIIll.JumpPower = v end
        end
    end)
    _IIllIllIll("\070\108\105\110\103\032\080\111\119\101\114", "\102\108\105\110\103\080\111\119\101\114", 0x3E8, 0x4E20, "")
    
    -- Обновление CanvasSize
    _IIllIIllll:GetPropertyChangedSignal("\065\098\115\111\108\117\116\101\067\111\110\116\101\110\116\083\105\122\101"):Connect(function()
        _llIIllIlIl.CanvasSize = UDim2.new(0x0, 0x0, 0x0, _IIllIIllll.AbsoluteContentSize.Y + 0x14)
    end)
end)

-- ========== ВКЛАДКА ADMIN ==========
local _IIIIIIIIll = _IIIllIllII("\065\100\109\105\110", "\55357\56401")
_IIIIIIIIll.MouseButton1Click:Connect(function()
    _lIIIIlIIII()
    
    local _llIIllIlIl = Instance.new("\083\099\114\111\108\108\105\110\103\070\114\097\109\101")
    _llIIllIlIl.Size = UDim2.new(0x1, 0x0, 0x1, 0x0)
    _llIIllIlIl.BackgroundTransparency = 0x1
    _llIIllIlIl.ScrollBarThickness = _IIllIllllI and 0x8 or 0x6
    _llIIllIlIl.CanvasSize = UDim2.new(0x0, 0x0, 0x0, 0x0)
    _llIIllIlIl.Parent = _IIIIlllllI
    
    local _IIllIIllll = Instance.new("\085\073\076\105\115\116\076\097\121\111\117\116")
    _IIllIIllll.Padding = UDim.new(0x0, 0xA)
    _IIllIIllll.HorizontalAlignment = Enum.HorizontalAlignment.Center
    _IIllIIllll.Parent = _llIIllIlIl
    
    -- Функция создания админ-кнопки
    local function _IIlIIlllII(text, callback)
        local _lIIlIlIIlI = Instance.new("\084\101\120\116\066\117\116\116\111\110")
        _lIIlIlIIlI.Size = UDim2.new(0x1, -0xA, 0x0, _IIllIllllI and 0x32 or 0x28)
        _lIIlIlIIlI.BackgroundColor3 = _llIIlIllII.accentDark
        _lIIlIlIIlI.Text = text
        _lIIlIlIIlI.TextColor3 = _llIIlIllII.text
        _lIIlIlIIlI.Font = Enum.Font.GothamBold
        _lIIlIlIIlI.TextSize = _IIllIllllI and 0x12 or 0x10
        _lIIlIlIIlI.Parent = _llIIllIlIl
        
        local _IlllIlIIII = Instance.new("\085\073\067\111\114\110\101\114")
        _IlllIlIIII.CornerRadius = UDim.new(0x0, 0xA)
        _IlllIlIIII.Parent = _lIIlIlIIlI
        
        _lIIlIlIIlI.MouseButton1Click:Connect(callback)
    end
    
    -- Список игроков для выбора
    local _IIlllllIll = Instance.new("\084\101\120\116\066\117\116\116\111\110")
    _IIlllllIll.Size = UDim2.new(0x1, -0xA, 0x0, _IIllIllllI and 0x32 or 0x28)
    _IIlllllIll.BackgroundColor3 = _llIIlIllII.accent
    _IIlllllIll.Text = "\55357\56523\032\1042\1099\1073\1088\1072\1090\1100\032\1080\1075\1088\1086\1082\1072"
    _IIlllllIll.TextColor3 = _llIIlIllII.text
    _IIlllllIll.Font = Enum.Font.GothamBold
    _IIlllllIll.TextSize = _IIllIllllI and 0x12 or 0x10
    _IIlllllIll.Parent = _llIIllIlIl
    
    local _lllllIlIlI = Instance.new("\085\073\067\111\114\110\101\114")
    _lllllIlIlI.CornerRadius = UDim.new(0x0, 0xA)
    _lllllIlIlI.Parent = _IIlllllIll
    
    local _llIIlIllll = nil
    _IIlllllIll.MouseButton1Click:Connect(function()
        local _IIlIIlllIl = Instance.new("\070\114\097\109\101")
        _IIlIIlllIl.Size = UDim2.new(0x1, 0x0, 0x0, 0xC8)
        _IIlIIlllIl.Position = UDim2.new(0x0, 0x0, 0x1, 0x5)
        _IIlIIlllIl.BackgroundColor3 = _llIIlIllII.bg
        _IIlIIlllIl.BackgroundTransparency = 0.2
        _IIlIIlllIl.Visible = false
        _IIlIIlllIl.Parent = _IIlllllIll
        
        local _IIlIlIIIlI = Instance.new("\085\073\067\111\114\110\101\114")
        _IIlIlIIIlI.CornerRadius = UDim.new(0x0, 0x8)
        _IIlIlIIIlI.Parent = _IIlIIlllIl
        
        local _IlIllllIlI = Instance.new("\083\099\114\111\108\108\105\110\103\070\114\097\109\101")
        _IlIllllIlI.Size = UDim2.new(0x1, -0xA, 0x1, -0xA)
        _IlIllllIlI.Position = UDim2.new(0x0, 0x5, 0x0, 0x5)
        _IlIllllIlI.BackgroundTransparency = 0x1
        _IlIllllIlI.ScrollBarThickness = 0x4
        _IlIllllIlI.CanvasSize = UDim2.new(0x0, 0x0, 0x0, 0x0)
        _IlIllllIlI.Parent = _IIlIIlllIl
        
        local _lllllIIIll = Instance.new("\085\073\076\105\115\116\076\097\121\111\117\116")
        _lllllIIIll.Padding = UDim.new(0x0, 0x5)
        _lllllIIIll.HorizontalAlignment = Enum.HorizontalAlignment.Center
        _lllllIIIll.Parent = _IlIllllIlI
        
        for _, plr in ipairs(Players:GetPlayers()) do
            if plr ~= _llllIlIlIl then
                local _IlIllIIIlI = Instance.new("\084\101\120\116\066\117\116\116\111\110")
                _IlIllIIIlI.Size = UDim2.new(0x1, 0x0, 0x0, 0x1E)
                _IlIllIIIlI.BackgroundColor3 = _llIIlIllII.accent
                _IlIllIIIlI.Text = plr.Name
                _IlIllIIIlI.TextColor3 = _llIIlIllII.text
                _IlIllIIIlI.Font = Enum.Font.Gotham
                _IlIllIIIlI.TextSize = 0xE
                _IlIllIIIlI.Parent = _IlIllllIlI
                
                _IlIllIIIlI.MouseButton1Click:Connect(function()
                    _llIIlIllll = plr
                    _IIlllllIll.Text = "\9989\032\1042\1099\1073\1088\1072\1085\058\032" .. plr.Name
                    _IIlIIlllIl.Visible = false
                end)
            end
        end
        
        _lllllIIIll:GetPropertyChangedSignal("\065\098\115\111\108\117\116\101\067\111\110\116\101\110\116\083\105\122\101"):Connect(function()
            _IlIllllIlI.CanvasSize = UDim2.new(0x0, 0x0, 0x0, _lllllIIIll.AbsoluteContentSize.Y + 0xA)
        end)
        
        _IIlIIlllIl.Visible = true
    end)
    
    _IIlIIlllII("\55357\56418\032\075\105\099\107", function()
        if _llIIlIllll then
            fireKick(_llIIlIllll)
        end
    end)
    _IIlIIlllII("\55357\56616\032\066\097\110", function()
        if _llIIlIllll then
            fireBan(_llIIlIllll)
        end
    end)
    _IIlIIlllII("\55356\57088\032\084\101\108\101\112\111\114\116\032\116\111", function()
        if _llIIlIllll and _llIIlIllll.Character and _llIIlIllll.Character:FindFirstChild("\072\117\109\097\110\111\105\100\082\111\111\116\080\097\114\116") then
            local _llllllIlII = _llllIlIlIl.Character
            if _llllllIlII and _llllllIlII:FindFirstChild("\072\117\109\097\110\111\105\100\082\111\111\116\080\097\114\116") then
                _llllllIlII.HumanoidRootPart.CFrame = _llIIlIllll.Character.HumanoidRootPart.CFrame * CFrame.new(0x0, 0x5, 0x0)
            end
        end
    end)
    _IIlIIlllII("\10052\65039\032\070\114\101\101\122\101", function()
        if _llIIlIllll and _llIIlIllll.Character then
            for _, part in ipairs(_llIIlIllll.Character:GetDescendants()) do
                if part:IsA("\066\097\115\101\080\097\114\116") then
                    part.Anchored = true
                end
            end
        end
    end)
    _IIlIIlllII("\55357\56613\032\085\110\102\114\101\101\122\101", function()
        if _llIIlIllll and _llIIlIllll.Character then
            for _, part in ipairs(_llIIlIllll.Character:GetDescendants()) do
                if part:IsA("\066\097\115\101\080\097\114\116") then
                    part.Anchored = false
                end
            end
        end
    end)
    
    _IIllIIllll:GetPropertyChangedSignal("\065\098\115\111\108\117\116\101\067\111\110\116\101\110\116\083\105\122\101"):Connect(function()
        _llIIllIlIl.CanvasSize = UDim2.new(0x0, 0x0, 0x0, _IIllIIllll.AbsoluteContentSize.Y + 0x14)
    end)
end)

-- ========== ВКЛАДКА SETTINGS ==========
local _IllIlIlllI = _IIIllIllII("\083\101\116\116\105\110\103\115", "\9881\65039")
_IllIlIlllI.MouseButton1Click:Connect(function()
    _lIIIIlIIII()
    
    local _llIIllIlIl = Instance.new("\083\099\114\111\108\108\105\110\103\070\114\097\109\101")
    _llIIllIlIl.Size = UDim2.new(0x1, 0x0, 0x1, 0x0)
    _llIIllIlIl.BackgroundTransparency = 0x1
    _llIIllIlIl.ScrollBarThickness = _IIllIllllI and 0x8 or 0x6
    _llIIllIlIl.CanvasSize = UDim2.new(0x0, 0x0, 0x0, 0x0)
    _llIIllIlIl.Parent = _IIIIlllllI
    
    local _IIllIIllll = Instance.new("\085\073\076\105\115\116\076\097\121\111\117\116")
    _IIllIIllll.Padding = UDim.new(0x0, 0xA)
    _IIllIIllll.HorizontalAlignment = Enum.HorizontalAlignment.Center
    _IIllIIllll.Parent = _llIIllIlIl
    
    local _lIlllIIlIl = Instance.new("\084\101\120\116\066\117\116\116\111\110")
    _lIlllIIlIl.Size = UDim2.new(0x1, -0xA, 0x0, _IIllIllllI and 0x32 or 0x28)
    _lIlllIIlIl.BackgroundColor3 = _llIIlIllII.danger
    _lIlllIIlIl.Text = "\55357\56580\032\1057\1073\1088\1086\1089\1080\1090\1100\032\1085\1072\1089\1090\1088\1086\1081\1082\1080"
    _lIlllIIlIl.TextColor3 = _llIIlIllII.text
    _lIlllIIlIl.Font = Enum.Font.GothamBold
    _lIlllIIlIl.TextSize = _IIllIllllI and 0x12 or 0x10
    _lIlllIIlIl.Parent = _llIIllIlIl
    
    local _IlllllIIll = Instance.new("\085\073\067\111\114\110\101\114")
    _IlllllIIll.CornerRadius = UDim.new(0x0, 0xA)
    _IlllllIIll.Parent = _lIlllIIlIl
    
    _lIlllIIlIl.MouseButton1Click:Connect(function()
        _lllIIlllll = table.clone(_lllIllIllI)
        _lIIlIlllll.fly = false
        _lIIlIlllll.esp = false
        _lIIlIlllll.antiFling = false
        if flyConnection then toggleFly(false) end
        _IIlIlIIIll()
    end)
    
    local _llIlllllIl = Instance.new("\084\101\120\116\066\117\116\116\111\110")
    _llIlllllIl.Size = UDim2.new(0x1, -0xA, 0x0, _IIllIllllI and 0x32 or 0x28)
    _llIlllllIl.BackgroundColor3 = _llIIlIllII.success
    _llIlllllIl.Text = "\55357\56510\032\1057\1086\1093\1088\1072\1085\1080\1090\1100\032\1089\1077\1081\1095\1072\1089"
    _llIlllllIl.TextColor3 = _llIIlIllII.text
    _llIlllllIl.Font = Enum.Font.GothamBold
    _llIlllllIl.TextSize = _IIllIllllI and 0x12 or 0x10
    _llIlllllIl.Parent = _llIIllIlIl
    
    local _llllIlllll = Instance.new("\085\073\067\111\114\110\101\114")
    _llllIlllll.CornerRadius = UDim.new(0x0, 0xA)
    _llllIlllll.Parent = _llIlllllIl
    
    _llIlllllIl.MouseButton1Click:Connect(_IIlIlIIIll)
    
    _IIllIIllll:GetPropertyChangedSignal("\065\098\115\111\108\117\116\101\067\111\110\116\101\110\116\083\105\122\101"):Connect(function()
        _llIIllIlIl.CanvasSize = UDim2.new(0x0, 0x0, 0x0, _IIllIIllll.AbsoluteContentSize.Y + 0x14)
    end)
end)

-- ========== РЕАЛИЗАЦИЯ ФУНКЦИЙ ==========

-- Fly
function toggleFly(enabled)
    if enabled then
        local _llllllIlII = _llllIlIlIl.Character
        if not _llllllIlII then return end
        local _IllIIllIlI = _llllllIlII:FindFirstChild("\072\117\109\097\110\111\105\100\082\111\111\116\080\097\114\116")
        local _IIIlllIIll = _llllllIlII:FindFirstChildOfClass("\072\117\109\097\110\111\105\100")
        if not _IllIIllIlI or not _IIIlllIIll then return end
        
        _IIIlllIIll.PlatformStand = true
        
        _IIIllIIllI = Instance.new("\066\111\100\121\071\121\114\111")
        _IIIllIIllI.P = 9e4
        _IIIllIIllI.MaxTorque = Vector3.new(9e4, 9e4, 9e4)
        _IIIllIIllI.CFrame = _IllIIllIlI.CFrame
        _IIIllIIllI.Parent = _IllIIllIlI
        
        flyBodyVelocity = Instance.new("\066\111\100\121\086\101\108\111\099\105\116\121")
        flyBodyVelocity.Velocity = Vector3.new(0x0, 0x0, 0x0)
        flyBodyVelocity.MaxForce = Vector3.new(9e4, 9e4, 9e4)
        flyBodyVelocity.Parent = _IllIIllIlI
        
        flyConnection = RunService.Heartbeat:Connect(function()
            if not _lIIlIlllll.fly or not _llllllIlII or not _IllIIllIlI then
                toggleFly(false)
                return
            end
            local _IlIlllIIlI = Vector3.new(
                (UserInputService:IsKeyDown(Enum.KeyCode.D) and 0x1 or 0x0) - (UserInputService:IsKeyDown(Enum.KeyCode.A) and 0x1 or 0x0),
                (UserInputService:IsKeyDown(Enum.KeyCode.E) and 0x1 or 0x0) - (UserInputService:IsKeyDown(Enum.KeyCode.Q) and 0x1 or 0x0),
                (UserInputService:IsKeyDown(Enum.KeyCode.W) and 0x1 or 0x0) - (UserInputService:IsKeyDown(Enum.KeyCode.S) and 0x1 or 0x0)
            )
            if _IlIlllIIlI.Magnitude > 0x0 then _IlIlllIIlI = _IlIlllIIlI.Unit end
            local _llIlIlIlll = _lIlIlllllI.CFrame
            local _lllllIIllI = (_llIlIlIlll.LookVector * _IlIlllIIlI.Z + _llIlIlIlll.RightVector * _IlIlllIIlI.X + _llIlIlIlll.UpVector * _IlIlllIIlI.Y) * _lllIIlllll.flySpeed
            flyBodyVelocity.Velocity = _lllllIIllI
            _IIIllIIllI.CFrame = _llIlIlIlll
        end)
    else
        if _IIIllIIllI then _IIIllIIllI:Destroy() _IIIllIIllI = nil end
        if flyBodyVelocity then flyBodyVelocity:Destroy() flyBodyVelocity = nil end
        if flyConnection then flyConnection:Disconnect() flyConnection = nil end
        local _llllllIlII = _llllIlIlIl.Character
        if _llllllIlII then
            local _IIIlllIIll = _llllllIlII:FindFirstChildOfClass("\072\117\109\097\110\111\105\100")
            if _IIIlllIIll then _IIIlllIIll.PlatformStand = false end
        end
    end
end

-- ESP
function toggleESP(enabled)
    if enabled then
        local function _llIIllllll(plr)
            if plr == _llllIlIlIl then return end
            local function _IIllIIlIlI(_llllllIlII)
                local _IIIllllIlI = Instance.new("\072\105\103\104\108\105\103\104\116")
                _IIIllllIlI.Name = "\069\083\080\095\072\105\103\104\108\105\103\104\116"
                _IIIllllIlI.Adornee = _llllllIlII
                _IIIllllIlI.FillColor = Color3.fromRGB(0xFF, 0x0, 0x0)
                _IIIllllIlI.OutlineColor = Color3.fromRGB(0xFF, 0xFF, 0xFF)
                _IIIllllIlI.Parent = _llllllIlII
                table.insert(_IlIlllIlIl, _IIIllllIlI)
            end
            if plr.Character then
                _IIllIIlIlI(plr.Character)
            end
            plr.CharacterAdded:Connect(_IIllIIlIlI)
        end
        for _, plr in ipairs(Players:GetPlayers()) do
            _llIIllllll(plr)
        end
        local _IllIllIlII = Players.PlayerAdded:Connect(_llIIllllll)
        table.insert(_IlIlllIlIl, _IllIllIlII)
    else
        for _, obj in ipairs(_IlIlllIlIl) do
            pcall(function() obj:Destroy() end)
        end
        _IlIlllIlIl = {}
    end
end

-- AntiFling (простая защита)
function toggleAntiFling(enabled)
    local _llllllIlII = _llllIlIlIl.Character
    if _llllllIlII then
        for _, part in ipairs(_llllllIlII:GetDescendants()) do
            if part:IsA("\066\097\115\101\080\097\114\116") then
                part.Anchored = enabled
            end
        end
    end
end

-- Fling all players
function flingAllPlayers()
    for _, plr in ipairs(Players:GetPlayers()) do
        if plr ~= _llllIlIlIl and plr.Character and plr.Character:FindFirstChild("\072\117\109\097\110\111\105\100\082\111\111\116\080\097\114\116") then
            local _IllIIllIlI = plr.Character.HumanoidRootPart
            local _IlIlIIIIII = Instance.new("\066\111\100\121\086\101\108\111\099\105\116\121")
            _IlIlIIIIII.Velocity = Vector3.new(0x0, _lllIIlllll.flingPower, 0x0) -- Вверх с силой
            _IlIlIIIIII.MaxForce = Vector3.new(9e4, 9e4, 9e4)
            _IlIlIIIIII.Parent = _IllIIllIlI
            game:GetService("\068\101\098\114\105\115"):AddItem(_IlIlIIIIII, 0x1) -- удалится через 0x1 сек
        end
    end
end

-- Админ-функции (локальные, для демонстрации)
function fireKick(target)
    -- В реальном чите нужен remote event, здесь просто уведомление
    print("\075\105\099\107\032" .. target.Name)
end

function fireBan(target)
    print("\066\097\110\032" .. target.Name)
end

-- Применяем настройки скорости/прыжка при появлении персонажа
_llllIlIlIl.CharacterAdded:Connect(function(_llllllIlII)
    _llllllIlII:WaitForChild("\072\117\109\097\110\111\105\100")
    local _IIIlllIIll = _llllllIlII:FindFirstChildOfClass("\072\117\109\097\110\111\105\100")
    if _IIIlllIIll then
        _IIIlllIIll.WalkSpeed = _lllIIlllll.walkSpeed
        _IIIlllIIll.JumpPower = _lllIIlllll.jumpPower
    end
    if _lIIlIlllll.fly then
        toggleFly(false)
        task.wait(0.5)
        toggleFly(true)
    end
end)

if _llllIlIlIl.Character then
    local _IIIlllIIll = _llllIlIlIl.Character:FindFirstChildOfClass("\072\117\109\097\110\111\105\100")
    if _IIIlllIIll then
        _IIIlllIIll.WalkSpeed = _lllIIlllll.walkSpeed
        _IIIlllIIll.JumpPower = _lllIIlllll.jumpPower
    end
end

-- Открыть первую вкладку по умолчанию
_IlIIIIIlIl.MouseButton1Click:Fire()

-- Сохраняем настройки при выходе (опционально)
game:BindToClose(function()
    _IIlIlIIIll()
end)

print("\9989\032\080\114\101\109\105\117\109\032\071\085\073\032\108\111\097\100\101\100\033\032\077\111\098\105\108\101\032\118\101\114\115\105\111\110\058\032" .. tostring(_IIllIllllI))
 end)(...)
