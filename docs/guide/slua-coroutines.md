---
layout: default
title: Coroutines
---

## Coroutines

A coroutine is a special kind of function that can pause in the middle of its work and resume later, without starting over.
- Pausing a coroutine is like pausing a video. It stops exactly where it is and stays frozen in time. If in the video someone is mid-jump, they’ll stay in the air until we resume the video.
- It’s the same with coroutines, no matter if they are inside several nested loops or doing some long calculations. When paused, the coroutine stays frozen in time exactly where it left off, and it will continue from that exact point when resumed.

This is not multitasking. Only one coroutine, or the main routine, can be run at a time.
- When the main routine starts or resumes a coroutine, the coroutine runs and the main routine pauses. When the coroutine pauses, the main routine resumes from where it was.

It's like having a talking stick. The routine holding the talking stick is the one that runs. All others are paused.
- When this routine passes the talking stick, it stops running, and the coroutine that receives the talking stick runs, until the coroutine passes the talking stick back.

### Coroutines with long processes

There are two main situations where coroutines are useful. One of them has, in most cases, a better solution in SL, the other is really useful.

We will start with the less useful one, because it's easier to explain. As we look at the example, you will see that there is a better way to do it in SL.

<pre class="language-slua line-numbers"><code class="language-slua">-- Long Process v1
local function longProcess()
    for i = 1, 25 do
        for j = 1, 25 do
            ll.SetText(tostring(i .. " " .. j), vector(1, 1, 1), 1)
        end
    end
    ll.SetText("", vector(0, 0, 0), 0)
end

function LLEvents.touch_start(events)
    for _, ev in events do
        local toucher = ev:getKey()
        ll.RegionSayTo(toucher, 0, "Hello " .. ll.GetDisplayName(toucher))
    end
end

local function timing()
    longProcess()  
    LLTimers:once(15, timing)
end

ll.SetText("", vector(0, 0, 0), 0)
LLTimers:once(5, timing)</code></pre>

Here we are doing two things: responding to touches and executing a long process from time to time. Let's imagine that each of them does something useful.
- `longProcess()` in lines 2-9 writes the floating text 625 times. It's a slow function, and the process takes around 15-20 seconds.
- `touch_start` in lines 11-16 greets the toucher.
- `timing()`, lines 18-21, starts the long process and when it finishes sets the timer to start it again 15 seconds later. In line 24 we start the first timer.

When the long process is running, the touchers will have to wait several seconds to be greeted. This is not nice.
- We will solve it with a coroutine.

This is not very useful in SL because we can have two scripts, one with `touch_start`, the other with `longProcess()` and the timer.
- In most cases, using two or more scripts is a better solution than using coroutines.

But what we want is to learn coroutines, so let's go on and make this work well in only one script, without needing to break that long process in pieces to call them piece by piece.

Now we will look at the process of creating, starting, pausing, resuming a coroutine in the script. Line by line.

<pre class="language-slua line-numbers" data-start="1"><code class="language-slua">-- Long Process v2
local processOn = false
local coLongProcess = nil</code></pre>

- We have the boolean variable `processOn` to store if the long process has started or not.
- In `coLongProcess` we will store the reference to the coroutine.

When we create a coroutine, we get a reference to it. We will use this reference to start or resume the coroutine.
- `coLongProcess` will be a variable of type `thread`. It contains a reference, not the coroutine itself, same as other reference types like `table` and `function`.

The type is called `thread`, but it's not like a thread in the sense of a system thread or real multitasking.
- Only one coroutine, or the main routine, can be running at a time. Remember the talking stick.

First thing to do is to create the coroutine.

<pre class="language-slua line-numbers" data-start="25"><code class="language-slua">local function timing()
    if not processOn then
        coLongProcess = coroutine.create(longProcess)
        coroutine.resume(coLongProcess)
        -- paused here
        LLTimers:once(0.1, timing)
    else
        coroutine.resume(coLongProcess)
        -- paused here
        LLTimers:once(if processOn then 0.1 else 15, timing)
    end
end</code></pre>

The function `timing()`:

If the process is not on, line 26, let's create the coroutine.
- In line 27, we use `coroutine.create()` with the function that we want to execute as coroutine (`longProcess`).
- It must be the function, without `()`, not a call to the function. We are passing a value of type `function`.
- We store the reference to this new coroutine in `coLongProcess`, which now becomes a variable of type `thread`.

The coroutine is created, but not started. `timing()` still has the talking stick and goes on running.

Now we are going to start executing the coroutine, executing `longProcess()` as a coroutine.
- There is no separate function to start coroutines. There is the function `coroutine.resume()` that starts or resumes coroutines.
- In line 28, we use `coroutine.resume()` to start `longProcess()`, using the thread reference that we have in `coLongProcess`.

And now we have passed the talking stick, `timing()` is paused in line 29.

<pre class="language-slua line-numbers" data-start="5"><code class="language-slua">local function longProcess()
    processOn = true
    for i = 1, 25 do
        for j = 1, 25 do
            ll.SetText(tostring(i .. " " .. j), vector(1, 1, 1), 1)
        end
        coroutine.yield()
        -- paused here
    end
    ll.SetText("", vector(0, 0, 0), 0)
    processOn = false
end</code></pre>

The function `longProcess()`:

`longProcess()` has the talking stick, let's follow the function.
- In line 6 we set `processOn` to `true`, so when we set the timer again we will know that the process is already on.
- We start the absurd loops, lines 7-13.

We want to execute one time the inner loop of 25 set texts and then give back the talking stick, so the touches can be answered, if there is any.
- In line 11, to pause this function, and return the talking stick, we use `coroutine.yield()`.

Now `longProcess()` is paused in line 11. It will stay frozen until it is resumed again.

<pre class="language-slua line-numbers" data-start="25"><code class="language-slua">local function timing()
    if not processOn then
        coLongProcess = coroutine.create(longProcess)
        coroutine.resume(coLongProcess)
        -- paused here
        LLTimers:once(0.1, timing)
    else
        coroutine.resume(coLongProcess)
        -- paused here
        LLTimers:once(if processOn then 0.1 else 15, timing)
    end
end</code></pre>

The function `timing()`, resuming in line 29:

And the talking stick goes back to where `longProcess()` was started, to the function `timing()` in line 29.
- In line 30 we set the timer to one tenth of a second, finishing the execution of `timing()`.
- We need to finish the function to allow other events, like `touch_start` in this case, to be processed.

Now `longProcess()` is paused and `timing()` has finished. The possible `touch_start` in the queue of events can be processed.

The function `timing()`:

After processing `touch_start` (if any), `timing()` runs next.
- Now `processOn` is `true` and we go to line 32.
- We resume `longProcess()` again, with `coroutine.resume()` and our variable `coLongProcess` with the thread reference.

It's the same function that we used to start it. There is only one function to start and to resume. The coroutine library knows if it is started or not, to execute a "start" or a "resume".

We have passed the talking stick again, and `timing()` is frozen in line 33.

<pre class="language-slua line-numbers" data-start="5"><code class="language-slua">local function longProcess()
    processOn = true
    for i = 1, 25 do
        for j = 1, 25 do
            ll.SetText(tostring(i .. " " .. j), vector(1, 1, 1), 1)
        end
        coroutine.yield()
        -- paused here
    end
    ll.SetText("", vector(0, 0, 0), 0)
    processOn = false
end</code></pre>

The function `longProcess()`, resuming in line 12:

`longProcess()` resumes where it paused, it does another external loop with a full internal loop and pauses again.

<pre class="language-slua line-numbers" data-start="25"><code class="language-slua">local function timing()
    if not processOn then
        coLongProcess = coroutine.create(longProcess)
        coroutine.resume(coLongProcess)
        -- paused here
        LLTimers:once(0.1, timing)
    else
        coroutine.resume(coLongProcess)
        -- paused here
        LLTimers:once(if processOn then 0.1 else 15, timing)
    end
end</code></pre>

The function `timing()`, resuming in line 33.

Talking stick back to `timing()`.
- In line 34, if the process is still on we set the timer again to 0.1, repeating all the sequence.

When `longProcess()` finishes with the loops, it will set `processOn` to `false`.
- When a coroutine finishes its execution, the talking stick automatically goes back to the function that resumed it.

After `longProcess()` has ended, `timing()` has the talking stick in line 33.
- Now `processOn` is `false` and we set the timer to 15 seconds, for the next long process.

When the 15 seconds pass, `processOn` will be false, so `timing()` will create a new coroutine in line 27 (instead of trying to resume the finished one, which is not possible).

The full script of this example:
<pre class="language-slua line-numbers"><code class="language-slua">-- Long Process v2
local processOn = false
local coLongProcess = nil

local function longProcess()
    processOn = true
    for i = 1, 25 do
        for j = 1, 25 do
            ll.SetText(tostring(i .. " " .. j), vector(1, 1, 1), 1)
        end
        coroutine.yield()
        -- paused here
    end
    ll.SetText("", vector(0, 0, 0), 0)
    processOn = false
end

function LLEvents.touch_start(events)
    for _, ev in events do
        local toucher = ev:getKey()
        ll.RegionSayTo(toucher, 0, "Hello " .. ll.GetDisplayName(toucher))
    end
end

local function timing()
    if not processOn then
        coLongProcess = coroutine.create(longProcess)
        coroutine.resume(coLongProcess)
        -- paused here
        LLTimers:once(0.1, timing)
    else
        coroutine.resume(coLongProcess)
        -- paused here
        LLTimers:once(if processOn then 0.1 else 15, timing)
    end
end

ll.SetText("", vector(0, 0, 0), 0)
LLTimers:once(5, timing)</code></pre>

### Functions with coroutines

Let's review the functions that we can use with coroutines.
- **`coroutine.create( function )`** : makes a new coroutine and returns a reference, a thread, to it.
- **`coroutine.resume( thread )`** : starts or resumes a coroutine.
- **`coroutine.yield()`** : pauses a coroutine.
- **`coroutine.running()`** : returns the reference, the thread, of the currently running coroutine, or nil when the main routine is the one running.

### Status of coroutines

- **`coroutine.status( thread )`** : returns the current status of a coroutine, as a string.

The possible values are:
- **`"running"`** : the coroutine is currently executing.
- **`"suspended"`** : the coroutine is paused (has not started yet, or has yielded).
- **`"dead"`** : the coroutine has finished executing.
- **`"normal"`** : the coroutine has resumed another coroutine, and is paused waiting for it.

However, not all statuses are possible in every context. Let's break this down into three main cases:

1) Asking for the status of the coroutine itself:
- If a coroutine checks its own status, we always get `"running"` and nothing else. Asking for the status of the own thread the only possible status is `"running"`.
- If the coroutine was not running, the call to `coroutine.status()` would not be executed. If the coroutine is not running, its code is not executed.
- If we ask for the status of another thread, we never get `"running"`. Only one coroutine is running, and it's the one that is executing `coroutine.status()`.

2) Asking for the status of another coroutine:
- We will get `"suspended"` or `"dead"`.
- `"suspended"` means that the coroutine is paused, because it has not started or it has yielded. A `"suspended"` coroutine is frozen until it is resumed.
- `"dead"` means that the coroutine has finished its execution, it has reached the end of the function (or stopped due to an error).

In the previous script "Long Process v2", the status of `coLongProcess` is:
- inside the function `longProcess()` : `"running"`
- in the main routine:
  - since it is created in line 27, until it finishes (while `processOn` is `true`) in line 34: `"suspended"`.
  - when it has finished (and `processOn` is `false`) in line 34: `"dead"`.

Only coroutines with the status `"suspended"` can be resumed.
- Once a coroutine is dead, it cannot be resumed again; to run it again, we must create a new one with `coroutine.create()`.

3) Asking for the status of the coroutine that has resumed this coroutine (if it was resumed by a coroutine, not the main routine)
- The status is always `"normal"`.
- The resuming coroutine can't be `"running"`, because this coroutine is.
- It can't be `"dead"`, because it has resumed this coroutine. Even if `end`, the end of function, is right after `coroutine.resume()`, it is paused between `coroutine.resume()` and `end`.
- The resuming coroutine is paused until this coroutine yields. The resuming one can't be resumed by this one.
- So the status can't be `"suspended"`, because it means that the coroutine can be resumed. It needs a different status `"normal"`.

In short:
- Checking this coroutine itself: always `"running"`.
- Checking the coroutine that resumed this coroutine: always `"normal"`.
- Checking for any other coroutine: `"suspended"` if it is paused, `"dead"` if it has finished.
- Only `"suspended"` routines can be resumed.
- The status right after a coroutine is created, with `coroutine.create()`, is `"suspended"`.

So `coroutine.status()` can give:
- `"running"`: when the call is from this thread itself.
- `"normal"`: when the call is from a child thread (the referenced thread is currently waiting inside `coroutine.resume()` for this child to yield or finish).
- `"suspended"`: when called from any other thread on a coroutine that hasn't started yet or yielded with `coroutine.yield()` (meaning it is waiting to be resumed).
- `"dead"`: when the call is from anywhere on a coroutine that has already finished.

We can't use `coroutine.status(coroutine.running())` in the main thread, because `coroutine.running()` returns `nil` instead of a thread.

### More functions with coroutines

Are we missing some functions?

How can we get the thread of this coroutine itself?
- With `coroutine.running()`.
- Only one coroutine is running at a time. If this coroutine can execute code (calling `coroutine.running()`), it means that it is the running one.
- All coroutines can call `coroutine.running()` because they will call it when they are executing, and at that moment each one will be the running one.

Is there a function to pause another coroutine?
- No, because the only coroutine that can execute and call functions is the one that is running. It can't pause another coroutine because all the other ones are already paused. It only can pause itself with `coroutine.yield()`.

Let's go back to `coroutine.resume()` and `coroutine.yield()` to see more about them.

We can use them to send values back and forth between the main thread (or resuming coroutine) and the yielding coroutine. We will see it in action in next examples.

1) Sending values to the coroutine:
- **`coroutine.resume( thread, ... )`** : it needs the thread to resume, and, optionally, a parameter or group of parameters.
- When the coroutine starts these parameters are passed as parameters of the function.
- When the coroutine resumes the parameters are returned by `coroutine.yield()` in the resumed coroutine.

2) Sending values to the main routine:
- **`coroutine.yield( ... )`** : an optional parameter or group of parameters.
- These parameters are returned by `coroutine.resume()` in the main routine.
- When the coroutine finishes execution, if it returns values (with the command `return`), these values are returned by `coroutine.resume()` in the main routine.

The first value returned by `coroutine.resume()` is always a boolean status (`true` meaning no errors occurred, `false` if there was an error), followed by the yielded values (or returned values, when the coroutine finishes).

Errors raised inside a coroutine do not automatically crash the main program. Instead, the coroutine stops and changes to the `"dead"` state. `coroutine.resume()` returns `false` and a second value with the error message.

### Coroutines with async requests

Now let's study the situation where the coroutines are more useful in SL.

We can use them to make asynchronous functions look like synchronous:

<pre class="language-slua line-numbers"><code class="language-slua">-- dataserver v1
local coGetName = nil

local function getName(username)
    local id = coroutine.yield(ll.RequestUserKey(username))
        -- paused before assigning a value to id, id will have the value sent with coroutine.resume()
    local displayName = coroutine.yield(ll.RequestDisplayName(id))
        -- paused before assigning a value to displayName, displayName will have the value sent with coroutine.resume()
    ll.OwnerSay(displayName)
end

function LLEvents.dataserver(queryid, data)
    coroutine.resume(coGetName, data)
end

coGetName = coroutine.create(getName)
coroutine.resume(coGetName, "suzannalinn")</code></pre>

In this example we have a function, `getName()`, that takes a username and returns its display name.
- We use `ll.RequestUserKey()` and `ll.RequestDisplayName()` to be sure that it works also if the avatar is not in the region.
- These functions are asynchronous, but we would like to get the value "immediately" as we request it.

We can do it using coroutines. We will make a coroutine with `getName()` so we can yield and resume it to simulate synchronicity.
- This doesn't speed things up, what it does is lets us keep all the functionality of a particular operation in one function instead of scattering it over a bunch of event handlers.

We start with a variable to store the thread, `coGetName`, in line 2.

In line 16 we create the coroutine, and in line 17 we start it.
- Now we are using the thread as first parameter, as in the previous example, and also a second parameter, a username.
- `coroutine.resume()` is starting the execution of the function, and this second parameter (and other parameters that could be after it) is passed to `getName()` into its parameter `username`.

Now `getName()`, lines 4-10, is executing.
- We call `ll.RequestUserKey()` with the username, and, immediately after this call, the function yields.
- It is paused on the right side of the `=`, before assigning to the variable `id`.

Now `getName()` is paused, and the script is doing nothing, until the event `dataserver` is triggered with the answer to our request.
- `dataserver`, lines 12-14, resumes the coroutine.
- `coroutine.resume()` has the thread as always, and a second parameter, the data returned by the request.
- This data that we are passing to `coroutine.resume()` is returned by `coroutine.yield()` in line 5.

`getName()` resumes and assigns this value to `id`, and goes on.
- So we have made `id = data` through coroutines.

We do the same in line 7 for the display name.

### Implementing async/await

We are going to improve this script, to be able to make different requests at the same time, creating several coroutines, and keeping track of them all.

We will simulate the behaviour of `async / await` in other languages like python or javascript:

<pre class="language-slua line-numbers"><code class="language-slua">-- dataserver v2

-- start async/await section

local _awaiting = {}

local function async(func, ...)
    coroutine.resume(coroutine.create(func),...)
end

local function awaiting(queryid, ...)
    if _awaiting[queryid] then
        coroutine.resume(_awaiting[queryid], ...)
        _awaiting[queryid] = nil
        return true
    else
        return false
    end
end

local function await(queryid)
    _awaiting[queryid] = coroutine.running()
    return coroutine.yield()
end

-- end async/await section


local function getName(username)
    local id = await(ll.RequestUserKey(username))
    local displayName = await(ll.RequestDisplayName(id))
    ll.OwnerSay(displayName)
end

function LLEvents.dataserver(queryid, data)
    if not awaiting(queryid,data) then  -- async/await
    	-- other requests
	end
end

async(getName, "suzannalinn")</code></pre>

In this script, in lines 3-26, we have new functions to manage the coroutines, we will see them later.

Let's see first what we have changed in the way to use the ll request functions, in lines 29-41.
- Line 41 replaces lines 16-17 in script "dataserver v1".
- We pass the name of the function and its parameter to a function `async` that we will see later.
- In `getName()`, lines 29-33, we call a function `await`, instead of the `coroutine.yield()` in script "dataserver v1", lines 4-10.
- In `dataserver`, lines 35-39, we call `awaiting` instead of `coroutine.resume()` in script "dataserver v1", lines 12-14.

We have moved all the coroutine stuff into the functions in lines 5-24, that we can reuse in other scripts. Let's see it.

In line 5 we have a table, `_awaiting`.
- In this table we will store the id's of all the requests. This way we will be able to start several coroutines and resume the right one depending on the id received in `dataserver`.
- The name `_awaiting` starts with a `_` (underscore) meaning that this variable (a table) is private. It's a Lua convention, the variable is as modifiable as any other, but it should prevent scripters from using it.

`async()`, lines 7-9, creates and starts the coroutine. The `...` parameters received by `async()` are passed to `coroutine.resume()` (that will pass them to the function) as they are.

`await()`, lines 21-24, is called with the id returned by the request function.
- This query id is stored in the table `_awaiting` with the thread of this coroutine.
- `await()` has been called by `getName()` and is in its same thread.
- If we add another function that also calls `await()`, `await()` will get the thread of this other function.

`awaiting()`, lines 11-19, is called by `dataserver`, line 36, with the id of the query.
- We can also make other requests in the traditional way, without `async/await`.
- `awaiting()` checks if the request is in the table, in line 12.
- If the request is there, it resumes the coroutine, line 13, passing the `...` parameters received from `dataserver` (the variable `data`) that will be returned by `coroutine.yield()`.
- It deletes the request from the table and returns `true`.
- If the request was not in the table it returns `false`. This means that the id comes from a request made in the traditional way.
- We use this return value in dataserver, line 36, to add code to process other requests in line 37. If the request id has already been processed no need to check for it again.

### async/await with dataserver and http_response

Another, more realistic, example:

<pre class="language-slua line-numbers"><code class="language-slua">-- dataserver and http_response v1

-- start async/await section

local _awaiting = {}

local function async(func, ...)
    coroutine.resume(coroutine.create(func),...)
end

local function awaiting(queryid, ...)
    if _awaiting[queryid] then
        coroutine.resume(_awaiting[queryid], ...)
        _awaiting[queryid] = nil
        return true
    else
        return false
    end
end

local function await(queryid)
    _awaiting[queryid] = coroutine.running()
    return coroutine.yield()
end

-- end async/await section


local function getName(username)
    local displayName
    local id = await(ll.RequestUserKey(username))
    if id.istruthy then
        displayName = await(ll.RequestDisplayName(id))
    else
        displayName = "not found"
    end
    ll.OwnerSay(username .. " is " .. displayName)
end

local function getQuote()
    local quote = await(ll.HTTPRequest("https://zenquotes.io/api/random",{},""))
    local json = lljson.decode(quote)
    ll.OwnerSay(`\n{json[1].q}\n{json[1].a}`)
end

function LLEvents.touch_start(events)
    if events[1]:getKey() == ll.GetOwner() then
        async(getQuote)
    end
end

function LLEvents.listen(channel,name,id,message)
    local usernames = message:split(" ")
    for _, username in usernames do
        async(getName, username)
    end
end

function LLEvents.dataserver(queryid, data)
	if not awaiting(queryid,data) then  -- async/await
    	-- other requests
	end
end

function LLEvents.http_response(request_id,status,metadata,body)
	if not awaiting(request_id,body) then  -- async/await
    	-- other requests
	end
end

ll.Listen(1, "", ll.GetOwner(), "")</code></pre>

Lines 3-26 are unchanged.

We have added the option to also "sync" the http requests.
- They also return an id, so we have added them, in the same way that we have in `dataserver`, to `http_response`, lines 65-69.

This example makes two different things:
- Listens in channel 1 for usernames and says their display names, using ll request functions as before. We can type several usernames separated by spaces.
- Says a random quote each time that it is touched, using a http request.

`touch_start`, lines 46-50, starts `getQuote()` as a coroutine.
- If we touch fast, several coroutines with `getQuote()` will be started.

`listen`, lines 52-57, gets a list of names using `string.split()` to separate them by the white spaces, in line 53.
- In lines 54-56, it starts a different coroutine with `getName()` for each username.

`getName()`, lines 29-38, does the same as before.
- We have added `id.istruthy` in line 32 to check if `id` has a good uuid.
- We need to do it in case a username is wrong, because when `ll.RequestDisplayName()` receives a NULL_KEY it doesn't answer the request, and the `await()` in line 33 will be awaiting forever.

`getQuote()`, lines 40-44, requests a page that returns random quotes in json format.

### Handling errors in coroutines

Errors raised inside a coroutine do not automatically crash the main program. Instead, the coroutine stops and changes to the `"dead"` state, and the error can be caught and handled.

When we call `coroutine.resume(co, ...)`:
- returns `true, results` if successful
- returns `false, errorMessage` if an error occurred inside the coroutine

In our previous script:
<pre class="language-slua line-numbers"><code class="language-slua">-- dataserver and http_response v2

-- start async/await section

local _awaiting = {}

local function _err(err, message)
    if not err then
		local func, line = debug.info(3,"nl")
		local caller = if func and func ~= "" then `function {func}` else "main script or anonymous function"
		message = `\nerror in coroutine called in {caller} at line {line or "?"}:\n{message}\n`
        error(message, 3)
    end
end

local function async(func, ...)
    _err(coroutine.resume(coroutine.create(func),...))
end

local function awaiting(queryid, ...)
    if _awaiting[queryid] then
        _err(coroutine.resume(_awaiting[queryid], ...))
        _awaiting[queryid] = nil
        return true
    else
        return false
    end
end

local function await(queryid)
    _awaiting[queryid] = coroutine.running()
    return coroutine.yield()
end

-- end async/await section


local function getName(username)
    local displayName
    local id = await(ll.RequestUserKey(username))
    if id.istruthy then
        displayName = await(ll.RequestDisplayName(id))
    else
        displayName = "not found"
    end
    ll.OwnerSay(username .. " is " .. displayName)
end

local function getQuote()
    local quote = await(ll.HTTPRequest("https://zenquotes.io/api/random",{},""))
    local json = lljson.decode(quote)
    ll.OwnerSay(`\n{json[1].q}\n{json[1].a}`)
end

function LLEvents.touch_start(events)
    if events[1]:getKey() == ll.GetOwner() then
        async(getQuote)
    end
end

function LLEvents.listen(channel,name,id,message)
    local usernames = message:split(" ")
    for _, username in usernames do
        async(getName, username)
    end
end

function LLEvents.dataserver(queryid, data)
	if not awaiting(queryid,data) then  -- async/await
    	-- other requests
	end
end

function LLEvents.http_response(request_id,status,metadata,body)
	if not awaiting(request_id,body) then  -- async/await
    	-- other requests
	end
end

ll.Listen(1, "", ll.GetOwner(), "")</code></pre>

We have added the function `_err()` in lines 7-14 to add info to the error and to throw it.
- We are adding info about the function that called our `async/await` functions.
- And we are adding `_err()` to `coroutine.resume()` in lines 17 and 22.

### Other functions for coroutines

**`coroutine.close( co )`** : permanently stops a coroutine that is currently paused (`"suspended"`) or has already finished or errored (`"dead"`) and puts it in `"dead"` state, allowing its resources to be cleaned up.
- We use `coroutine.close()` to finish a coroutine before the function arrives to the end.
- We can't close the function that is executing (that has status `"running"`), neither the function that has resumed this function (that has status `"normal"`).

`coroutine.close()` returns a boolean value:
- `true` : the coroutine has been closed or was already closed (`"dead"`).
- `false` and error message : the coroutine had thrown an error in the previous resume.

Calling `coroutine.close(co)` clears the coroutine's call stack, and if it previously crashed with an error, the first `coroutine.close(co)` returns `false, err`, while any subsequent call returns `true` (because the error state is cleared).

**`coroutine.isyieldable()`** returns a boolean value:
- `true` : if the coroutine can be paused (yielded).
- `false` : if it can't be paused. 

Coroutines can't be paused inside metamethods (except `__iter` and `__tojson`).

### Handling clean up

`coroutine.finally` provides a simple, composable way to handle cleanup (such as closing child coroutines or releasing resources) and observe task completion without needing to wrap `coroutine.resume` or poll `coroutine.status`.

**`coroutine.finally( co, callback )`** registers a callback function on a coroutine that automatically runs when the coroutine reaches a terminal state—whether it returns normally, throws an unhandled error, or is closed with `coroutine.close`.
- When `co` terminates, `callback` is invoked with a `status` string and any relevant result values:
  - **`"finished"`** : `callback("finished", ...results)` — The coroutine returned normally. All return values are forwarded to the callback.
  - **`"error"`** : `callback("error", err)` — The coroutine stopped due to an unhandled error. The error value is passed as the second argument.
  - **`"cancelled"`** : `callback("cancelled")` — The coroutine was closed externally via `coroutine.close`. No extra arguments are passed.
- Multiple callbacks: You can register multiple callbacks on the same coroutine (useful when independent systems observe the same task). They run in **LIFO** order (last registered, first called).
- Synchronous execution: Callbacks fire once, right before `coroutine.resume()` or `coroutine.close()` returns to its caller.
- Active coroutines only: `co` must be a coroutine created with `coroutine.create()` that has not already finished (registering on a `"dead"` coroutine throws an error).

<pre class="language-slua line-numbers"><code class="language-slua">-- tracking coroutine outcomes with coroutine.finally
local co = coroutine.create(function(x: number)
    coroutine.yield("working...")
    return x * 2
end)

coroutine.finally(co, function(status, ...)
    if status == "finished" then
        print("Done! Result:", ...)
    elseif status == "error" then
        print("Failed with:", ...)
    elseif status == "cancelled" then
        print("Task was cancelled")
    end
end)

local ok, msg = coroutine.resume(co, 21) -- runs until yield
print(msg)                               -- Output: working...

coroutine.resume(co)                     -- returns 42 and triggers finally
                                         -- Output: Done! Result:  42</code></pre>

<pre class="language-slua line-numbers"><code class="language-slua">-- automatic cleanup: closing a child coroutine when its parent stops
local parent = coroutine.create(function()
    local child = coroutine.create(function()
        print("Child started")
        coroutine.yield()
        print("Child finished") -- never reached if parent is closed
    end)

    -- Close the child whenever the parent finishes, errors, or is cancelled
    coroutine.finally(coroutine.running(), function()
        coroutine.close(child)
        print("Child cleaned up")
    end)

    coroutine.resume(child)
    coroutine.yield()
end)

coroutine.resume(parent) -- Output: Child started
coroutine.close(parent)  -- Output: Child cleaned up</code></pre>

### Multi-step conversations

Another very useful case for coroutines in SL is handling multi-step conversations or menus (like quizzes, setup wizards, or `ll.Dialog()` sequences). Without coroutines, we usually have to track the current step in global variables and spread the logic across multiple events. With a coroutine, the whole conversation can live inside a single `for` loop.

Because avatars can walk away or stop replying in the middle of a conversation, this example also uses `coroutine.status()`, `coroutine.close()`, and `coroutine.finally()` to handle timeouts and clean up resources automatically:

<pre class="language-slua line-numbers"><code class="language-slua">-- multi-step conversation
local QUESTIONS = {
    "If animals could talk, which species do you think would be the most boring?",
    "What is the most useless superpower you can think of that you would still want?",
    "If you were a ghost, who or what would you haunt?",
    "If you could have a lifetime supply of any one thing, what would it be?",
    "What's a conspiracy theory you would start just for fun?",
}

local TIMEOUT = 30
local chat = {}
local answers = {}

local function questions(userId)
    ll.RegionSayTo(userId, 0, `Hello, {ll.GetDisplayName(userId)}! I'm going to ask you a few questions. Please answer in channel 1.`)
    local userAnswers = {}
    for i, question in QUESTIONS do
        ll.RegionSayTo(userId, 0, `Question #{i}: {question}`)
        table.insert(userAnswers, coroutine.yield())
    end
    answers[userId] = userAnswers
    ll.RegionSayTo(userId, 0, `Thank you! Your answers: {table.concat(userAnswers, " | ")}`)
end

local function resetTimer()
    if chat.timer then
        LLTimers:off(chat.timer)
    end
    chat.timer = LLTimers:once(TIMEOUT, function()
        chat.timer = nil
        if chat.co then
            ll.RegionSayTo(chat.userId, 0, "Session timed out.")
            coroutine.close(chat.co)
        end
    end)
end

function LLEvents.touch_start(events)
    local userId = events[1]:getKey()
    if chat.co and coroutine.status(chat.co) ~= "dead" then
        ll.RegionSayTo(userId, 0, "I am already in a conversation with someone. Please wait.")
        return
    end

    local co = coroutine.create(questions)
    local listenHandle = ll.Listen(1, "", userId, "")
    chat = {
        co = co,
        listenHandle = listenHandle,
        userId = userId,
        timer = nil,
    }

    coroutine.finally(co, function()
        ll.ListenRemove(listenHandle)
        if chat.timer then
            LLTimers:off(chat.timer)
        end
        chat = {}
    end)

    coroutine.resume(co, userId)
    if coroutine.status(co) ~= "dead" then
        resetTimer()
    end
end

function LLEvents.listen(channel, name, id, message)
    if chat.co and id == chat.userId then
        coroutine.resume(chat.co, message)
        if chat.co then
            resetTimer()
        end
    end
end</code></pre>

Let's see how it works:

`questions()`, lines 14-23, runs the entire conversation linearly.
- It loops over the `QUESTIONS` table (lines 2-8), sends each question to the toucher, and pauses in line 19 with `coroutine.yield()`.
- Each time the user answers in channel 1, `coroutine.yield()` returns the message, which is inserted into `userAnswers`.
- When all questions are answered, it saves the answers and prints a summary in line 22.

`touch_start`, lines 38-66, starts a new conversation when someone touches the object.
- In line 40, we check `coroutine.status(chat.co) ~= "dead"` to make sure we don't interrupt an active session.
- In lines 45-46, we create the coroutine and open a listener only for that user on channel 1.
- In lines 54-60, we register a `coroutine.finally()` callback on `co`. This guarantees that the listener is removed, any pending timer is turned off, and `chat` is reset, whether the user finishes all the questions, an error occurs, or the session times out.
- In line 62, we start the coroutine, passing `userId` to `questions()`. Then, if the coroutine is still running (`"suspended"`), we start the inactivity timer in line 64.

`listen`, lines 68-75, receives each reply from the user.
- In line 70, we resume `chat.co` and pass `message` into the waiting `coroutine.yield()` in line 19.
- If the conversation is not finished yet, `chat.co` is still set, so in line 72 we reset the timeout timer for another 30 seconds.
- When the last question is answered and `questions()` reaches `end`, `coroutine.finally()` runs automatically before `coroutine.resume()` returns, cleaning up the listener, timer, and `chat` table.

`resetTimer()`, lines 25-36, prevents the script from getting stuck if the user walks away.
- Each time it is called, it cancels the previous timer (if any) and sets a new 30-second timer.
- If 30 seconds pass without an answer, it calls `coroutine.close(chat.co)` in line 33, which cancels the suspended coroutine and triggers `coroutine.finally()` to clean everything up.

### Wrapping coroutines

<pre class="language-slua line-numbers"><code class="language-slua">-- Wrapping v1
local function numberGenerator()
	for i = 1, 3 do
		coroutine.yield(i)
	end
	return 4
end

local co = coroutine.create(numberGenerator)

local success, value = coroutine.resume(co)
print(value) --> 1
success, value = coroutine.resume(co)
print(value) --> 2
success, value = coroutine.resume(co)
print(value) --> 3
success, value = coroutine.resume(co)
print(value) --> 4
success, value = coroutine.resume(co)
print(value)  -->   cannot resume dead coroutine</code></pre>

Here we have a function absurdly used as a coroutine, just as an example.
- It's an example of yielding with a parameter that is returned by `coroutine.resume()` in the main script.
- To get each value we have to resume it, discard the success/error return, and print the value.
- We could do it in one line, but still not very clean:
  - <code class="language-slua">print( select(2, coroutine.resume(co)) )</code>

Let's see another way:

<pre class="language-slua line-numbers"><code class="language-slua">-- Wrapping v2
local function wrap(func)
	local co = coroutine.create(func)
	return function(...)
		local results = table.pack(coroutine.resume(co, ...))
		local success = results[1]
		if success then
			return table.unpack(results, 2, results.n)
		else
			local errorMessage = results[2]
			error(errorMessage)
		end
	end
end

local generate = wrap(numberGenerator)

print(generate()) --> 1
print(generate()) --> 2
print(generate()) --> 3
print(generate()) --> 4
print(pcall(generate))  --> false    cannot resume dead coroutine</code></pre>

With the function `wrap()`, lines 2-14, we wrap all the process in a closure.
- We create the coroutine and return a closure with a variadic parameter, so the parameters passed to the closure are passed to the coroutine.
- There are no parameters in this example. In case that `generate()` had parameters, these parameters would be passed to the function when resuming it.
- We pack the values returned by the coroutine, check for errors, and return the values unpacking from the second one to the last one, or throw the error.
- Now we can use it more easily, in lines 16-22.

And this is what **`coroutine.wrap()`** does:

<pre class="language-slua line-numbers"><code class="language-slua">-- Wrapping v3
local generate = coroutine.wrap(numberGenerator)

print(generate()) --> 1
print(generate()) --> 2
print(generate()) --> 3
print(generate()) --> 4
print(pcall(generate))  --> false    cannot resume dead coroutine</code></pre>

We don't need to write a `wrap()` function, the coroutine library already has it.
- `coroutine.wrap()` returns a function, not a thread, we cannot pass it to `coroutine.status()` or `coroutine.close()`.
- Like our manual wrapper, it propagates errors directly instead of returning `false, err`.

### Summary

Quick reference of the functions in the `coroutine` library:

**`coroutine.create( func )`**
- Creates a new coroutine from `func` (passed as a function reference, without `()`), without starting it.
- Returns: a `thread` reference in the `"suspended"` state.

**`coroutine.resume( co, ... )`**
- Starts or resumes the `"suspended"` coroutine `co`.
- Parameters `...`: passed as arguments to the function on the first call, or returned by `coroutine.yield()` on subsequent resumes.
- Returns: `true` followed by any yielded or returned values if successful, or `false` followed by the error message if an error occurred inside the coroutine.

**`coroutine.yield( ... )`**
- Pauses the currently running coroutine and returns control to the routine that resumed it.
- Parameters `...`: sent back as extra return values of `coroutine.resume()`.
- Returns: any extra arguments passed to the next `coroutine.resume()`.

**`coroutine.running()`**
- Returns: the `thread` reference of the currently running coroutine, or `nil` when called from the main routine.

**`coroutine.status( co )`**
- Returns the current status of coroutine `co` as a string:
  - `"running"`: currently executing (only when checking itself).
  - `"suspended"`: paused (newly created or yielded) and ready to be resumed.
  - `"normal"`: paused because it resumed another coroutine and is waiting for it.
  - `"dead"`: finished executing, closed, or stopped due to an error (cannot be resumed).

**`coroutine.close( co )`**
- Permanently stops a `"suspended"` or `"dead"` coroutine, sets its status to `"dead"`, and clears its call stack (cannot be used on `"running"` or `"normal"` coroutines).
- Returns: `true` if closed or already `"dead"`, or `false` and the error message if it had stopped due to an error (subsequent calls return `true`).

**`coroutine.isyieldable()`**
- Returns: `true` if the current coroutine can be paused with `coroutine.yield()`, or `false` if yielding is not allowed (such as inside metamethods other than `__iter` and `__tojson`).

**`coroutine.wrap( func )`**
- Creates a coroutine from `func` and wraps it in a callable function.
- Returns: a `function` (not a `thread`) that resumes the coroutine each time it is called, returning yielded/returned values directly and raising errors directly instead of returning `false, err`. Because it returns a function, it cannot be used with `coroutine.status()` or `coroutine.close()`.

**`coroutine.finally( co, callback )`**
- Registers a callback function on the coroutine `co` that automatically runs when the coroutine reaches a terminal state—whether it returns normally, throws an unhandled error, or is closed with `coroutine.close`.
- When `co` terminates, `callback` is invoked with a `status` string and any relevant result values:
  - **`"finished"`** : `callback("finished", ...results)` — The coroutine returned normally. All return values are forwarded to the callback.
  - **`"error"`** : `callback("error", err)` — The coroutine stopped due to an unhandled error. The error value is passed as the second argument.
  - **`"cancelled"`** : `callback("cancelled")` — The coroutine was closed externally via `coroutine.close`. No extra arguments are passed.
