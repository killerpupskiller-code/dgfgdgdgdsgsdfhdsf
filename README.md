-- ============================================================
--  BUILD A BOAT FOR TREASURE — АВТОФАРМ С ЯКОРЕМ НА ПАРТЕ
--
--  Копия основного скрипта с отдельной логикой автофарма:
--   * во время полёта к парту якорь ВЫКЛЮЧЕН (метод срабатывает);
--   * на парте (после долёта) якорь включается на время паузы;
--   * перед следующим полётом якорь выключается.
--  Остальные кнопки меню работают как раньше.
--
--  ПРАВИЛО: перезайди в игру и залей один раз.
-- ============================================================

-- ЕДИНЫЙ идентификатор панели. Если этот файл залит повторно,
-- он уничтожит старую панель и создаст новую (ровно одну).
local PANEL_NAME = "MTMenu_V7"
for _, old in ipairs(game:GetService("Players").LocalPlayer.PlayerGui:GetChildren()) do
    pcall(function()
        if old.Name == PANEL_NAME or old.Name == "MTMenu" or old.Name == "MultiToolMenu" then
            old:Destroy()
        end
    end)
end

local okMain, errMain = pcall(function()

    local Players = game:GetService("Players")
    local Workspace = game:GetService("Workspace")
    local TweenService = game:GetService("TweenService")
    local Player = Players.LocalPlayer
    local PlayerGui = Player:WaitForChild("PlayerGui")

    -- ---------- защищённые утилиты (никогда не бросают) ----------
    local function safeCall(fn, ...)
        local r = select(2, pcall(fn, ...))
        return r
    end

    -- ---------- ядро ----------
    local function getStages()
        local bs = Workspace:FindFirstChild("BoatStages")
        if not bs then return nil end
        return bs:FindFirstChild("NormalStages") or bs
    end

    local function getChestTrigger()
        local st = getStages()
        if not st then return nil end
        local end_ = st:FindFirstChild("TheEnd")
        if end_ then
            local chest = end_:FindFirstChild("GoldenChest")
            if chest then return chest:FindFirstChild("Trigger") or chest end
        end
        return nil
    end

    local function getRoot()
        local char = Player.Character
        return char and char:FindFirstChild("HumanoidRootPart")
    end

    -- состояние теста якоря: переключается кнопкой в меню.
    -- false — обычный PlatformStand-полёт без якоря (коллизии/события активны)
    -- true  — персонаж заякорен на всём протяжении прохода
    local anchorOn = false

    -- Плавное движение через Tween. Якорь определяется кнопкой "Якорь"
    -- в меню (anchorOn): если якорь включён — root.Anchored, если нет —
    -- обычный полёт через PlatformStand (коллизии/события активны).
    local function teleportTo(cframe)
        local root = getRoot()
        if not root then return false end
        local target = cframe + Vector3.new(0, 2, 0)
        local dist = (target.Position - root.Position).Magnitude
        local speed = 500 -- юнитов/сек, скорость прохода
        local duration = math.max(0.2, dist / speed)
        local tween = TweenService:Create(
            root,
            TweenInfo.new(duration, Enum.EasingStyle.Linear, Enum.EasingDirection.Out),
            { CFrame = target }
        )
        tween:Play()
        task.wait(duration + 0.15)
        task.wait(0.5) -- пауза НА ТОЧКЕ зоны, чтобы триггер зарегистрировал заход
        return true
    end

    -- обёртка полёта: выставляет якорь или PlatformStand на всё время
    -- прохождения, потом восстанавливает прежнее состояние.
    local function withFlight(callback)
        local root = getRoot()
        if not root then return false, "персонаж не найден" end
        local char = Player.Character
        local humanoid = char and char:FindFirstChildOfClass("Humanoid")
        local prevAnchor = root.Anchored
        local prevStand = false
        if anchorOn then
            pcall(function() root.Anchored = true end)
            if humanoid then pcall(function() humanoid.PlatformStand = false end) end
        else
            if humanoid then
                prevStand = humanoid.PlatformStand
                pcall(function() humanoid.PlatformStand = true end)
            end
        end
        local okE, errE = pcall(callback)
        if anchorOn then
            pcall(function() root.Anchored = prevAnchor end)
        else
            if humanoid then pcall(function() humanoid.PlatformStand = prevStand end) end
        end
        return okE, errE
    end

        -- ============================================================
--  СТАДИИ ПО ТОЧНЫМ ПУТЯМ (как в игре)
--  1-10: BoatStages.NormalStages.CaveStageN.DarknessPart
--  11:  TheEnd.GoldenChest.Trigger
-- ============================================================
    local function getStagePaths()
        local st = getStages()
        if not st then return {} end
        local out = {}
        for i = 1, 10 do
            local stage = st:FindFirstChild("CaveStage" .. i)
            local part = stage and stage:FindFirstChild("DarknessPart")
            if part then out[#out + 1] = part end
        end
        -- промежуточный парт: стена перед финалом (TheEnd.WaterfallEnd.Wall.Part)
        local theEnd = st:FindFirstChild("TheEnd")
        local wf = theEnd and theEnd:FindFirstChild("WaterfallEnd")
        local wall = wf and wf:FindFirstChild("Wall")
        local wallPart = wall and wall:FindFirstChild("Part")
        if wallPart then out[#out + 1] = wallPart end
        -- последняя точка: сундук в конце
        local trig = getChestTrigger()
        if trig then out[#out + 1] = trig end
        return out
    end

    -- найти платформы-точки для телепорта
    local function collectStages()
        return getStagePaths()
    end

    local function teleportStages()
        local parts = collectStages()
        if #parts == 0 then return false, "платформы не найдены" end
        local okE, errE = withFlight(function()
            for _, p in ipairs(parts) do
                teleportTo(p.CFrame)
            end
        end)
        return okE, errE
    end

    -- ============================================================
    --  ПОЛЁТ ДЛЯ АВТОФАРМА С ЯКОРЕМ НА ПАРТЕ
    --   * в полёте якорь выключен;
    --   * на парте (после долёта) якорь включается на паузу;
    --   * перед следующим полётом якорь выключается.
    -- ============================================================
    local function teleportToAuto(cframe, useAnchor)
        local root = getRoot()
        if not root then return false end
        -- во время полёта якорь выключен
        pcall(function() root.Anchored = false end)
        local target = cframe + Vector3.new(0, 2, 0)
        local dist = (target.Position - root.Position).Magnitude
        local speed = 500 -- юнитов/сек
        local duration = math.max(0.2, dist / speed)
        local tween = TweenService:Create(
            root,
            TweenInfo.new(duration, Enum.EasingStyle.Linear, Enum.EasingDirection.Out),
            { CFrame = target }
        )
        tween:Play()

        if useAnchor ~= false then
            -- Включаем якорь ЧУТЬ РАНЬШЕ прибытия: Tween продолжает двигать
            -- заякоренный HumanoidRootPart через CFrame, поэтому полёт не рвётся,
            -- а упасть в воду перед партом персонаж уже не успевает.
            local lead = math.min(0.08, duration * 0.5)
            task.wait(math.max(0, duration - lead))
            local r2 = getRoot()
            if r2 then pcall(function() r2.Anchored = true end) end

            -- Дожидаемся фактического конца твина (без лишних +0.15 с)
            tween.Completed:Wait()

            -- Короткая пауза на парте, чтобы триггер засчитал заход
            task.wait(0.35)

            -- Снимаем якорь сразу же, в том же кадре, перед следующим полётом
            local r3 = getRoot()
            if r3 then pcall(function() r3.Anchored = false end) end
        else
            -- Без якоря (стена и сундук): просто долетаем, якорь НЕ включаем
            tween.Completed:Wait()
        end
        return true
    end

    local function teleportStagesAuto()
        local parts = collectStages()
        if #parts == 0 then return false, "платформы не найдены" end
        local char = Player.Character
        local humanoid = char and char:FindFirstChildOfClass("Humanoid")
        local prevStand = humanoid and humanoid.PlatformStand or false
        if humanoid then pcall(function() humanoid.PlatformStand = false end) end
        local okE, errE = pcall(function()
            for i, p in ipairs(parts) do
                -- первые 11 точек (10 стадий + стена WaterfallEnd.Wall.Part) —
                -- с якорем, как раньше: на стене якорь включается на паузу
                -- и снимается при долёте до неё;
                -- сундук (последняя, 12-я точка) — БЕЗ включения якоря
                teleportToAuto(p.CFrame, i <= 11)
            end
        end)
        if humanoid then pcall(function() humanoid.PlatformStand = prevStand end) end
        -- на всякий случай снимаем якорь после прохода
        local root = getRoot()
        if root then pcall(function() root.Anchored = false end) end
        return okE, errE
    end

    -- ---------- создание панели ----------
    local sg = Instance.new("ScreenGui")
    sg.Name = PANEL_NAME
    sg.ResetOnSpawn = false
    sg.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
    sg.Parent = PlayerGui

    local frame = Instance.new("Frame")
    frame.Size = UDim2.new(0, 230, 0, 276)
    frame.Position = UDim2.new(0, 12, 0, 90)
    frame.BackgroundColor3 = Color3.fromRGB(22, 22, 28)
    frame.BackgroundTransparency = 0.12
    frame.BorderSizePixel = 0
    frame.Active = true
    frame.Draggable = true
    frame.Parent = sg

    local title = Instance.new("TextLabel")
    title.Size = UDim2.new(1, 0, 0, 30)
    title.BackgroundColor3 = Color3.fromRGB(18, 18, 24)
    title.Text = "MultiTool : BABFT v7"
    title.TextColor3 = Color3.fromRGB(255, 204, 66)
    title.Font = Enum.Font.GothamBold
    title.TextSize = 14
    title.Parent = frame

    local status = Instance.new("TextLabel")
    status.Size = UDim2.new(1, -16, 0, 44)
    status.Position = UDim2.new(0, 8, 0, 228)
    status.BackgroundColor3 = Color3.fromRGB(30, 30, 36)
    status.Text = "Панель загружена. Нажми кнопку."
    status.TextColor3 = Color3.fromRGB(200, 200, 200)
    status.Font = Enum.Font.Gotham
    status.TextSize = 12
    status.TextWrapped = true
    status.Parent = frame

    local function setStatus(t)
        pcall(function()
            if status and status.Parent then status.Text = tostring(t) end
        end)
    end

    -- безопасная установка текста кнопки (обёрнута, никогда не падает)
    local function setText(btn, t)
        pcall(function()
            if btn and btn.Parent then btn.Text = t end
        end)
    end
    local function setBg(btn, c)
        pcall(function()
            if btn and btn.Parent then btn.BackgroundColor3 = c end
        end)
    end

    local function makeButton(y, text, color, onClick)
        local btn = Instance.new("TextButton")
        btn.Size = UDim2.new(1, -16, 0, 32)
        btn.Position = UDim2.new(0, 8, 0, y)
        btn.BackgroundColor3 = color
        btn.Text = text
        btn.TextColor3 = Color3.fromRGB(255, 255, 255)
        btn.Font = Enum.Font.GothamBold
        btn.TextSize = 14
        btn.BorderSizePixel = 0
        btn.Parent = frame
        btn.MouseButton1Click:Connect(function()
            coroutine.wrap(function()
                local okE, errE = pcall(function() onClick() end)
                if not okE then setStatus("Ошибка: " .. tostring(errE)) end
            end)()
        end)
        return btn
    end

    local y = 36

    makeButton(y, "ТП к сундуку", Color3.fromRGB(30, 130, 210), function()
        local trig = getChestTrigger()
        if not trig then setStatus("Сундук не найден.") return end
        withFlight(function() teleportTo(trig.CFrame) end)
        setStatus("У сундука.")
    end)
    y = y + 38

    local stageOn = false
    local stageBtn = makeButton(y, "ТП по стадиям [выкл]", Color3.fromRGB(90, 70, 160), function()
        if stageOn then
            stageOn = false
            setText(stageBtn, "ТП по стадиям [выкл]")
            setBg(stageBtn, Color3.fromRGB(90, 70, 160))
            setStatus("Остановлен.")
            return
        end
        stageOn = true
        setText(stageBtn, "ТП по стадиям [ВКЛ]")
        setBg(stageBtn, Color3.fromRGB(200, 80, 60))
        setStatus("Запущен. Жду персонажа...")
        coroutine.wrap(function()
            while stageOn do
                local before = Player.Character
                if before then
                    -- проходим все стадии по очереди (1 -> 10 -> сундук)
                    local okE, msgE = pcall(teleportStages)
                    if okE then
                        setStatus("Стадии пройдены. Жду смерти/респавна...")
                    else
                        setStatus("Ошибка: " .. tostring(msgE))
                    end
                end
                -- ждём, пока персонаж умрёт и заспавнится заново.
                -- Таймаута НЕТ: не перезапускаем проход, пока персонаж жив.
                while stageOn and Player.Character == before do
                    task.wait(0.5)
                end
                -- после респавна короткая пауза перед следующим проходом
                task.wait(1)
            end
        end)()
    end)
    y = y + 38

    -- тест якоря: переключаем режим полёта
    local anchorBtn = makeButton(y, "ЯКОРЬ [выкл]", Color3.fromRGB(150, 90, 40), function()
        anchorOn = not anchorOn
        setText(anchorBtn, "ЯКОРЬ [" .. (anchorOn and "ВКЛ" or "выкл") .. "]")
        setBg(anchorBtn, anchorOn and Color3.fromRGB(200, 80, 60) or Color3.fromRGB(150, 90, 40))
        setStatus(anchorOn
            and "ЯКОРЬ ВКЛ: персонаж заякорен (телепорт без коллизий)"
            or "ЯКОРЬ ВЫКЛ: полёт через PlatformStand (работает если ловить не ловит)")
    end)
    y = y + 38

    makeButton(y, "Диагностика структуры", Color3.fromRGB(160, 120, 40), function()
        local st = getStages()
        if not st then
            setStatus("BoatStages не найдены.")
            return
        end
        -- окно диагностики прямо в GUI (консоли у экзекутора нет)
        local dg = Instance.new("ScreenGui")
        dg.Name = "MTDiag"
        dg.ResetOnSpawn = false
        dg.Parent = PlayerGui

        local bg = Instance.new("Frame")
        bg.Size = UDim2.new(0, 360, 0, 420)
        bg.Position = UDim2.new(0.5, -180, 0.5, -210)
        bg.BackgroundColor3 = Color3.fromRGB(20, 20, 26)
        bg.BorderSizePixel = 0
        bg.Parent = dg

        local lab = Instance.new("TextLabel")
        lab.Size = UDim2.new(1, 0, 0, 26)
        lab.BackgroundColor3 = Color3.fromRGB(18, 18, 24)
        lab.Text = "Структура " .. st.Name
        lab.TextColor3 = Color3.fromRGB(255, 204, 66)
        lab.Font = Enum.Font.GothamBold
        lab.TextSize = 14
        lab.Parent = bg

        local sf = Instance.new("ScrollingFrame")
        sf.Size = UDim2.new(1, 0, 1, -56)
        sf.Position = UDim2.new(0, 0, 0, 26)
        sf.BackgroundTransparency = 1
        sf.BorderSizePixel = 0
        sf.ScrollBarThickness = 6
        sf.CanvasSize = UDim2.new(0, 0, 0, 0)
        sf.AutomaticCanvasSize = Enum.AutomaticSize.Y
        sf.Parent = bg

        local layout = Instance.new("UIListLayout")
        layout.Parent = sf

        -- закрыть
        local close = Instance.new("TextButton")
        close.Size = UDim2.new(1, 0, 0, 28)
        close.Position = UDim2.new(0, 0, 1, -28)
        close.BackgroundColor3 = Color3.fromRGB(140, 40, 40)
        close.Text = "Закрыть [X]"
        close.TextColor3 = Color3.fromRGB(255, 255, 255)
        close.Font = Enum.Font.GothamBold
        close.TextSize = 13
        close.Parent = bg
        close.MouseButton1Click:Connect(function() dg:Destroy() end)

        -- заполняем список
        local function line(txt)
            local l = Instance.new("TextLabel")
            l.Size = UDim2.new(1, -8, 0, 22)
            l.Position = UDim2.new(0, 4, 0, 0)
            l.BackgroundTransparency = 1
            l.Text = txt
            l.TextXAlignment = Enum.TextXAlignment.Left
            l.TextColor3 = Color3.fromRGB(230, 230, 230)
            l.Font = Enum.Font.Code
            l.TextSize = 12
            l.Parent = sf
        end

        line(st.ClassName .. " : " .. st.Name)
        local bpCount = 0
        for _, child in ipairs(st:GetChildren()) do
            local bp = child:IsA("BasePart") and child or child:FindFirstChildOfClass("BasePart")
            local txt = child.ClassName .. " : " .. child.Name
            if bp then
                bpCount = bpCount + 1
                local s = bp.Size
                txt = txt .. string.format("  |  %.0f x %.0f x %.0f", s.X, s.Y, s.Z)
                if bp.Anchored then txt = txt .. "  [A]"
                else txt = txt .. "  [MOVE]" end
            end
            line(txt)
        end
        line("--- Итого BasePart: " .. bpCount .. " ---")
    end)
    y = y + 38

    local farming = false
    local farmBtn = makeButton(y, "АВТОФАРМ [выкл]", Color3.fromRGB(50, 120, 70), function()
        if farming then
            farming = false
            setText(farmBtn, "АВТОФАРМ [выкл]")
            setBg(farmBtn, Color3.fromRGB(50, 120, 70))
            setStatus("Автофарм остановлен.")
            return
        end
        farming = true
        setText(farmBtn, "АВТОФАРМ [ВКЛ]")
        setBg(farmBtn, Color3.fromRGB(200, 80, 60))
        setStatus("Автофарм запущен.")
        coroutine.wrap(function()
            while farming do
                local okE, msgE = pcall(teleportStagesAuto)
                if okE then
                    setStatus("Раунд: стадии + сундук. Жду респавн...")
                    local before = Player.Character
                    -- НЕ убиваем персонажа сами: игра респавнит его после сундука.
                    -- Ждём смены персонажа (до 12 сек); если игра не респавнит —
                    -- тогда сами сбрасываем для следующего раунда.
                    local t = 0
                    while farming and Player.Character == before and t < 12 do
                        task.wait(0.5)
                        t = t + 0.5
                    end
                    if farming and Player.Character == before then
                        local char = Player.Character
                        if char then pcall(function() char:BreakJoints() end) end
                        task.wait(2)
                    end
                else
                    setStatus("Раунд: ошибка " .. tostring(msgE))
                end
                task.wait(4)
            end
        end)()
    end)

    print("[MT] Панель v7 создана без ошибок.")

end) -- конец pcall ядра

if not okMain then
    warn("[MT] ОШИБКА ПРИ ЗАПУСКЕ: " .. tostring(errMain))
    print("[MT] ОШИБКА ПРИ ЗАПУСКЕ: " .. tostring(errMain))
end
