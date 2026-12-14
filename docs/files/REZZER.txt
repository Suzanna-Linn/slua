
local ELEVATOR_NAME = "Object Elevator"
local DIRECTION = 1
local TRAVEL_HEIGHT = 100.0
local REZ_OFFSET = vector(0, 0, 0.15)

local RE_REZ_DELAY = 2.0
local WATCHDOG_INTERVAL = 10.0
local COMM_CHANNEL = -984512

local waitingPodKey = NULL_KEY
local pendingRezAt = nil
local lastRezAttemptAt = 0.0
local nextWatchdogAt = 0.0

local function spawnPod()
    if ll.GetInventoryType(ELEVATOR_NAME) ~= INVENTORY_OBJECT then
        ll.OwnerSay("Missing elevator object in inventory: " .. ELEVATOR_NAME)
        return
    end

    local rezPos = ll.GetPos() + (REZ_OFFSET * ll.GetRot())
    local startParam = math.floor(math.abs(TRAVEL_HEIGHT) * 100 + 0.5) * DIRECTION
    if startParam == 0 then
        startParam = DIRECTION * 1000
    end

    lastRezAttemptAt = ll.GetTime()
    ll.RezAtRoot(ELEVATOR_NAME, rezPos, ZERO_VECTOR, ll.GetRot(), startParam)
end

ll.Listen(COMM_CHANNEL, "", NULL_KEY, "departed")

function LLEvents.object_rez(id)
    waitingPodKey = id
end

function LLEvents.listen(channel, name, id, message)
    if message == "departed" and id == waitingPodKey then
        waitingPodKey = NULL_KEY
        pendingRezAt = ll.GetTime() + RE_REZ_DELAY
    end
end

ll.RegionSay(COMM_CHANNEL, "reset_idle")
pendingRezAt = ll.GetTime() + 0.5
nextWatchdogAt = ll.GetTime() + WATCHDOG_INTERVAL

LLTimers:every(1.0, function()
    local now = ll.GetTime()

    if pendingRezAt ~= nil then
        if now >= pendingRezAt then
            pendingRezAt = nil
            spawnPod()
            nextWatchdogAt = now + WATCHDOG_INTERVAL
        end
        return
    end

    if now >= nextWatchdogAt then
        nextWatchdogAt = now + WATCHDOG_INTERVAL

        if (now - lastRezAttemptAt) < 5.0 then
            return
        end

        local podExists = waitingPodKey.istruthy and #ll.GetObjectDetails(waitingPodKey, { OBJECT_POS }) > 0

        if not podExists then
            waitingPodKey = NULL_KEY
            spawnPod()
        end
    end
end)
