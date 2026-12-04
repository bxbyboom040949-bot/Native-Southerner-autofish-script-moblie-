--!nocheck
-- autofish.lua : client-side auto fishing loop
-- Cycle: equip best rod -> charge + CastLine -> wait FishingEvent "Bite" -> HookFish -> play the reel minigame
-- with the game's own ReelSim -> MinigameResult -> resolve illegal choice -> discard cheap fish (< minKeepPrice)
-- or FishBucket "Put" -> when bucket full, hold bucket & pour into boat crate, re-equip rod & keep fishing
-- -> stop when both bucket and crate are full.
-- Hotkey or UI button toggles the loop. Re-executing this file replaces the previous instance.

local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")

local LocalPlayer = Players.LocalPlayer
local env = (typeof(getgenv) == "function" and getgenv()) or _G

if env.__autofish then
    pcall(env.__autofish.destroy)
end

local Shared = ReplicatedStorage:WaitForChild("Shared")
local Config = Shared:WaitForChild("Config")

local Remotes = require(Shared:WaitForChild("Remotes"))
local ReelSim = require(Shared:WaitForChild("ReelSim"))
local CastRules = require(Shared:WaitForChild("CastRules"))
local BoatHold = require(Shared:WaitForChild("BoatHold"))
local FishMath = require(Shared:WaitForChild("FishMath"))
local ReleaseRules = require(Shared:WaitForChild("ReleaseRules"))
local Fishing = require(Config:WaitForChild("Fishing"))
local FishCfg = require(Config:WaitForChild("Fish"))
local AutoFish = require(Config:WaitForChild("AutoFish"))
local BoatCfg = require(Config:WaitForChild("Boat"))
local ReleaseFish = require(Config:WaitForChild("ReleaseFish"))

local CFG = {
    toggleKey = Enum.KeyCode.F6,
    -- [Config.AutoFish.POWER | game.lua:145371 | dump as uploaded | not verified live]
    castPower = tonumber(AutoFish.POWER) or 0.65,
    -- [Config.AutoFish.REACT | game.lua:145371 | dump as uploaded | not verified live]
    reactMax = tonumber(AutoFish.REACT) or 0.55,
    -- [assumption, not from the dump]
    reactMin = 0.25,
    -- [Config.AutoFish.DRIFT_STOP | game.lua:145371 | dump as uploaded | not verified live] 0 disables the check
    driftStop = tonumber(AutoFish.DRIFT_STOP) or 14,
    -- [Config.AutoFish.HELD_WAIT | game.lua:145371 | dump as uploaded | not verified live]
    heldWait = tonumber(AutoFish.HELD_WAIT) or 25,
    -- [Config.Fishing.CAST_COOLDOWN + margin | game.lua:1303106 | dump as uploaded | not verified live]
    castGap = (tonumber(Fishing.CAST_COOLDOWN) or 1) + 0.15,
    -- [assumption, not from the dump] seconds to wait for a bite before cancelling the cast
    biteTimeout = 60,
    -- [choice strings "Release" / "Keep" | Fishing.Reveal, game.lua:55988 | not verified live]
    illegalChoice = "Release",
    -- planner: look-ahead steps and candidate stride (60 steps = 1 s of fight)
    horizon = 30,
    horizonStep = 2,
    maxFailStreak = 5,
    -- discard caught fish with price below this value (0 disables discarding)
    minKeepPrice = 200,
}

local function remote(name, optional)
    local r = Remotes.get(name)
    if not optional then
        assert(r, "autofish: missing remote " .. name)
    end
    return r
end

local R = {
    cast = remote("CastLine"),
    hook = remote("HookFish"),
    result = remote("MinigameResult"),
    cancel = remote("CancelCast"),
    charge = remote("FishCharge"),
    event = remote("FishingEvent"),
    bucket = remote("FishBucket"),
    illegal = remote("IllegalChoice"),
    releaseHeld = remote("ReleaseHeldFish", true),
}

local S = {
    running = false,
    phase = "idle",
    castId = nil,
    ev = {},
    caught = nil,
    startPos = nil,
    fishedOnBoat = false,
    fish = 0,
    lostCount = 0,
    discarded = 0,
}
local conns = {}
local rng = Random.new()

local uiGui, uiDot, uiStroke, uiTitle, uiSub, uiToggleBtn, uiPriceBox

local function bucketCounts()
    local cnt = tonumber(LocalPlayer:GetAttribute("BucketCount")) or 0
    local cap = tonumber(LocalPlayer:GetAttribute("BucketCap")) or 0
    return cnt, cap
end

local function isBucketFull()
    local cnt, cap = bucketCounts()
    return cap > 0 and cnt >= cap
end

local function myBoat()
    local folder = workspace:FindFirstChild(BoatCfg.FOLDER_NAME or "Vehicles")
    if not folder then
        return nil
    end
    local host = LocalPlayer:GetAttribute("PartyBoatHost")
    local ownerId = (type(host) == "number" and host ~= 0) and host or LocalPlayer.UserId
    local direct = folder:FindFirstChild("Boat_" .. tostring(ownerId))
    if direct and direct:IsA("Model") and direct.PrimaryPart and direct:GetAttribute("Sunk") == nil then
        return direct
    end
    for _, v in ipairs(folder:GetChildren()) do
        if v:IsA("Model")
            and v:GetAttribute("OwnerUserId") == ownerId
            and v:GetAttribute("Sunk") == nil
            and v.PrimaryPart
        then
            local vt = v:GetAttribute("VehicleType")
            if vt ~= nil and (BoatCfg.BOAT_KINDS[vt] == true or vt == BoatCfg.VEHICLE_TYPE) then
                return v
            end
        end
    end
    return nil
end

local function crateCounts(boat)
    if not boat then
        return 0, 0, true
    end
    local info = BoatHold.read(boat)
    return tonumber(info.n) or 0, tonumber(info.cap) or 0, info.lifted == true
end

local function isCrateFull(boat)
    local n, cap = crateCounts(boat)
    return cap > 0 and n >= cap
end

local function updateUI()
    if not uiGui then
        return
    end
    local on = S.running
    local accent = on and Color3.fromRGB(34, 197, 94) or Color3.fromRGB(239, 68, 68)
    uiDot.BackgroundColor3 = accent
    uiStroke.Color = accent
    uiTitle.Text = on and "AUTO FISH: ON" or "AUTO FISH: OFF"
    uiTitle.TextColor3 = on and Color3.fromRGB(220, 252, 231) or Color3.fromRGB(254, 226, 226)

    if uiToggleBtn then
        uiToggleBtn.BackgroundColor3 = on and Color3.fromRGB(220, 38, 38) or Color3.fromRGB(22, 163, 74)
        uiToggleBtn.Text = on and ("ปิดสคริป (OFF) [" .. CFG.toggleKey.Name .. "]") or ("เปิดสคริป (ON) [" .. CFG.toggleKey.Name .. "]")
    end

    local bCnt, bCap = bucketCounts()
    local cCnt, cCap = crateCounts(myBoat())
    uiSub.Text = ("%s • ถัง %d/%d • ลัง %d/%d • ทิ้ง %d"):format(
        tostring(S.phase),
        bCnt,
        bCap,
        cCnt,
        cCap,
        S.discarded
    )
end

local function setPhase(phase)
    S.phase = phase
    updateUI()
end

local function getUiParent()
    if typeof(gethui) == "function" then
        local ok, root = pcall(gethui)
        if ok and root then
            return root
        end
    end
    return LocalPlayer:FindFirstChildOfClass("PlayerGui") or LocalPlayer:WaitForChild("PlayerGui", 5)
end

local function createUI(onToggle)
    local parent = getUiParent()
    if not parent then
        return
    end
    local old = parent:FindFirstChild("AutoFishStatusUI")
    if old then
        pcall(function()
            old:Destroy()
        end)
    end

    local gui = Instance.new("ScreenGui")
    gui.Name = "AutoFishStatusUI"
    gui.ResetOnSpawn = false
    gui.IgnoreGuiInset = true
    gui.DisplayOrder = 100

    local card = Instance.new("Frame")
    card.Name = "Card"
    card.AnchorPoint = Vector2.new(1, 0)
    card.Position = UDim2.new(1, -16, 0, 16)
    card.Size = UDim2.fromOffset(248, 118)
    card.BackgroundColor3 = Color3.fromRGB(18, 22, 29)
    card.BackgroundTransparency = 0.08
    card.Parent = gui

    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, 10)
    corner.Parent = card

    local stroke = Instance.new("UIStroke")
    stroke.Thickness = 1.5
    stroke.Parent = card

    local dot = Instance.new("Frame")
    dot.Name = "Dot"
    dot.Position = UDim2.new(0, 12, 0, 13)
    dot.Size = UDim2.fromOffset(12, 12)
    dot.BorderSizePixel = 0
    dot.Parent = card

    local dotCorner = Instance.new("UICorner")
    dotCorner.CornerRadius = UDim.new(1, 0)
    dotCorner.Parent = dot

    local title = Instance.new("TextLabel")
    title.Name = "Title"
    title.BackgroundTransparency = 1
    title.Position = UDim2.new(0, 32, 0, 9)
    title.Size = UDim2.new(1, -42, 0, 18)
    title.Font = Enum.Font.GothamBold
    title.TextSize = 14
    title.TextXAlignment = Enum.TextXAlignment.Left
    title.Parent = card

    local sub = Instance.new("TextLabel")
    sub.Name = "Sub"
    sub.BackgroundTransparency = 1
    sub.Position = UDim2.new(0, 12, 0, 29)
    sub.Size = UDim2.new(1, -24, 0, 15)
    sub.Font = Enum.Font.Gotham
    sub.TextSize = 11
    sub.TextColor3 = Color3.fromRGB(170, 178, 192)
    sub.TextXAlignment = Enum.TextXAlignment.Left
    sub.Parent = card

    local toggleBtn = Instance.new("TextButton")
    toggleBtn.Name = "ToggleBtn"
    toggleBtn.Position = UDim2.new(0, 12, 0, 49)
    toggleBtn.Size = UDim2.new(1, -24, 0, 28)
    toggleBtn.BorderSizePixel = 0
    toggleBtn.Font = Enum.Font.GothamBold
    toggleBtn.TextSize = 12
    toggleBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
    toggleBtn.Parent = card

    local toggleCorner = Instance.new("UICorner")
    toggleCorner.CornerRadius = UDim.new(0, 7)
    toggleCorner.Parent = toggleBtn

    local priceLabel = Instance.new("TextLabel")
    priceLabel.Name = "PriceLabel"
    priceLabel.BackgroundTransparency = 1
    priceLabel.Position = UDim2.new(0, 12, 0, 84)
    priceLabel.Size = UDim2.new(0, 126, 0, 24)
    priceLabel.Font = Enum.Font.GothamMedium
    priceLabel.TextSize = 12
    priceLabel.Text = "ทิ้งปลาที่ราคา <"
    priceLabel.TextColor3 = Color3.fromRGB(215, 222, 234)
    priceLabel.TextXAlignment = Enum.TextXAlignment.Left
    priceLabel.Parent = card

    local priceBox = Instance.new("TextBox")
    priceBox.Name = "PriceBox"
    priceBox.Position = UDim2.new(1, -104, 0, 84)
    priceBox.Size = UDim2.fromOffset(92, 24)
    priceBox.BackgroundColor3 = Color3.fromRGB(30, 36, 46)
    priceBox.BorderSizePixel = 0
    priceBox.ClearTextOnFocus = false
    priceBox.Font = Enum.Font.GothamBold
    priceBox.TextSize = 12
    priceBox.Text = tostring(CFG.minKeepPrice)
    priceBox.PlaceholderText = "0 = ปิด"
    priceBox.TextColor3 = Color3.fromRGB(248, 250, 252)
    priceBox.Parent = card

    local boxCorner = Instance.new("UICorner")
    boxCorner.CornerRadius = UDim.new(0, 6)
    boxCorner.Parent = priceBox

    local boxStroke = Instance.new("UIStroke")
    boxStroke.Thickness = 1
    boxStroke.Color = Color3.fromRGB(71, 85, 105)
    boxStroke.Parent = priceBox

    table.insert(
        conns,
        toggleBtn.MouseButton1Click:Connect(function()
            onToggle()
        end)
    )

    table.insert(
        conns,
        priceBox.FocusLost:Connect(function()
            local n = tonumber(priceBox.Text)
            if n and n >= 0 then
                CFG.minKeepPrice = math.floor(n)
            end
            priceBox.Text = tostring(CFG.minKeepPrice)
        end)
    )

    gui.Parent = parent
    uiGui, uiDot, uiStroke, uiTitle, uiSub, uiToggleBtn, uiPriceBox =
        gui, dot, stroke, title, sub, toggleBtn, priceBox
    updateUI()
end

local function say(msg, toast)
    print("[autofish] " .. msg)
    if toast then
        local gui = LocalPlayer:FindFirstChild("PlayerGui")
        local ns = gui and gui:FindFirstChild("NS_UI")
        local fn = ns and ns:FindFirstChild("Toast")
        if fn and fn:IsA("BindableFunction") then
            pcall(fn.Invoke, fn, "[autofish] " .. msg)
        end
    end
end

local function reasonOf(reply, default)
    if type(reply) == "table" and reply.key then
        return tostring(reply.key)
    end
    return default
end

local function actor()
    local ch = LocalPlayer.Character
    local hum = ch and ch:FindFirstChildOfClass("Humanoid")
    local root = ch and ch:FindFirstChild("HumanoidRootPart")
    if hum and root and root:IsA("BasePart") and hum.Health > 0 then
        return ch, hum, root
    end
    return nil
end

local function flatDist(a, b)
    return Vector2.new(a.X - b.X, a.Z - b.Z).Magnitude
end

local function toolWith(container, attr)
    if not container then
        return nil
    end
    for _, v in ipairs(container:GetChildren()) do
        if v:IsA("Tool") and v:GetAttribute(attr) ~= nil then
            return v
        end
    end
    return nil
end

local function bestRodIn(container, currentBest, currentLevel)
    if not container then
        return currentBest, currentLevel
    end
    for _, v in ipairs(container:GetChildren()) do
        if v:IsA("Tool") then
            local raw = v:GetAttribute("RodLevel")
            if raw ~= nil then
                local lvl = tonumber(raw) or 0
                if lvl > currentLevel then
                    currentBest = v
                    currentLevel = lvl
                end
            end
        end
    end
    return currentBest, currentLevel
end

local function ensureRod(ch, hum)
    local best, bestLvl = nil, -math.huge
    best, bestLvl = bestRodIn(ch, best, bestLvl)
    best, bestLvl = bestRodIn(LocalPlayer:FindFirstChildOfClass("Backpack"), best, bestLvl)
    if not best then
        return nil
    end
    if best.Parent == ch then
        return best
    end
    hum:EquipTool(best)
    local t0 = os.clock()
    while best.Parent ~= ch and os.clock() - t0 < 2 do
        task.wait(0.05)
    end
    if best.Parent == ch then
        return best
    end
    return nil
end

local function ensureBucket(ch, hum)
    local held = toolWith(ch, "FishBucketItem")
    if held then
        return held
    end
    local tool = toolWith(LocalPlayer:FindFirstChildOfClass("Backpack"), "FishBucketItem")
    if not tool then
        return nil
    end
    hum:EquipTool(tool)
    local t0 = os.clock()
    while tool.Parent ~= ch and os.clock() - t0 < 2 do
        task.wait(0.05)
    end
    if tool.Parent == ch then
        return tool
    end
    return nil
end

local function hasBucket(ch)
    return toolWith(ch, "FishBucketItem") ~= nil
        or toolWith(LocalPlayer:FindFirstChildOfClass("Backpack"), "FishBucketItem") ~= nil
end

-- events keyed by castId, so a Bite that lands before CastLine returns is not lost
table.insert(
    conns,
    R.event.OnClientEvent:Connect(function(kind, data)
        if type(data) ~= "table" then
            data = {}
        end
        if kind == "Caught" then
            if type(data.fish) == "table" then
                S.caught = data.fish
            end
            return
        end
        local id = data.castId
        if id == nil then
            return
        end
        local e = S.ev[id]
        if not e then
            e = {}
            S.ev[id] = e
        end
        if kind == "Bite" then
            e.bite = { window = tonumber(data.window) or Fishing.REACTION_WINDOW, at = os.clock() }
        elseif kind == "Lost" then
            e.lost = true
        elseif kind == "Ended" then
            e.ended = true
        end
    end)
)

table.insert(
    conns,
    LocalPlayer:GetAttributeChangedSignal("BucketCount"):Connect(updateUI)
)

local function walkDirect(ch, hum, root, goal, stopDist, timeout)
    local t0 = os.clock()
    local lastPos = root.Position
    local stuckAt = os.clock()
    hum:MoveTo(goal)
    while S.running and os.clock() - t0 < timeout do
        if hum.Health <= 0 then
            return false, "DEAD"
        end
        if flatDist(root.Position, goal) <= stopDist then
            hum:MoveTo(root.Position)
            return true
        end
        if os.clock() - stuckAt > 0.6 then
            if (root.Position - lastPos).Magnitude < 0.8 then
                hum.Jump = true
            end
            lastPos = root.Position
            stuckAt = os.clock()
            hum:MoveTo(goal)
        end
        task.wait(0.1)
    end
    return false, "WALK_TIMEOUT"
end

local function boatCratesOf(boat)
    local list = {}
    if not boat then
        return list
    end
    for _, v in ipairs(boat:GetChildren()) do
        if v:IsA("Model") and (v.Name == "BoatCrate" or string.match(v.Name, "^BoatCrate%d+$")) then
            local idx = v:GetAttribute("CrateIndex") or tonumber(string.match(v.Name, "%d+$")) or 1
            local part = v.PrimaryPart or v:FindFirstChildWhichIsA("BasePart", true)
            if part then
                table.insert(list, { model = v, index = idx, part = part })
            end
        end
    end
    table.sort(list, function(a, b)
        return a.index < b.index
    end)
    return list
end

local function pourToCrate(boat)
    if not boat or not boat.Parent then
        return false, "NO_BOAT"
    end
    local ch, hum, root = actor()
    if not ch then
        return false, "NO_CHARACTER"
    end

    setPhase("pouring")
    if not ensureBucket(ch, hum) then
        setPhase("idle")
        return false, "NO_BUCKET"
    end

    local crates = boatCratesOf(boat)
    local targetPart = (crates[1] and crates[1].part) or boat.PrimaryPart
    if targetPart and flatDist(root.Position, targetPart.Position) > 6 then
        walkDirect(ch, hum, root, targetPart.Position + Vector3.new(0, 2, 0), 5, 10)
    end
    task.wait(0.15)

    local t0 = os.clock()
    while S.running and isBucketFull() and not isCrateFull(boat) and os.clock() - t0 < 8 do
        if not ensureBucket(ch, hum) then
            setPhase("idle")
            return false, "NO_BUCKET"
        end
        local before = bucketCounts()
        local ok, reply = pcall(function()
            return R.bucket:InvokeServer("Pour")
        end)
        if ok and type(reply) == "table" and not reply.ok and reply.key and reply.key ~= "TOO_FAST" then
            if reply.key == "CRATE_FULL" or reply.key == "BOAT_CRATE_FULL" then
                break
            end
        end
        local waitEnd = os.clock() + 1.8
        while S.running and os.clock() < waitEnd do
            if bucketCounts() < before or isCrateFull(boat) then
                break
            end
            task.wait(0.1)
        end
        updateUI()
    end

    setPhase("idle")
    return not isBucketFull() or isCrateFull(boat)
end

-- returns the held fish into the bucket; false + reason when it cannot
local function stow(ch)
    local t0 = os.clock()
    while S.running do
        local held = ch:FindFirstChild("HeldFish")
        if not held or ch:FindFirstChild("HeldFishGone") then
            return true
        end
        if held:GetAttribute("BucketOk") ~= true then
            return false, "HELD_NOT_BUCKETABLE"
        end
        if not hasBucket(ch) then
            return false, "NO_BUCKET"
        end
        if isBucketFull() then
            return false, "BUCKET_FULL"
        end
        local ok, reply = pcall(function()
            return R.bucket:InvokeServer("Put")
        end)
        if ok and type(reply) == "table" and not reply.ok and reply.key and reply.key ~= "TOO_FAST" then
            return false, tostring(reply.key)
        end
        if os.clock() - t0 > CFG.heldWait then
            return false, "HELD_TIMEOUT"
        end
        task.wait(0.45)
    end
    return false, "stopped"
end

local function handleFullStorage()
    if not isBucketFull() then
        return true
    end
    local boat = myBoat()
    if not boat then
        return false, "BUCKET_FULL"
    end
    if isCrateFull(boat) then
        return false, "bucket and crate are full"
    end

    local okPour, whyPour = pourToCrate(boat)
    if not okPour then
        return false, whyPour or "POUR_FAILED"
    end

    local curCh, curHum, root = actor()
    if root then
        if not S.fishedOnBoat and S.startPos and flatDist(root.Position, S.startPos) > 4 then
            walkDirect(curCh, curHum, root, S.startPos, 4, 10)
        elseif S.fishedOnBoat then
            S.startPos = root.Position
        end
    end
    if curCh and curHum then
        ensureRod(curCh, curHum)
    end
    return true
end

local function castLine(ch, root)
    local why = CastRules.why(LocalPlayer, ch, nil, CastRules.nearHole(root.Position))
    if why then
        return nil, tostring(why)
    end

    local look = root.CFrame.LookVector
    local flat = Vector3.new(look.X, 0, look.Z)
    local aim = flat.Magnitude > 0.001 and flat.Unit or Vector3.new(0, 0, -1)
    aim = CastRules.aimFor(LocalPlayer, ch, aim)

    setPhase("charging")
    local t0 = os.clock()
    R.charge:FireServer(true)
    task.wait(math.clamp(CFG.castPower, 0.05, 1) * Fishing.CHARGE_TIME)
    if not S.running then
        R.charge:FireServer(false)
        setPhase("idle")
        return nil, "stopped"
    end

    local power = math.clamp((os.clock() - t0) / Fishing.CHARGE_TIME, 0, 1)
    local ok, reply = pcall(function()
        return R.cast:InvokeServer(power, aim)
    end)
    if ok and type(reply) == "table" and reply.ok and type(reply.args) == "table" and reply.args.castId ~= nil then
        setPhase("cast")
        return reply.args.castId
    end

    R.charge:FireServer(false)
    setPhase("idle")
    return nil, reasonOf(reply, "CAST_FAILED")
end

local function waitBite(castId)
    local t0 = os.clock()
    while S.running do
        local e = S.ev[castId]
        if e then
            if e.bite then
                return e.bite
            end
            if e.lost or e.ended then
                return nil, "LOST"
            end
        end
        if os.clock() - t0 > CFG.biteTimeout then
            return nil, "BITE_TIMEOUT"
        end
        task.wait(0.05)
    end
    return nil, "stopped"
end

local function hookFish(castId, bite)
    local remaining = bite.window - (os.clock() - bite.at)
    local react = rng:NextNumber(CFG.reactMin, math.max(CFG.reactMin, math.min(CFG.reactMax, bite.window * 0.6)))
    local delay = math.clamp(react, 0, math.max(0, remaining - (tonumber(Fishing.LATENCY_GRACE) or 0.4)))
    if delay > 0 then
        task.wait(delay)
    end
    if not S.running then
        return nil, "stopped"
    end
    local ok, reply = pcall(function()
        return R.hook:InvokeServer(castId)
    end)
    if ok and type(reply) == "table" and reply.ok and type(reply.args) == "table" and type(reply.args.params) == "table" then
        return reply.args.params
    end
    return nil, reasonOf(reply, "HOOK_FAILED")
end

-- Plays the reel minigame in real time on the game's own ReelSim.
local function fight(castId, params)
    local STEP, ACCEL, DAMPING = ReelSim.STEP, ReelSim.ACCEL, ReelSim.DAMPING
    local maxSteps = ReelSim.maxSteps(params)
    local H, KS = CFG.horizon, CFG.horizonStep

    local n = maxSteps + H + 2
    local shown = table.create(n, 0.5)
    local zone = table.create(n, 0.3)
    local ghost = ReelSim.new(params)
    for i = 1, n do
        ReelSim.step(ghost, false)
        if params.v2 then
            shown[i] = ghost.shown
            zone[i] = ghost.zs
        else
            shown[i] = ghost.fishPos
            zone[i] = params.zoneSize
        end
    end

    local sim = ReelSim.new(params)
    local forceFirst = params.waitFirst == true
    local toggles = {}
    local holding = false
    local acc = 0
    local outcome = nil

    local function decide()
        if forceFirst and sim.steps == 0 then
            return true
        end
        local i = sim.steps
        local pos0, vel0 = sim.zonePos, sim.zoneVel
        local bestCost, bestFirst = math.huge, holding
        for _, first in ipairs({ true, false }) do
            for k = 1, H, KS do
                local pos, vel, cost = pos0, vel0, 0
                for j = 0, H - 1 do
                    local hh = ((j < k) == first)
                    vel = (vel + (hh and ACCEL or -ACCEL) * STEP) * DAMPING
                    pos = pos + vel * STEP
                    local z = zone[i + j + 1]
                    if pos < 0 then
                        pos, vel = 0, 0
                    elseif pos > 1 - z then
                        pos, vel = 1 - z, 0
                    end
                    local d = math.abs(shown[i + j + 1] - (pos + z * 0.5)) - z * 0.5
                    if d > 0 then
                        cost = cost + d
                    end
                end
                if first ~= holding then
                    cost = cost + 1e-4
                end
                if cost < bestCost - 1e-12 then
                    bestCost = cost
                    bestFirst = first
                end
            end
        end
        return bestFirst
    end

    local hb = RunService.Heartbeat:Connect(function(dt)
        acc = acc + math.min(dt, ReelSim.MAX_FRAME)
        while acc >= STEP and outcome == nil do
            acc = acc - STEP
            local want = decide()
            if want ~= holding and #toggles < ReelSim.MAX_TOGGLES then
                holding = want
                table.insert(toggles, sim.steps)
            end
            ReelSim.step(sim, holding)
            if sim.broken then
                outcome = false
            elseif sim.progress >= 1 then
                outcome = true
            elseif sim.progress <= 0 or sim.steps >= maxSteps then
                outcome = false
            end
        end
    end)

    setPhase("reeling")
    local aborted = false
    while outcome == nil do
        local e = S.ev[castId]
        if not S.running or (e and e.lost) then
            aborted = true
            break
        end
        task.wait()
    end
    hb:Disconnect()

    if aborted then
        setPhase("idle")
        return nil, "ABORTED"
    end

    S.caught = nil
    local ok, reply = pcall(function()
        return R.result:InvokeServer(castId, outcome, toggles, sim.steps)
    end)
    setPhase("idle")
    if not ok or type(reply) ~= "table" or not reply.ok then
        return outcome, reasonOf(reply, "RESULT_REJECTED")
    end
    return outcome, nil
end

local function awaitCatch()
    local t0 = os.clock()
    while S.running and S.caught == nil and os.clock() - t0 < 3 do
        task.wait(0.05)
    end
    return S.caught
end

local function fishPrice(fish)
    if type(fish) ~= "table" then
        return 0
    end
    local p = tonumber(fish.price)
    if p then
        return p
    end
    local ok, calc = pcall(FishMath.catchPrice, fish)
    if ok and type(calc) == "number" then
        return math.floor(calc + 0.5)
    end
    return 0
end

local function discardCaughtFish(ch, fish)
    if not fish or fish.id == nil then
        return stow(ch)
    end

    local held = ch:FindFirstChild("HeldFish")
    if held and R.releaseHeld and ReleaseFish.ON ~= false then
        local t0 = held:GetAttribute("HeldT0")
        local minAge = (tonumber(ReleaseFish.CATCH_SHOW) or 1) + 0.05
        if type(t0) == "number" then
            local waitSec = minAge - (workspace:GetServerTimeNow() - t0)
            if waitSec > 0 and waitSec < 2 then
                task.wait(waitSec)
            end
        else
            task.wait(minAge)
        end
        if not S.running then
            return false, "stopped"
        end
        local okRel, repRel = pcall(function()
            return R.releaseHeld:InvokeServer("Release", fish.id)
        end)
        if okRel and (repRel == nil or type(repRel) ~= "table" or repRel.ok ~= false) then
            local goneAt = os.clock() + 0.8
            while S.running and ch:FindFirstChild("HeldFish") and os.clock() < goneAt do
                task.wait(0.05)
            end
            if not ch:FindFirstChild("HeldFish") then
                return true
            end
        end
    end

    -- Fallback: put into bucket then discard from bucket
    local okStow, whyStow = stow(ch)
    if not okStow then
        if whyStow == "BUCKET_FULL" then
            local okHandle, whyHandle = handleFullStorage()
            if not okHandle then
                return false, whyHandle
            end
            okStow, whyStow = stow(ch)
        end
        if not okStow then
            return false, whyStow
        end
    end

    local ids = { fish.id }
    pcall(function()
        return R.bucket:InvokeServer("DiscardHold", ids)
    end)
    local okDisc, repDisc = pcall(function()
        return R.bucket:InvokeServer("Discard", ids)
    end)
    if okDisc and type(repDisc) == "table" and repDisc.ok then
        return true
    end

    local holdSec = math.clamp(tonumber(ReleaseRules.holdSeconds(fish)) or 1.5, 0.25, 4.5)
    task.wait(holdSec)
    if not S.running then
        return false, "stopped"
    end
    pcall(function()
        return R.bucket:InvokeServer("Discard", ids)
    end)
    return true
end

local function resolveCatch(ch, fish)
    local species = FishCfg.Species and FishCfg.Species[fish.species]
    local ask = false
    if species and species.illegal then
        ask = true
        if Fishing.Illegal and Fishing.Illegal.ASK == "protected" then
            ask = species.protected == true
        end
    end
    local choice = CFG.illegalChoice
    if ask then
        if species.protected and Fishing.Illegal and Fishing.Illegal.PROTECTED_RELEASE_ONLY then
            choice = "Release"
        end
        pcall(function()
            return R.illegal:InvokeServer(fish.id, choice)
        end)
    end

    local t0 = os.clock()
    while S.running and not ch:FindFirstChild("HeldFish") and os.clock() - t0 < 1.5 do
        task.wait(0.1)
    end
    if ask and choice == "Release" and not ch:FindFirstChild("HeldFish") then
        return true
    end

    local price = fishPrice(fish)
    if CFG.minKeepPrice > 0 and price < CFG.minKeepPrice then
        local okDisc, whyDisc = discardCaughtFish(ch, fish)
        if okDisc then
            S.discarded = S.discarded + 1
            updateUI()
            say(("discarded %s ($%d < %d)"):format(tostring(fish.species), price, CFG.minKeepPrice))
            return true
        end
        return false, whyDisc
    end

    local okStow, whyStow = stow(ch)
    if not okStow and whyStow == "BUCKET_FULL" then
        local okHandle, whyHandle = handleFullStorage()
        if not okHandle then
            return false, whyHandle
        end
        return stow(ch)
    end
    return okStow, whyStow
end

local function cancelCast()
    pcall(function()
        return R.cancel:InvokeServer()
    end)
end

-- one full cycle; returns "ok" | "retry", reason | "stop", reason
local function cycle()
    local ch, hum, root = actor()
    if not ch then
        task.wait(1)
        return "retry", "NO_CHARACTER"
    end
    if LocalPlayer:GetAttribute(AutoFish.ATTR_ON or "AutoFishOn") == true then
        return "stop", "the game's own auto-fish is on"
    end

    if not S.startPos then
        S.startPos = root.Position
        local b = myBoat()
        S.fishedOnBoat = b ~= nil and BoatHold.onBoat(ch, b) or false
    end

    if CFG.driftStop > 0 and (root.Position - S.startPos).Magnitude > CFG.driftStop then
        return "stop", "moved more than " .. CFG.driftStop .. " studs from the start spot"
    end

    local okStow, whyStow = stow(ch)
    if not okStow then
        if whyStow == "BUCKET_FULL" then
            local okHandle, whyHandle = handleFullStorage()
            if not okHandle then
                return "stop", whyHandle
            end
            okStow, whyStow = stow(ch)
        end
        if not okStow then
            return "stop", whyStow
        end
    end

    if isBucketFull() then
        local okHandle, whyHandle = handleFullStorage()
        if not okHandle then
            return "stop", whyHandle
        end
    end

    ch, hum, root = actor()
    if not ch then
        return "retry", "NO_CHARACTER"
    end

    if not ensureRod(ch, hum) then
        return "stop", "no rod in character or backpack"
    end

    local castId, whyCast = castLine(ch, root)
    if not castId then
        if whyCast == "stopped" then
            return "ok"
        end
        return "retry", whyCast
    end
    S.castId = castId
    S.ev = { [castId] = {} }

    local bite, whyBite = waitBite(castId)
    if not bite then
        if whyBite == "LOST" then
            S.lostCount = S.lostCount + 1
            setPhase("idle")
            return "ok"
        end
        if whyBite == "BITE_TIMEOUT" then
            cancelCast()
            setPhase("idle")
            return "retry", whyBite
        end
        return "ok"
    end

    local params, whyHook = hookFish(castId, bite)
    if not params then
        if whyHook ~= "stopped" then
            cancelCast()
            setPhase("idle")
            return "retry", whyHook
        end
        return "ok"
    end

    local won, whyFight = fight(castId, params)
    if won == nil then
        return "ok"
    end
    if not won then
        S.lostCount = S.lostCount + 1
        say("fish got away (" .. tostring(whyFight or "fight lost") .. ")")
        return "ok"
    end
    if whyFight then
        return "retry", whyFight
    end

    local fish = awaitCatch()
    if not fish then
        return "retry", "NO_CATCH_EVENT"
    end
    S.fish = S.fish + 1
    updateUI()
    say(("caught %s (#%d, lost %d)"):format(tostring(fish.species), S.fish, S.lostCount))

    local okCatch, whyCatch = resolveCatch(ch, fish)
    if not okCatch then
        return "stop", whyCatch
    end
    return "ok"
end

local function cleanup()
    if S.phase == "charging" then
        R.charge:FireServer(false)
    elseif S.phase == "cast" then
        cancelCast()
    end
    setPhase("idle")
end

local function run()
    local fails = 0
    while S.running do
        local ok, status, why = pcall(cycle)
        if not ok then
            status, why = "retry", tostring(status)
        end
        if status == "stop" then
            say("stopped: " .. tostring(why), true)
            break
        elseif status == "retry" then
            fails = fails + 1
            if fails >= CFG.maxFailStreak then
                say("stopped after " .. fails .. " failures in a row, last: " .. tostring(why), true)
                break
            end
            task.wait(1.5)
        else
            fails = 0
        end
        task.wait(CFG.castGap)
    end
    S.running = false
    cleanup()
end

local function start()
    if S.running then
        return
    end
    if LocalPlayer:GetAttribute(AutoFish.ATTR_ON or "AutoFishOn") == true then
        say("the game's own auto-fish is on, turn it off first", true)
        return
    end
    S.running = true
    S.startPos = nil
    S.fishedOnBoat = false
    S.caught = nil
    S.ev = {}
    updateUI()
    say("on", true)
    task.spawn(run)
end

local function stop()
    if S.running then
        S.running = false
        updateUI()
        say("off", true)
    end
end

local function toggle()
    if S.running then
        stop()
    else
        start()
    end
end

local function destroy()
    S.running = false
    for _, c in ipairs(conns) do
        pcall(function()
            c:Disconnect()
        end)
    end
    table.clear(conns)
    if uiGui then
        pcall(function()
            uiGui:Destroy()
        end)
        uiGui = nil
    end
    env.__autofish = nil
end

createUI(toggle)

table.insert(
    conns,
    UserInputService.InputBegan:Connect(function(input, processed)
        if processed then
            return
        end
        if input.KeyCode == CFG.toggleKey then
            toggle()
        end
    end)
)

env.__autofish = { start = start, stop = stop, destroy = destroy, cfg = CFG, state = S }
say("loaded, " .. CFG.toggleKey.Name .. " toggles", true)
