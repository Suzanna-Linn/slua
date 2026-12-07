
local yellow = vector(1, 1, 0)
local blue   = vector(0, 0, 1)
local red    = vector(1, 0, 0)
local white  = vector(1, 1, 1)
local black  = vector(0, 0, 0)

local START_COLOR = yellow
local END_COLOR   = blue
local TOTAL_STEPS = 100
local DURATION    = 10.0 -- Total transition time in seconds

local alpha = ll.GetAlpha(0)
local stepInterval = DURATION / TOTAL_STEPS

local function applyStep(step)
    local color = START_COLOR + ((END_COLOR - START_COLOR) / TOTAL_STEPS * step)
    ll.SetLinkPrimitiveParamsFast(LINK_THIS, {
        PRIM_COLOR, ALL_SIDES, color, alpha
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

function LLEvents.listen(channel, name, id, message)
    ll.ResetScript()
end

ll.Listen(1, "", ll.GetOwner(), "")
startTransition()
