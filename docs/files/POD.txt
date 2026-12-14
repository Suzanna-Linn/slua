
local TRAVEL_TIME = 20.0
local SIT_OFFSET = vector(0, 0, 1.15)
local STAND_ANIM = "waiting elevator"

local EXIT_FORWARD_X = 2.0
local EXIT_SPREAD_Y = 0.65

local COMM_CHANNEL = -984512

local isRezzedPod = false
local travelDeltaZ = 10.0
local rezzerKey = NULL_KEY
local listenHandle = nil

local isMoving = false
local targetPos = ZERO_VECTOR

local frameDuration = math.max(6 / 45, math.floor(TRAVEL_TIME * 45 + 0.5) / 45)

local function findAvatarLink(sitterKey)
    local count = ll.GetNumberOfPrims()
    for i = count, 1, -1 do
        if ll.GetLinkKey(i) == sitterKey then
            return i
        end
    end
    return nil
end

local function setupPod(startParam)
    isMoving = false
    targetPos = ZERO_VECTOR

    if listenHandle then
        ll.ListenRemove(listenHandle)
        listenHandle = nil
    end

    ll.SetLinkPrimitiveParamsFast(LINK_ROOT, {
        PRIM_PHYSICS_SHAPE_TYPE, PRIM_PHYSICS_SHAPE_CONVEX
    })

    if ll.GetObjectPrimCount(ll.GetKey()) > 1 then
        ll.SetLinkPrimitiveParamsFast(LINK_ALL_CHILDREN, {
            PRIM_PHYSICS_SHAPE_TYPE, PRIM_PHYSICS_SHAPE_NONE
        })
    end

    ll.SetLinkPrimitiveParamsFast(LINK_SET, {
        PRIM_CLICK_ACTION, CLICK_ACTION_SIT
    })

    ll.SitTarget(SIT_OFFSET, ZERO_ROTATION)

    if startParam == 0 then
        isRezzedPod = false
        rezzerKey = NULL_KEY
        travelDeltaZ = 10.0
        ll.SetSitText("Test Ride")
    else
        isRezzedPod = true
        travelDeltaZ = startParam / 100.0

        rezzerKey = ll.GetObjectDetails(ll.GetKey(), { OBJECT_REZZER_KEY })[1] or NULL_KEY

        if travelDeltaZ >= 0 then
            ll.SetSitText("Ride Up")
        else
            ll.SetSitText("Ride Down")
        end

        if rezzerKey.istruthy then
            listenHandle = ll.Listen(COMM_CHANNEL, "", rezzerKey, "reset_idle")
        end
    end
end

setupPod(ll.GetStartParameter())

function LLEvents.on_rez(startParam)
    setupPod(startParam)
end

function LLEvents.listen(channel, name, id, message)
    if isRezzedPod and not isMoving and id == rezzerKey and message == "reset_idle" then
        ll.Die()
    end
end

function LLEvents.changed(change)
    if not bit32.btest(change, CHANGED_LINK) then
        return
    end

    local sitter = ll.AvatarOnSitTarget()
    if sitter.istruthy and not isMoving then
        isMoving = true

        ll.SetLinkPrimitiveParamsFast(LINK_SET, {
            PRIM_CLICK_ACTION, CLICK_ACTION_TOUCH
        })

        ll.RequestPermissions(sitter, PERMISSION_TRIGGER_ANIMATION)

        if isRezzedPod and rezzerKey ~= NULL_KEY then
            ll.RegionSayTo(rezzerKey, COMM_CHANNEL, "departed")
        end

        local delta = vector(0, 0, travelDeltaZ)
        targetPos = ll.GetPos() + delta

        ll.SetKeyframedMotion(
            { delta, frameDuration },
            { KFM_DATA, KFM_TRANSLATION, KFM_MODE, KFM_FORWARD }
        )

        if isRezzedPod then
            LLTimers:once(TRAVEL_TIME + 6.0, function()
                ll.Die()
            end)
        end
    end
end

function LLEvents.run_time_permissions(perm)
    if bit32.btest(perm, PERMISSION_TRIGGER_ANIMATION) then
        ll.StopAnimation("sit")
        ll.StartAnimation(STAND_ANIM)
    end
end

function LLEvents.moving_end()
    if not isMoving then
        return
    end

    ll.SetKeyframedMotion({}, { KFM_COMMAND, KFM_CMD_STOP })
    ll.SetRegionPos(targetPos)

    LLTimers:once(0.15, function()
        local sitter = ll.AvatarOnSitTarget()
        if sitter.istruthy then
            local avatarLink = findAvatarLink(sitter)
            if avatarLink then
                local posList = ll.GetLinkPrimitiveParams(avatarLink, { PRIM_POS_LOCAL })
                local currentLocalPos = posList[1]
                if currentLocalPos then
                    local jitterY = (math.random() - 0.5) * 2.0 * EXIT_SPREAD_Y
                    local exitLocalPos = vector(
                        currentLocalPos.x + EXIT_FORWARD_X,
                        currentLocalPos.y + jitterY,
                        currentLocalPos.z
                    )
                    ll.SetLinkPrimitiveParamsFast(avatarLink, {
                        PRIM_POS_LOCAL, exitLocalPos
                    })
                end
            end

            LLTimers:once(0.25, function()
                local activeSitter = ll.AvatarOnSitTarget()
                if activeSitter.istruthy then
                    if ll.GetPermissionsKey() == activeSitter and
                      bit32.btest(ll.GetPermissions(), PERMISSION_TRIGGER_ANIMATION) then
                        ll.StopAnimation(STAND_ANIM)
                    end
                    ll.UnSit(activeSitter)
                end

                if isRezzedPod then
                    LLTimers:once(0.25, function()
                        ll.Die()
                    end)
                else
                    isMoving = false
                    ll.SetLinkPrimitiveParamsFast(LINK_SET, {
                        PRIM_CLICK_ACTION, CLICK_ACTION_SIT
                    })
                end
            end)
        else
            if isRezzedPod then
                ll.Die()
            else
                isMoving = false
                ll.SetLinkPrimitiveParamsFast(LINK_SET, {
                    PRIM_CLICK_ACTION, CLICK_ACTION_SIT
                })
            end
        end
    end)
end
