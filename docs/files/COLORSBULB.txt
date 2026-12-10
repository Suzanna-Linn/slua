
-- Smooth perceptual color transition (Linear-light HSV)
local START_COLOR = vector(1, 1, 1)
local END_COLOR   = vector(0, 0, 0)
local TOTAL_STEPS = 100
local DURATION    = 8 + math.random() * 4 -- Total transition time in seconds
local GAMMA       = 2.2

-- Convert sRGB <-> Linear light so brightness progresses evenly to human eyes
local function srgbToLinear(c)
    return vector(
        math.clamp(c.x, 0, 1) ^ GAMMA,
        math.clamp(c.y, 0, 1) ^ GAMMA,
        math.clamp(c.z, 0, 1) ^ GAMMA
    )
end

local function linearToSrgb(c)
    local inv = 1.0 / GAMMA
    return vector(
        math.clamp(c.x, 0, 1) ^ inv,
        math.clamp(c.y, 0, 1) ^ inv,
        math.clamp(c.z, 0, 1) ^ inv
    )
end

-- Convert RGB [0..1] to HSV [0..1]
local function rgbToHsv(c)
    local r, g, b = c.x, c.y, c.z
    local maxC = math.max(r, g, b)
    local minC = math.min(r, g, b)
    local delta = maxC - minC

    local h = 0
    if delta > 1e-6 then
        if maxC == r then
            h = ((g - b) / delta) % 6
        elseif maxC == g then
            h = ((b - r) / delta) + 2
        else
            h = ((r - g) / delta) + 4
        end
        h /= 6
    end

    local s = if maxC > 1e-6 then delta / maxC else 0
    return h, s, maxC
end

-- Convert HSV [0..1] back to RGB [0..1]
local function hsvToRgb(h, s, v)
    h = (h % 1) * 6
    local i = math.floor(h)
    local f = h - i
    local p = v * (1 - s)
    local q = v * (1 - s * f)
    local t = v * (1 - s * (1 - f))

    if i == 0 then
        return vector(v, t, p)
    elseif i == 1 then
        return vector(q, v, p)
    elseif i == 2 then
        return vector(p, v, t)
    elseif i == 3 then
        return vector(p, q, v)
    elseif i == 4 then
        return vector(t, p, v)
    else
        return vector(v, p, q)
    end
end

-- Interpolate two sRGB colors around the hue wheel in linear light
local function lerpColorHsv(fromColor, toColor, t)
    local h1, s1, v1 = rgbToHsv(srgbToLinear(fromColor))
    local h2, s2, v2 = rgbToHsv(srgbToLinear(toColor))

    -- Preserve hue/saturation cleanly if either endpoint is black or gray
    if v1 <= 1e-6 then
        h1, s1 = h2, s2
    elseif s1 <= 1e-6 then
        h1 = h2
    end

    if v2 <= 1e-6 then
        h2, s2 = h1, s1
    elseif s2 <= 1e-6 then
        h2 = h1
    end

    -- Take the shortest path around the hue wheel ([-0.5, +0.5])
    local dh = h2 - h1
    if dh > 0.5 then
        dh -= 1.0
    elseif dh < -0.5 then
        dh += 1.0
    end

    local h = (h1 + dh * t) % 1.0
    local s = s1 + (s2 - s1) * t
    local v = v1 + (v2 - v1) * t

    local linear = hsvToRgb(h, s, v)
    return linearToSrgb(linear), linear
end

-- Keep the sphere's existing transparency (face 0)
local alpha = ll.GetAlpha(0)
local stepInterval = DURATION / TOTAL_STEPS

local function applyStep(step)
    local rawT = step / TOTAL_STEPS
    local t = 0.5 - 0.5 * math.cos(rawT * math.pi)
    local pulse = math.sin(rawT * math.pi)

    local srgbColor, linearColor = lerpColorHsv(START_COLOR, END_COLOR, t)

    local glow = 0.03 + 0.15 * pulse
    local lightIntensity = 0.4 + 0.6 * pulse
    local currentAlpha = alpha * (0.35 + 0.60 * pulse)

    ll.SetLinkPrimitiveParamsFast(LINK_THIS, {
        PRIM_COLOR, ALL_SIDES, srgbColor, currentAlpha,
        PRIM_GLOW, ALL_SIDES, glow,
        PRIM_POINT_LIGHT, true, linearColor, lightIntensity, 8.0, 0.5,
    })
end

local function startTransition()
    local currentStep = 0
    LLTimers:every(stepInterval, function()
        currentStep += 1
        applyStep(currentStep)
        if currentStep >= TOTAL_STEPS then
            START_COLOR, END_COLOR = END_COLOR, START_COLOR
            currentStep = 0
        end
    end)
end

startTransition()
