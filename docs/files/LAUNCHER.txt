
local BALL_NAME = "Ball"
local REZ_OFFSET = 1.0
local MIN_ARC_HEIGHT = 4.0
local ARC_RATIO = 0.5

local MIN_BURST = 1
local MAX_BURST = 3
local COOLDOWN = 1.5

local FLASH_GLOW = 0.5
local IDLE_GLOW = 0.0
local FLASH_COLOR = vector(1.0, 0.85, 0.4)

local HIT_CHANCE = 0.50
local HIT_JITTER = 0.15
local MISS_MIN = 0.65
local MISS_MAX = 1.50
local ARC_VARIATION = 1.5

local lastTouch = -COOLDOWN

local function randRange(minVal, maxVal)
    return minVal + math.random() * (maxVal - minVal)
end

function LLEvents.touch_start(events)
    local now = ll.GetTime()
    if (now - lastTouch) < COOLDOWN then
        return
    end
    lastTouch = now

    if ll.GetInventoryType(BALL_NAME) ~= INVENTORY_OBJECT then
        print("Error: '" .. BALL_NAME .. "' missing in contents!")
        return
    end

    ll.SetLinkPrimitiveParamsFast(LINK_SET, {
        PRIM_GLOW, ALL_SIDES, FLASH_GLOW,
        PRIM_POINT_LIGHT, true, FLASH_COLOR, 1.0, 3.0, 0.75
    })

    for _, ev in events do
        local myPos = ll.GetPos()
        local targetPos = ev:getPos()
        local count = math.random(MIN_BURST, MAX_BURST)

        for i = 1, count do
            targetPos = ll.GetObjectDetails(ev:getKey(), { OBJECT_POS })[1] or targetPos

            local angle = math.random() * math.pi * 2
            local radius = 0.0
            local zOffset = 0.0

            if math.random() < HIT_CHANCE then
                radius = math.random() * HIT_JITTER
                zOffset = randRange(0.0, 0.5)
            else
                radius = randRange(MISS_MIN, MISS_MAX)
                zOffset = randRange(-0.2, 0.2)
            end

            local aimPos = targetPos + vector(
                math.cos(angle) * radius,
                math.sin(angle) * radius,
                zOffset
            )

            local fullDist = ll.VecDist(myPos, aimPos)
            local rezPos = ZERO_VECTOR
            if fullDist > (REZ_OFFSET + 0.5) then
                local dir = ll.VecNorm(aimPos - myPos)
                rezPos = myPos + (dir * REZ_OFFSET) + vector(0.0, 0.0, 0.5)
            else
                rezPos = myPos + vector(0.0, 0.0, 1.0)
            end

            local delta = aimPos - rezPos
            local dist = math.max(ll.VecMag(delta), 0.2)

            local baseHeight = math.max(MIN_ARC_HEIGHT, dist * ARC_RATIO)
            local arcHeight = math.max(1.5, baseHeight + randRange(-ARC_VARIATION, ARC_VARIATION))
            local peakZ = math.max(rezPos.z, aimPos.z) + arcHeight

            local hUp = peakZ - rezPos.z
            local hDown = peakZ - aimPos.z
            local flightTime = math.sqrt(hUp / 4.9) + math.sqrt(hDown / 4.9)

            local velocity = (delta / flightTime) + vector(0.0, 0.0, 4.9 * flightTime)

            ll.RezObjectWithParams(BALL_NAME, {
                REZ_FLAGS, bit32.bor(REZ_FLAG_PHYSICAL, REZ_FLAG_TEMP, REZ_FLAG_DIE_ON_NOENTRY),
                REZ_POS, rezPos, false, true,
                REZ_VEL, velocity, false, false
            })
        end
    end

    ll.Sleep(0.1)
    ll.SetLinkPrimitiveParamsFast(LINK_SET, {
        PRIM_GLOW, ALL_SIDES, IDLE_GLOW,
        PRIM_POINT_LIGHT, false, FLASH_COLOR, 1.0, 3.0, 0.75
    })
end
