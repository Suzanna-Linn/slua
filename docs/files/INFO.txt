
local SECONDS_SCAN = 10
local SECONDS_AFTER_LEAVING = 300

local TYPES = { rezzday = 1, friend = 2, group = 3, bot = 4, others = 5, gone = 6, reserved = 7 }

local TYPE_COLORS = {
    [TYPES.rezzday]  = vector(1.00, 0.78, 0.22), -- Warm Gold       (#FFC738)
    [TYPES.friend]   = vector(0.30, 0.95, 0.52), -- Bright Mint     (#4DF285)
    [TYPES.group]    = vector(0.35, 0.82, 1.00), -- Sky Cyan        (#59D1FF)
    [TYPES.bot]      = vector(0.82, 0.55, 1.00), -- Bright Lavender (#D18CFF)
    [TYPES.others]   = vector(0.94, 0.95, 0.97), -- Crisp Off-White (#F0F2F7)
    [TYPES.gone]     = vector(0.58, 0.62, 0.68), -- Cool Slate Gray (#949EAD)
    [TYPES.reserved] = vector(1, 1, 1)
}

local DISPLAY_PRIM = 1
local SCROLL_BAR_PRIM = 3
local PICTURE_PRIM = 4
local MENU_PRIM = 5
local VALUE_PRIM = 6
local TEXT_PRIMS = { 7, 8, 9, 10, 11, 12, 13 }

local MENU_GRID = {
    { "distance",   "language"    },
    { "groupTag",   "gender"      },
    { "complexity", "arrivedTime" },
    { "dateBorn",   "type"        },
}

local SCROLL_BAR_TEXTURE = ll.GetLinkPrimitiveParams(SCROLL_BAR_PRIM, { PRIM_TEXTURE, 0 })[1]

local THUMB_BOT = 0.468
local THUMB_TOP = 0.532
local THUMB_HEIGHT = THUMB_TOP - THUMB_BOT
local THUMB_CENTER = (THUMB_BOT + THUMB_TOP) * 0.5

local DISPLAY_LINES = 20
local DISPLAY_BOT = 1.2
local DISPLAY_TOP = 1.2
local MAX_BYTES = 254

local info = {}
local value = "distance"  -- distance, language, groupTag, gender, complexity, arrivedTime, dateBorn, type
local descending = nil
local scrollOffset = 0
local displayedIds = {}

local dataRequests = {}
local requestIds = {}
local totalRequests = 0

local picRequestId = nil
local picRequestTarget = nil

local function getSltDate()
    local sltOffset = ll.GetWallclock() - ll.GetGMTclock()
    if sltOffset > 0 then
        sltOffset -= 86400
    end
    sltOffset = math.round(sltOffset / 3600) * 3600
    return os.date("!%Y-%m-%d", os.time() + sltOffset)
end

local MONTHS = {"Jan", "Feb", "Mar", "Apr", "May", "Jun", "Jul", "Aug", "Sep", "Oct", "Nov", "Dec"}

local date = getSltDate()
local monthDay = date:sub(6)
local time = os.time()

local function truncateBytes(str, maxBytes)
    if #str <= maxBytes then return str end
    local nextCharStart = utf8.offset(str, 0, maxBytes + 1)
    return if nextCharStart then string.sub(str, 1, nextCharStart - 1) else ""
end

local FORMAT_VALUES = {
    distance = function(val)
        val = tonumber(val) or 9999
        return string.format("%.2f", val)
    end,
    language = function(val)
        return val .. " "
    end,
    groupTag = function(val)
        return truncateBytes(val .. " ", 11)
    end,
    gender = function(val)
        val = tonumber(val) or 0.5
        return if val == 0 then "F"
               elseif val == 1 then "M"
               else string.format("%.2f", val)
    end,
    complexity = function(val)
        val = tonumber(val) or 0
        return if val < 0 then "0" else tostring(val)
    end,
    arrivedTime = function(val)
        val = tonumber(val) or time
        local sec = time - val
            local h, m, s = sec // 3600, sec // 60 % 60, sec % 60
            return if h > 0 then `{h}h {m}m {s}s`
                   elseif m > 0 then `{m}m {s}s`
                   else `{s}s`
    end,
    dateBorn = function(val)
        local y, m, d = val:match("(%d+)-(%d+)-(%d+)")
        return if d then `{d}-{MONTHS[tonumber(m)]}-{y}` else " "
    end,
    type = function(val)
        val = tonumber(val) or 0
        return ({ "rezzday", "friend", "group", "bot" })[val] or " "
    end
}

local function formatNames(list)
    local budget = MAX_BYTES - (40 - #list)
    local cap = budget

    for i = #list, 1, -1 do
        local len = #info[list[i]].formatName
        local share = math.floor(budget / i)
        if len <= share then
            budget -= len
        else
            cap = share
            break
        end
    end

    for _, id in list do
        if #info[id].formatName > cap then
            info[id].formatName = truncateBytes(info[id].formatName, cap)
        end
    end
end

local function splitLists(list)
    local list1, list2 = {}, {}
    local bytes1, bytes2 = 0, 0

    for _, id in list do
        local len = #info[id].formatName
        if bytes1 <= bytes2 then
            table.insert(list1, id)
            bytes1 += len
        else
            table.insert(list2, id)
            bytes2 += len
        end
    end

    return list1, list2
end

local function makeLists(selected)
    local lists = {}
    local lengths = {}
    local splitList = nil

    for _, id in selected do
        local inf = info[id]
        if not lists[inf.type] then
            lists[inf.type] = {}
            lengths[inf.type] = 0
        end
        table.insert(lists[inf.type], id)
        inf.formatName = if inf.name ~="" then ll.GetSubString(inf.name, 1, 20) else " "
        lengths[inf.type] += #inf.formatName
    end

    for type in lists do
        table.sort(lists[type], function(a, b)
            return #info[a].formatName > #info[b].formatName
        end)
    end

    local splitting, maxSplitLen = nil, 0
    for type, len in lengths do
        if len > MAX_BYTES - (40 - #lists[type]) and len > maxSplitLen then
            splitting, maxSplitLen = type, len
        end
    end

    if splitting then
        lists[splitting], lists[TYPES.reserved] = splitLists(lists[splitting])
        splitList = {}
        for _, id in lists[TYPES.reserved] do
            splitList[id] = true
        end
        TYPE_COLORS[TYPES.reserved] = TYPE_COLORS[splitting]
    end

    for _, list in lists do
        formatNames(list)
    end

    return splitList
end

local function sortInfo()
    local infoSorted = {}

    for k in info do
        table.insert(infoSorted, k)
    end

    table.sort(infoSorted, function(a, b)
        local aVal = info[a][value]
        local bVal = info[b][value]
        if aVal ~= bVal then
              if aVal == nil then return false end
              if bVal == nil then return true end
                return if not descending then aVal < bVal else aVal > bVal
        else
              return if not descending then info[a].name < info[b].name else info[a].name > info[b].name
        end
    end)

    return infoSorted
end

local function display()
    local texts = {}
    for _, typ in TYPES do texts[typ] = {} end
    local textValues = {}

    local sorted = sortInfo()
    local totalPeople = #sorted
    local maxScroll = math.max(0, totalPeople - DISPLAY_LINES)
    scrollOffset = math.clamp(scrollOffset, 0, maxScroll)

    displayedIds = table.move(sorted, scrollOffset + 1, math.min(totalPeople, scrollOffset + DISPLAY_LINES), 1, {})

    local splitList = makeLists(displayedIds)

    for _, id in displayedIds do
        local inf = info[id]
        local type = if splitList and splitList[id] then TYPES.reserved else inf.type
        for typ, text in texts do
            if typ == type then
                table.insert(text, inf.formatName)
            else
                table.insert(text, " ")
            end
        end
        local val = FORMAT_VALUES[value](inf[value] or "")
        table.insert(textValues, val)
    end

    for i = #displayedIds + 1, DISPLAY_LINES do
        for typ, text in texts do
            table.insert(text, " ")
        end
        table.insert(textValues, " ")
    end

    local params = {}
    for typ, text in texts do
        local linkNum = TEXT_PRIMS[typ]
        local floatingText = table.concat(text, "\n")
        local textColor = TYPE_COLORS[typ]
        table.append(params, PRIM_LINK_TARGET, linkNum, PRIM_TEXT, floatingText, textColor, 1)
    end
    local linkNum = VALUE_PRIM
    local floatingText = table.concat(textValues, "\n")
    local textColor = TYPE_COLORS[TYPES.others]
    table.append(params, PRIM_LINK_TARGET, linkNum, PRIM_TEXT, floatingText, textColor, 1)

    local ry, oy
    if totalPeople <= DISPLAY_LINES then
        ry = THUMB_HEIGHT * 0.5
        oy = THUMB_CENTER - 0.5
    else
        local thumbFrac = math.max(THUMB_HEIGHT / 0.95, DISPLAY_LINES / totalPeople)
        ry = THUMB_HEIGHT / thumbFrac
        local scrollFrac = scrollOffset / maxScroll
        local faceCenter = (1 - thumbFrac * 0.5) - scrollFrac * (1 - thumbFrac)
        oy = THUMB_CENTER - 0.5 - (faceCenter - 0.5) * ry
    end
    table.append(params, PRIM_LINK_TARGET, SCROLL_BAR_PRIM, PRIM_TEXTURE, ALL_SIDES,
        SCROLL_BAR_TEXTURE, vector(1, ry, 0), vector(0, oy, 0), 0)

    ll.SetLinkPrimitiveParamsFast(LINK_THIS, params)
end
        
local function sendRequests()
    while #dataRequests > 0 do
        local personId = table.remove(dataRequests, 1)
        requestIds[ll.RequestAgentData(personId, DATA_BORN)] = personId
        totalRequests += 1
        if totalRequests > 19 then
            break
        end
    end
end

local function scanPeople()
    date = getSltDate()
    monthDay = date:sub(6)
    time = os.time()

    local myPos = ll.GetPos()
    local people = ll.GetAgentList(AGENT_LIST_REGION , {})
    local peopleIn = {}

    for _, personId in people do
        if not info[personId] then
            local isBot = bit32.btest(ll.GetAgentInfo(personId), AGENT_AUTOMATED)
            table.insert(dataRequests, personId)
            info[personId] = { arrivedTime = time, isBot = isBot }
        end
        local inf = info[personId]
        local position
        inf.name = ll.GetDisplayName(personId)
        position, inf.gender, inf.groupTag, inf.complexity = unpack(ll.GetObjectDetails(
            personId, { OBJECT_POS, OBJECT_BODY_SHAPE_TYPE, OBJECT_GROUP_TAG, OBJECT_RENDER_WEIGHT }))
        inf.language = ll.GetAgentLanguage(personId)
        inf.isFriend = ll.IsFriend(personId)
        inf.distance = if position then ll.VecDist(myPos, position) else nil
        inf.goneTime = nil
        inf.type = if inf.dateBorn and inf.dateBorn:sub(6) == monthDay then TYPES.rezzday
                   elseif inf.isFriend then TYPES.friend
                   elseif ll.SameGroup(personId) then TYPES.group
                   elseif inf.isBot then TYPES.bot
                   else TYPES.others
        info[personId] = inf    
        peopleIn[personId] = true
    end

    for personId in info do
        if not peopleIn[personId] then
            local goneTime = info[personId].goneTime
            if not goneTime then
                info[personId].goneTime = time
                info[personId].type = TYPES.gone
            elseif time - goneTime > SECONDS_AFTER_LEAVING then
                info[personId] = nil
            end
        end
    end

    display()
    sendRequests()
end

local function setPicture(id)
    local params = {}
    if id then
        local inf = info[id]
        table.append(params, PRIM_TEXTURE, ALL_SIDES, inf.profilePic, vector(1, 1, 0), vector(0, 0, 0), 0)
        table.append(params, PRIM_TEXT, inf.name .. "\n \n \n \n \n \n \n \n ", TYPE_COLORS[inf.type], 1)
        print(`secondlife:///app/agent/{id}/about`)
    else
        table.append(params, PRIM_TEXTURE, ALL_SIDES, TEXTURE_BLANK, vector(1, 1, 0), vector(0, 0, 0), 0)
        table.append(params, PRIM_TEXT, "", vector(0, 0, 0), 0)
    end
    ll.SetLinkPrimitiveParamsFast(PICTURE_PRIM, params)
end

local function showPerson(id)
    if info[id] and info[id].profilePic then
        picRequestId = nil
        picRequestTarget = nil
        setPicture(id)
        return
    end

    setPicture()
    picRequestId = ll.HTTPRequest(
        `https://world.secondlife.com/resident/{id}`,
        { HTTP_METHOD, "GET", HTTP_BODY_MAXLENGTH, 4096 },
        ""
    )
    picRequestTarget = id
end

local function handleScrollTouch(st)
    local totalPeople = 0
    for _ in info do
        totalPeople += 1
    end

    local maxScroll = math.max(0, totalPeople - DISPLAY_LINES)
    if maxScroll == 0 then
        return
    end

    local thumbFrac = math.max(THUMB_HEIGHT / 0.95, DISPLAY_LINES / totalPeople)
    local scrollFrac = math.clamp((1 - thumbFrac * 0.5 - st.y) / (1 - thumbFrac), 0, 1)
    local newOffset = math.round(scrollFrac * maxScroll)

    if newOffset ~= scrollOffset then
        scrollOffset = newOffset
        time = os.time()
        display()
    end
end

function LLEvents.dataserver(queryId, data)
    local personId = requestIds[queryId]
    if personId then
        requestIds[queryId] = nil
        totalRequests -= 1
        if info[personId] then
            info[personId].dateBorn = data
            if not info[personId].goneTime and data:sub(6) == monthDay then
                info[personId].type = TYPES.rezzday
            end
        end
        if totalRequests == 0 then
            time = os.time()
            display()
        elseif totalRequests < 11 and #dataRequests > 0 then
            sendRequests()
        end
    end
end

function LLEvents.touch_start(events)
    local ev = events[1]
    local link = ev:getLinkNumber()
    local st = ev:getTouchST()
    if st == TOUCH_INVALID_TEXCOORD or st.x < 0 or st.y < 0 then
        return
    end

    if link == MENU_PRIM then
        local col = if st.x < 0.5 then 1 else 2
        local row = math.clamp(5 - math.floor(st.y * 5), 1, 5)
        if row < 5 then
            value = MENU_GRID[row][col]
        else
            descending = (col == 2)
        end
        scrollOffset = 0
        scanPeople()

    elseif link == SCROLL_BAR_PRIM then
        handleScrollTouch(st)

    elseif link == DISPLAY_PRIM then
        local totalUnits = DISPLAY_TOP + DISPLAY_LINES + DISPLAY_BOT
        local line = math.floor((1 - st.y) * totalUnits - DISPLAY_TOP) + 1
        if line >= 1 and line <= #displayedIds then
            showPerson(displayedIds[line])
        end
    end
end

function LLEvents.touch(events)
    local ev = events[1]
    if ev:getLinkNumber() == SCROLL_BAR_PRIM then
        local st = ev:getTouchST()
        if st == TOUCH_INVALID_TEXCOORD or st.x < 0 or st.y < 0 then
            return
        end
        handleScrollTouch(st)
    end
end

function LLEvents.http_response(reqId, status, metadata, body)
    if reqId ~= picRequestId then
        return
    end

    local targetId = picRequestTarget
    picRequestId = nil
    picRequestTarget = nil

    local texture = TEXTURE_BLANK
    if status == 200 and body then
        local imageId = body:match('<meta%s+name="imageid"%s+content="([%x%-]+)"')
            or body:match('secondlife%.com/app/image/([%x%-]+)')

        if imageId and #imageId == 36 and imageId ~= tostring(NULL_KEY) then
            texture = imageId
        end
    end

    if (status == 200 or status == 404) and targetId and info[targetId] then
        info[targetId].profilePic = texture
        setPicture(targetId)
    end
end

function LLEvents.on_rez()
    info = {}
    dataRequests = {}
    requestIds = {}
    totalRequests = 0
    picRequestId = nil
    picRequestTarget = nil

    setPicture()
    scanPeople()
end

setPicture()
LLTimers:every(SECONDS_SCAN, scanPeople)()
