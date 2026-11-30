
local FLOATING_TEXT_COLOR = vector(1, 1, 1)
local ANIMATION_TELEPORT = "waiting teleport"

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

local function closeListener()
    LLTimers:off(closeListener)
    if menuListener then
        ll.ListenRemove(menuListener)
        menuListener = nil
    end
    menuUser = NULL_KEY
    ll.SetText("touch to teleport", FLOATING_TEXT_COLOR, 1)
end

local function openListener()
    closeListener()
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
                if sitter then
                    ll.UnSit(sitter)
                end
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

function teleport(menu, name)
    local tpOrigin = ll.GetPos()
    local tpDestination = menus[menu] and menus[menu].destinations[name]
    if tpDestination then
        ll.SetRegionPos(tpDestination)
        ll.UnSit(sitter)
        ll.SetRegionPos(tpOrigin)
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

ll.SitTarget(vector(0, 0, 0.01), ZERO_ROTATION)
ll.SetSitText("Teleport")
ll.SetClickAction(CLICK_ACTION_SIT)
ll.SetText("touch to teleport", FLOATING_TEXT_COLOR, 1)
readNotecard()
