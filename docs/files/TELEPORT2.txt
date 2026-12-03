
local FLOATING_TEXT_COLOR = vector(1, 1, 1)
local ANIMATION_TELEPORT = "waiting teleport"
local TELEPORT_OFFSET_RADIUS = 1.5 -- max horizontal offset in meters (0 to disable)
local CHECK_DIFFERENT_PARCEL_ONLY = false
local RESPECT_TP_ROUTING = true
local BLOCK_ON_ACCESS_RESTRICTIONS = false

local sitter = NULL_KEY
local menus = {}
local currentGroup = "MAIN"

-- menus
local MENU_CHANNEL = -1 - tonumber(tostring(ll.GetKey()):sub(-7), 16)
local MENU_BACK = "^ BACK ^"
local MENU_CLOSE = "< CLOSE >"
local MENU_LEFT = "<<<"
local MENU_RIGHT = ">>>"

local menuListener = nil
local menuUser = NULL_KEY
local menuName = ""
local menuPage = 0

-- notecard
local notecardName = ""
local notecardLine = 0
local requestLineId = NULL_KEY

local teleport

local function isAvatarWearingGroup(avatarId, groupId)
    if not groupId.istruthy then return false end
    for _, attId in ll.GetAttachedList(avatarId) do
        local attGroup = ll.GetObjectDetails(attId, { OBJECT_GROUP })[1]
        if attGroup == groupId then
            return true
        end
    end
    return false
end

local function checkDestination(originPos, targetPos, userId)
    local blockers = {}
    local warnings = {}

    -- 1. Region bounds
    if targetPos.x < 0 or targetPos.x >= 256 or targetPos.y < 0 or targetPos.y >= 256
        or targetPos.z < 0 or targetPos.z > 4096 then
        table.insert(blockers, "Destination is outside region bounds.")
        return false, blockers, warnings, targetPos
    end

    -- 2. Terrain & water check (note: ll.Ground / ll.Water take an offset from current pos)
    local offset = targetPos - originPos
    local groundZ = ll.Ground(offset)
    local waterZ = ll.Water(offset)

    if targetPos.z < groundZ - 0.05 then
        table.insert(blockers, "Destination is underground.")
    elseif waterZ > groundZ and targetPos.z < waterZ then
        table.insert(warnings, "Destination is underwater.")
    end

    -- 3. Origin vs Destination parcel info
    local originDetails = ll.GetParcelDetails(originPos, {
        PARCEL_DETAILS_ID,
        PARCEL_DETAILS_OWNER,
    })
    local originParcelId = originDetails[1]
    local originParcelOwner = originDetails[2]

    local destDetails = ll.GetParcelDetails(targetPos, {
        PARCEL_DETAILS_ID,
        PARCEL_DETAILS_NAME,
        PARCEL_DETAILS_OWNER,
        PARCEL_DETAILS_GROUP,
        PARCEL_DETAILS_FLAGS,
        PARCEL_DETAILS_PRIM_CAPACITY,
        PARCEL_DETAILS_PRIM_USED,
        PARCEL_DETAILS_TP_ROUTING,
        PARCEL_DETAILS_LANDING_POINT,
    })

    local parcelId        = destDetails[1]
    local parcelName      = destDetails[2]
    local parcelOwner     = destDetails[3]
    local parcelGroup     = destDetails[4]
    local flags           = destDetails[5]
    local primCapacity    = destDetails[6]
    local primUsed        = destDetails[7]
    local tpRouting       = destDetails[8]
    local landingPoint    = destDetails[9]

    local isDifferentParcel = (parcelId ~= originParcelId)
    if CHECK_DIFFERENT_PARCEL_ONLY and not isDifferentParcel then
        return #blockers == 0, blockers, warnings, targetPos
    end

    local myOwner = ll.GetOwner()
    local objDetails = ll.GetObjectDetails(ll.GetKey(), { OBJECT_GROUP, OBJECT_PRIM_EQUIVALENCE })
    local myGroup = objDetails[1]
    local myLandImpact = math.max(1, objDetails[2] or 1)

    local isParcelOwner = (parcelOwner == myOwner)
    local isSameObjectGroup = (parcelGroup.istruthy and myGroup == parcelGroup)

    -- 4. Object Entry check (prevents ll.SetRegionPos from failing)
    if not isParcelOwner then
        local allEntry = bit32.btest(flags, PARCEL_FLAG_ALLOW_ALL_OBJECT_ENTRY)
        local groupEntry = bit32.btest(flags, PARCEL_FLAG_ALLOW_GROUP_OBJECT_ENTRY) and isSameObjectGroup
        if not allEntry and not groupEntry then
            table.insert(blockers, "Parcel '" .. parcelName .. "' does not allow outside objects to enter.")
        end
    end

    -- 5. No-Script check (prevents the teleporter from freezing & getting stranded!)
    if not isParcelOwner and targetPos.z < (groundZ + 50.0) then
        local allScripts = bit32.btest(flags, PARCEL_FLAG_ALLOW_SCRIPTS)
        local groupScripts = bit32.btest(flags, PARCEL_FLAG_ALLOW_GROUP_SCRIPTS) and isSameObjectGroup
        if not allScripts and not groupScripts then
            table.insert(blockers, "Parcel '" .. parcelName .. "' disables scripts below 50m above ground.")
        end
    end

    -- 6. Prim Capacity check (only applies when entering a parcel with a different owner)
    if parcelOwner ~= originParcelOwner then
        if (primCapacity - primUsed) < myLandImpact then
            table.insert(blockers, "Parcel '" .. parcelName .. "' does not have enough free Land Impact.")
        end
    end

    -- 7. Teleport Routing (optional respect for parcel TP settings)
    if RESPECT_TP_ROUTING and isDifferentParcel and userId ~= parcelOwner and landingPoint ~= ZERO_VECTOR then
        if tpRouting == TP_ROUTING_BLOCKED then
            table.insert(blockers, "Parcel '" .. parcelName .. "' blocks direct teleports.")
        elseif tpRouting == TP_ROUTING_LANDINGP and landingPoint ~= ZERO_VECTOR then
            targetPos = landingPoint
            table.insert(warnings, "Redirected to parcel landing point.")
        end
    end

    -- 8. User Access / Ban List checks (cannot read lists directly in LSL/SLua)
    if userId ~= parcelOwner and targetPos.z < (groundZ + 50.0) then
        local usesGroup = bit32.btest(flags, PARCEL_FLAG_USE_ACCESS_GROUP)
        local usesAccessList = bit32.btest(flags, PARCEL_FLAG_USE_ACCESS_LIST)
        local usesPassList = bit32.btest(flags, PARCEL_FLAG_USE_LAND_PASS_LIST)

        if usesGroup or usesAccessList or usesPassList then
            local verifiedGroup = usesGroup and isAvatarWearingGroup(userId, parcelGroup)
            if not verifiedGroup then
                local msg = "Parcel '" .. parcelName .. "' restricts public access (group/whitelist/pass)."
                if BLOCK_ON_ACCESS_RESTRICTIONS then
                    table.insert(blockers, msg)
                else
                    table.insert(warnings, msg)
                end
            end
        end
    end

    if userId ~= parcelOwner and bit32.btest(flags, PARCEL_FLAG_USE_BAN_LIST) then
        -- Note: also true if parcel only restricts by payment info, so keep as info/warning
        table.insert(warnings, "Parcel '" .. parcelName .. "' has a ban list or payment-info restriction.")
    end

    -- 9. Environmental / safety warnings
    if bit32.btest(flags, PARCEL_FLAG_ALLOW_DAMAGE) then
        table.insert(warnings, "Destination parcel has damage (combat) enabled.")
    end
    if not bit32.btest(flags, PARCEL_FLAG_ALLOW_FLY) and targetPos.z > (groundZ + 5.0) then
        table.insert(warnings, "Destination is in the air on a no-fly parcel.")
    end

    return #blockers == 0, blockers, warnings, targetPos
end

--menus
local function orderButtons(buttons)
    local order = {}
    for _, i in { 2, 1, 0, 5, 4, 3, 8, 7, 6, 11, 10, 9 } do
        if #buttons > i then
            table.insert(order, buttons[#buttons - i])
        end
    end
    return order
end

local closeListener

local function stopListener()
    LLTimers:off(closeListener)
    if menuListener then
        ll.ListenRemove(menuListener)
        menuListener = nil
    end
end

function closeListener()
    stopListener()
    if sitter.istruthy then
        ll.UnSit(sitter)
    end
    menuUser = NULL_KEY
    menuName = ""
    menuPage = 0
    ll.SetText("touch to teleport", FLOATING_TEXT_COLOR, 1)
end

local function openListener()
    stopListener()
    ll.SetText("choose a destination", FLOATING_TEXT_COLOR, 1)
    menuListener = ll.Listen(MENU_CHANNEL, "", sitter, "")
    LLTimers:once(60, closeListener)
end

local function pageMenu(menuOptions, menuPage)
    local options = {}

    local function format(options)
        local opc = #options % 3
        if opc > 0 then
            for i = 1, 3 - opc do
                table.insert(options, " ")
            end
        end
        return options
    end

    local back = ""
    local numOptions = #menuOptions
    if numOptions > 12 then
        back = " "
        if menuOptions[numOptions] == MENU_BACK then
            back = MENU_BACK
            numOptions -= 1
        elseif menuOptions[numOptions] == MENU_CLOSE then
            back = MENU_CLOSE
            numOptions -= 1
        end
        if menuPage == 1 then
            table.move(menuOptions, 1, 9, 1, options)
            table.extend(options, {" ", back, MENU_RIGHT})
        else
            if numOptions > (menuPage * 9) then
                table.move(menuOptions, (menuPage - 1) * 9 + 1, menuPage * 9, 1, options)
                table.extend(options, {MENU_LEFT, back, MENU_RIGHT})
            else
                table.move(menuOptions, (menuPage - 1) * 9 + 1, numOptions, 1, options)
                format(options)
                table.extend(options, {MENU_LEFT, back, " "})
            end
        end
    else
        options = menuOptions
        format(options)
    end
    return options
end

local function openMenu(menu, page, userId)
    local message = if menu == "MAIN" then "Teleport options" else "Destinations: " .. menu
    local buttons = table.clone(menus[menu].buttons)
    table.insert(buttons, if menu == "MAIN" then MENU_CLOSE else MENU_BACK)
    if not menuListener then
        openListener()
    end
    menuUser = userId
    menuName = menu
    menuPage = page
    if #buttons > 0 then
        ll.Dialog(userId, message, orderButtons(pageMenu(buttons, page)), MENU_CHANNEL)
    else
        ll.TextBox(userId, message, MENU_CHANNEL)
    end
end

local function menuActions(menuOption, userId)
    local newMenu = ""
    if menuUser == NULL_KEY then
        openMenu("MAIN", 1, userId)
    else
        if menuOption == MENU_LEFT or menuOption == MENU_RIGHT then
            if menuOption == MENU_LEFT then
                menuPage -= 1
            else
                menuPage += 1
            end
            openMenu(menuName, menuPage, userId)
        else
            newMenu = menuName
            if menuOption == MENU_CLOSE then
                closeListener()
                newMenu = ""
            elseif menuOption == MENU_BACK then
                newMenu = "MAIN"
            elseif menus[menuOption] then
                newMenu = menuOption
            elseif menus[menuName] and menus[menuName].destinations[menuOption] then
                teleport(menuName,menuOption)
                newMenu = ""
            end
            if newMenu ~= "" then
                if newMenu == menuName then
                    openMenu(newMenu, menuPage, userId)
                else
                    openMenu(newMenu, 1, userId)
                end
            else
                menuUser = NULL_KEY
            end
        end
    end
end

local function readNotecard()
    menus = { MAIN = { buttons = {}, destinations = {} } }
    currentGroup = "MAIN"
    notecardName = ll.GetInventoryName(INVENTORY_NOTECARD, 1)
    if notecardName ~= "" then
        notecardLine = 1
        requestLineId = ll.GetNotecardLine(notecardName, notecardLine)
    end
end

local function addDestination(line)
    line = ll.StringTrim(line, STRING_TRIM)
    if line == "" or line:sub(1, 1) == "#" then
        return
    end

    local groupName = line:match("^%[(.-)%]$")
    if groupName then
        currentGroup = ll.StringTrim(groupName, STRING_TRIM):sub(1, 24)
    else
        local name, location = line:match("^(.-)%s*-%s*(<.+>)$")
        if name and location then
            name = ll.StringTrim(name, STRING_TRIM):sub(1, 24)
            local pos = tovector(location)
            if pos then
                if not menus[currentGroup] then
                    menus[currentGroup] = { buttons = {}, destinations = {} }
                    table.insert(menus.MAIN.buttons, currentGroup)
                end
                if not menus[currentGroup].destinations[name] then
                    table.insert(menus[currentGroup].buttons, name)
                end
                menus[currentGroup].destinations[name] = pos
            end
        end
    end
end

local function getRandomPosInParcel(destPos, radius)
    if radius <= 0 then
        return destPos
    end

    if destPos.x < 0 or destPos.x >= 256 or destPos.y < 0 or destPos.y >= 256 then
        return destPos
    end

    local destParcelId = ll.GetParcelDetails(destPos, { PARCEL_DETAILS_ID })[1]
    if not destParcelId then
        return destPos
    end

    local angle = math.random() * 2 * math.pi
    local distance = math.sqrt(math.random()) * math.min(radius, 1.99)
    local dx = math.cos(angle) * distance
    local dy = math.sin(angle) * distance

    for _, sign in { { 1, 1 }, { -1, 1 }, { 1, -1 }, { -1, -1 } } do
        local candidate = vector(
            math.clamp(destPos.x + dx * sign[1], 0.5, 255.5),
            math.clamp(destPos.y + dy * sign[2], 0.5, 255.5),
            destPos.z
        )
        if ll.GetParcelDetails(candidate, { PARCEL_DETAILS_ID })[1] == destParcelId then
            return candidate
        end
    end

    return destPos
end

function teleport(menu, name)
    local tpOrigin = ll.GetPos()
    local tpDestination = menus[menu] and menus[menu].destinations[name]

    if tpDestination then
        local targetPos = getRandomPosInParcel(tpDestination, TELEPORT_OFFSET_RADIUS)
        local ok, blockers, warnings, finalPos = checkDestination(tpOrigin, targetPos, sitter)

        for _, warn in warnings do
            ll.RegionSayTo(sitter, 0, "[Teleport Notice] " .. warn)
        end

        if not ok then
            for _, err in blockers do
                ll.RegionSayTo(sitter, 0, "[Teleport Blocked] " .. err)
            end
            ll.UnSit(sitter)
            ll.SetText("touch to teleport", FLOATING_TEXT_COLOR, 1)
            closeListener()
            return
        end

        if ll.SetRegionPos(finalPos) then
            ll.UnSit(sitter)
            ll.SetRegionPos(tpOrigin)
        else
            ll.RegionSayTo(sitter, 0, "[Teleport Failed] Could not move to destination (parcel or region restriction).")
            ll.UnSit(sitter)
        end
    end

    ll.SetText("touch to teleport", FLOATING_TEXT_COLOR, 1)
    closeListener()
end

function LLEvents.changed(change)
    if bit32.btest(change, CHANGED_INVENTORY) then
        readNotecard()
    end
    if bit32.btest(change, CHANGED_LINK) then
        sitter = ll.AvatarOnSitTarget()
        if sitter.istruthy then
            ll.RequestPermissions(sitter, PERMISSION_TRIGGER_ANIMATION)
        else
            closeListener()
        end
    end
end

function LLEvents.listen(channel, name, id, message)
    if channel == MENU_CHANNEL then
        menuActions(message, id)
    end
end

function LLEvents.dataserver(request, data)
    if request == requestLineId then
        repeat
            if data ~= EOF then
                addDestination(data)
                notecardLine += 1
                data = ll.GetNotecardLineSync(notecardName, notecardLine)
                if data == NAK then
                    requestLineId = ll.GetNotecardLine(notecardName, notecardLine)
                end
            end
        until not (data ~= EOF and data ~= NAK)
    end
end

function LLEvents.run_time_permissions(perm)
    if bit32.btest(perm, PERMISSION_TRIGGER_ANIMATION) then
        ll.StopAnimation("sit")
        if ANIMATION_TELEPORT and ll.GetInventoryType(ANIMATION_TELEPORT) == INVENTORY_ANIMATION then
            ll.StartAnimation(ANIMATION_TELEPORT)
        end
        openMenu("MAIN", 1, sitter)
    end
end

function LLEvents.touch_start(events)
    if sitter.istruthy and events[1]:getKey() == sitter then
        openMenu(if menuName ~= "" then menuName else "MAIN", math.max(1, menuPage), sitter)
    end
end

function LLEvents.on_rez(_startParam)
    ll.ResetScript()
end

ll.SitTarget(vector(0, 0, 0.01), ZERO_ROTATION)
ll.SetSitText("Teleport")
ll.SetClickAction(CLICK_ACTION_SIT)
ll.SetText("touch to teleport", FLOATING_TEXT_COLOR, 1)
readNotecard()
