
local MIN_ALPHA = 0.65
local MAX_ALPHA = 1.00
local MIN_GLOW = 0.02
local MAX_GLOW = 0.15
local MIN_BOUNCE = 0.25
local MAX_BOUNCE = 0.95
local MIN_LIFETIME = 20.0
local MAX_LIFETIME = 32.0

local SHINY_LEVELS = { PRIM_SHINY_NONE, PRIM_SHINY_LOW, PRIM_SHINY_MEDIUM, PRIM_SHINY_HIGH }

local ballColor = vector(1.0, 1.0, 1.0)
local popped = false

local function randRange(minVal, maxVal)
    return minVal + math.random() * (maxVal - minVal)
end

local function randomBrightColor()
    local h = math.random() * 6
    local i = math.floor(h)
    local f = h - i
    local s = 0.85
    local p = 1 - s
    local q = 1 - s * f
    local t = 1 - s * (1 - f)

    if i == 0 then return vector(1, t, p)
    elseif i == 1 then return vector(q, 1, p)
    elseif i == 2 then return vector(p, 1, t)
    elseif i == 3 then return vector(p, q, 1)
    elseif i == 4 then return vector(t, p, 1)
    else return vector(1, p, q)
    end
end

local function puffAndDie()
    if popped then return end
    popped = true
    local ballScale = ll.GetScale().x

    ll.SetLinkPrimitiveParamsFast(LINK_SET, {
        PRIM_PHYSICS, false,
        PRIM_PHANTOM, true,
        PRIM_COLOR, ALL_SIDES, ballColor, 0,
        PRIM_GLOW, ALL_SIDES, 0
    })

    local particleParams = {
        PSYS_PART_FLAGS, bit32.bor(
            PSYS_PART_INTERP_COLOR_MASK,
            PSYS_PART_INTERP_SCALE_MASK,
            PSYS_PART_WIND_MASK
        ),
        PSYS_SRC_PATTERN, PSYS_SRC_PATTERN_EXPLODE,
        PSYS_PART_START_COLOR, (ballColor * 0.55) + vector(0.25, 0.23, 0.20),
        PSYS_PART_END_COLOR, (ballColor * 0.30) + vector(0.35, 0.33, 0.30),
        PSYS_PART_START_ALPHA, 0.42,
        PSYS_PART_END_ALPHA, 0.0,
        PSYS_PART_START_SCALE, vector(ballScale * 0.45, ballScale * 0.45, 0.0),
        PSYS_PART_END_SCALE, vector(ballScale * 2.4, ballScale * 2.4, 0.0),
        PSYS_PART_MAX_AGE, 2.0,
        PSYS_SRC_MAX_AGE, 0.25,
        PSYS_SRC_BURST_RATE, 0.5,
        PSYS_SRC_BURST_PART_COUNT, 36,
        PSYS_SRC_BURST_RADIUS, ballScale * 0.4,
        PSYS_SRC_BURST_SPEED_MIN, 0.15,
        PSYS_SRC_BURST_SPEED_MAX, 0.65,
        PSYS_SRC_ACCEL, vector(0.0, 0.0, -0.12)
    }

    ll.ParticleSystem(particleParams)
    ll.Sleep(2)
    ll.Die()
end

function LLEvents.on_rez()
    popped = false
    ballColor = randomBrightColor()

    local alpha = randRange(MIN_ALPHA, MAX_ALPHA)
    local glow = randRange(MIN_GLOW, MAX_GLOW)
    local bounce = randRange(MIN_BOUNCE, MAX_BOUNCE)
    local shiny = SHINY_LEVELS[math.random(#SHINY_LEVELS)]

    ll.SetLinkPrimitiveParamsFast(LINK_SET, {
        PRIM_COLOR, ALL_SIDES, ballColor, alpha,
        PRIM_GLOW, ALL_SIDES, glow,
        PRIM_BUMP_SHINY, ALL_SIDES, shiny, PRIM_BUMP_NONE
    })

    ll.SetPhysicsMaterial(RESTITUTION, 1.0, bounce, 0.5, 1000.0)

    local isTemp = ll.GetPrimitiveParams({ PRIM_TEMP_ON_REZ })[1]
    if isTemp then
        LLTimers:once(randRange(MIN_LIFETIME, MAX_LIFETIME), puffAndDie)
    end
end

function LLEvents.touch_start()
    puffAndDie()
end
