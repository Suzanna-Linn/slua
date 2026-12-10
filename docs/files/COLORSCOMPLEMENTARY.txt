
local function getShadedColorName(color)
    local r = math.clamp(color.x, 0, 1)
    local g = math.clamp(color.y, 0, 1)
    local b = math.clamp(color.z, 0, 1)

    local maxVal = math.max(r, g, b)
    local minVal = math.min(r, g, b)
    local delta = maxVal - minVal

    local v = maxVal -- HSV Value (Brightness)
    local l = (maxVal + minVal) * 0.5 -- HSL Lightness

    -- Calculate both HSL and HSV saturations
    local sHsl = 0
    if delta > 0 then
        sHsl = delta / (1 - math.abs(2 * l - 1))
    end

    local sHsv = 0
    if maxVal > 0 then
        sHsv = delta / maxVal
    end

    -- 1. Handle neutral colors (Black, White, Grays)
    if v < 0.08 then
        return "Black"
    end
    if l >= 0.94 and delta < 0.05 then
        return "White"
    end
    if delta < 0.06 or sHsl < 0.12 then
        if l < 0.30 then
            return "Dark Gray"
        elseif l < 0.70 then
            return "Gray"
        else
            return "Light Gray"
        end
    end

    -- 2. Calculate Hue (0 to 360 degrees)
    local h = 0
    if delta > 0 then
        if maxVal == r then
            h = 60 * (((g - b) / delta) % 6)
        elseif maxVal == g then
            h = 60 * ((b - r) / delta + 2)
        else
            h = 60 * ((r - g) / delta + 4)
        end
        if h < 0 then
            h += 360
        end
    end

    -- 3. Map Hue to a base color name
    local baseName = "Red"
    if h >= 15 and h < 42 then
        -- Dark oranges read naturally as Brown
        if l < 0.36 then
            baseName = "Brown"
        else
            baseName = "Orange"
        end
    elseif h >= 42 and h < 68 then
        baseName = "Yellow"
    elseif h >= 68 and h < 95 then
        baseName = "Lime"
    elseif h >= 95 and h < 160 then
        baseName = "Green"
    elseif h >= 160 and h < 195 then
        baseName = "Cyan"
    elseif h >= 195 and h < 255 then
        baseName = "Blue"
    elseif h >= 255 and h < 290 then
        baseName = "Purple"
    elseif h >= 290 and h < 340 then
        baseName = "Magenta"
    end

    -- 4. Calculate the shade modifier
    local modifier = ""

    if baseName == "Brown" then
        if l < 0.18 then
            modifier = "Dark "
        elseif sHsl < 0.35 then
            modifier = "Muted "
        end
    elseif l >= 0.68 then
        modifier = "Light "
    elseif v >= 0.80 and sHsv >= 0.72 then
        modifier = "Bright "
    elseif l <= 0.32 then
        modifier = "Dark "
    elseif sHsl < 0.35 then
        modifier = "Muted "
    end

    return modifier .. baseName
end

local function getComplementaryColor(color)
    local r = math.clamp(color.x, 0, 1)
    local g = math.clamp(color.y, 0, 1)
    local b = math.clamp(color.z, 0, 1)

    local maxVal = math.max(r, g, b)
    local minVal = math.min(r, g, b)
    local delta = maxVal - minVal
    local l = (maxVal + minVal) * 0.5

    local sHsl = 0
    if delta > 0 then
        sHsl = delta / (1 - math.abs(2 * l - 1))
    end

    -- Perceived brightness
    local luminance = 0.2126 * r + 0.7152 * g + 0.0722 * b

    -- For grays, black, and white, return crisp black or white
    if delta < 0.06 or sHsl < 0.12 then
        if luminance <= 0.5 then
            return vector(1, 1, 1)
        else
            return vector(0, 0, 0)
        end
    end

    -- Target saturation and contrast-safe lightness
    local compS = math.max(sHsl, 0.65)
    local compL
    if luminance <= 0.5 then
        compL = math.clamp(1 - l, 0.70, 0.88)
    else
        compL = math.clamp(1 - l, 0.15, 0.30)
    end

    -- Rotate hue 180° and apply new saturation/lightness directly in RGB
    local compC = (1 - math.abs(2 * compL - 1)) * compS
    local scale = compC / delta

    return vector(
        compL + (l - r) * scale,
        compL + (l - g) * scale,
        compL + (l - b) * scale
    )
end

local function textColor()
    local faceColor = ll.GetColor(0)
    local textCol = getComplementaryColor(faceColor)
    ll.SetText(getShadedColorName(faceColor), textCol, 1)
end

function LLEvents.changed(change)
    if bit32.btest(change, CHANGED_COLOR) then
        textColor()
    end
end

textColor()
