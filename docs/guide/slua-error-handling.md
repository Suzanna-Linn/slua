---
layout: default
title: Error Handling
---

## Error Handling and Debugging

Normally, when a runtime error occurs in an SLua script, the script stops immediately and reports the error in the errors window. While this helps us spot bugs during development, in working scripts we often want to catch failures, handle them gracefully, or attach clearer information so they are easier to diagnose.

SLua gives us built-in tools to run risky code safely (`pcall()`, `xpcall()`), raise our own errors when something is invalid (`error()`, `assert()`), and inspect the call stack to see where and why an error happened (`debug.info()`, `debug.traceback()`).

### `pcall()`

- `pcall` stands for protected call.  
- It lets us run a function safely, and if an error happens, our program will not crash. We can catch the error and handle it instead.  
- We will use it to run something risky, and it will tell us whether it has worked or failed, without crashing the script.

The format is:  
<code class="language-slua">local success, result_or_error, otherResult = pcall(functionToRun, arg1, arg2)</code>  
instead of:  
<code class="language-slua">result, otherResult = functionToRun(arg1, arg2)</code>  

We call `pcall()` with the function itself (its variable/name without parentheses, or an anonymous function) that we want to run and the parameters to pass to the function separated by commas, as parameters of the function `pcall()`.

The first value returned by `pcall()` is always a boolean. It is `true` if there is no error, and `false` if an error occurred.
- If it is `true`, the next values returned by `pcall()` are the values returned by our function, `functionToRun()` in this case.
- If it is `false`, there is a second value returned, usually a string, with the error message.

<pre class="language-slua line-numbers"><code class="language-slua">-- pcall()
local function calculateSquareRoot(number)
   return math.sqrt(number)
end

local function safeSquareRoot(input)
   local success, result = pcall(calculateSquareRoot, input)
   if success then
       print("The square root is:", result)
   else
       print("Error in", result) 
   end
end

safeSquareRoot(25) --> The square root is: 5.0
safeSquareRoot("hello") --> Error in lua_script:3: invalid argument #1 to 'sqrt' (number expected, got string)</code></pre>

`calculateSquareRoot()` returns a square root, which only works with numbers.
- If we call `calculateSquareRoot("hello")` we will get a runtime error.

We are using safeSquareRoot() to avoid the runtime error.
- If there is no error, success is `true` and result has the square root.
- With an error, success is `false` and result has the error message, that we are printing in line 11.


### `error()`

- The function `error()` is used to manually raise an error in our scripts. When called, it immediately aborts the current function and raises an error, just like a runtime error.
- We can use it to stop the script if something has gone wrong, for example, if a condition is not met or if invalid data is provided.

The first parameter of `error()` is the error message. This message will be displayed in the error window.

We can use `pcall()` to catch these errors, exactly the same as with standard errors.
- In this case we will use `error()` to stop a function and send an error message straight up to the nearest (innermost) `pcall()` where we will manage the error with different actions depending on the message.

<pre class="language-slua line-numbers"><code class="language-slua">-- error()
local function safeDivide(a: number, b: number): number
    if b == 0 then
        error("Division by zero")
    end
    return a / b
end

print(safeDivide(10, 2))  -- 5
print(safeDivide(5, 0))   -- lua_script:4: Division by zero</code></pre>

In SLua dividing by zero is not an error, 1 / 0 produces inf (infinity) and 0 / 0 produces nan (not a number).

But in our function safeDivide() we want to check for it, so we throw an error "Division by zero" in line 4.
- It goes to the errors window like all the other errors.
- It shows that the error is in line 4, the line where we have called error().

And we don't want the error to show as coming from our function. We want to blame the function that passed the wrong parameters.

`error()` has a second parameter, the level in the function calls sequence.
- Level 1 is this same function. Level 2 is the function that has called this function. Level 3 is the caller of the function in level 2, and so on.
- We can use level 0 to suppress adding the "lua_script:line:" prefix to the error message and show a clear message.
- It defaults to 1.

<pre class="language-slua line-numbers"><code class="language-slua">-- error()
local function safeDivide(a: number, b: number): number
    if b == 0 then
        error("Division by zero", 2)
    end
    return a / b
end

print(safeDivide(10, 2))  -- 5
print(safeDivide(5, 0))   -- lua_script:10: Division by zero</code></pre>

It's the same code as the previous script, we have only added the second parameter of `error()` in line 4.
- With level 2 we attribute the error to the function that has called this function `safeDivide()`.
- Now the error shows line 10, the line with the call to `safeDivide()`.

### `debug.info()`

- The function `debug.info()`, in the library `debug`, returns information about a function at a level in the call history.
- We will often use `debug.info()` related to errors, but we can call it at any time.

The format is:  
<code class="language-slua">info1, info2, info3 = debug.info(level, options)</code>

`level` is the same as the second parameter in error(), the level of the function in the calls sequence. 1 is the current function, 2 is its caller, etc.
- if `level` is higher than the current call stack depth, `debug.info()` returns `nil`.

`options` is a string where each character is an option.

Some options are:
- "n" : the name of the function (or "" if the call comes from the main script, outside of any function, or is an anonymous function)
- "l" : the number of the line currently executing (with level 1 it is this same line, level 2 is the line with the call to this function)

For instance:  
<code class="language-slua">name, line = debug.info(2, "nl")</code>

We are asking for two pieces of info, so it returns two values. In this case the name of the function calling this function and the line of the call.

<pre class="language-slua line-numbers"><code class="language-slua">-- debug.info()
local function safeDivide(a, b)
    if b == 0 then
        local func, line = debug.info(2, "nl")
        error(`Error in {if func ~= "" then "function ".. func else "main script"} at line {line}: Division by zero`,2)
    end
    return a / b
end

print(safeDivide(10, 2))  -- 5
print(safeDivide(5, 0))   -- lua_script:11: Error in main script at line 11: Division by zero</code></pre>

It's the same script as before, with more info added.
- In line 4 we get the info and we add it to the error message in line 5, to make the message clearer.

The other options for debug.info() are:
- "s" : the source of the function
- "f" : the function itself (a reference to the function). "f" is useful to identify anonymous functions, where "n" returns "".
- "a" : two values: the number of fixed parameters in the function and a boolean (`true` if the function accepts variadic `...` parameters). We will see an example using "a" later.

"s" only returns 2 different values:
- "lua_script" : for functions defined in the script.
- "[C]" : for library functions, all the SLua and LL functions. It's [C] because the libraries are usually written in C/C++ language.

### `debug.traceback()`

- The function `debug.traceback()`, in the library `debug`, returns the list of function calls that led to the current point in the script. It shows how our code got to where it is.
- It's the same traceback that is displayed in the errors window.
- We can use it when debugging, to show how a function has been called. Or to log info about errors.

It has three optional parameters:
- `co` (optional): a coroutine/thread to inspect (we will see it later in the coroutines section).
- `message` (optional): string added at the start of the traceback.
- `level` (optional, default 1): stack level to start tracing from (level 2 skips the function calling `debug.traceback`).

Only pass `co` as the first argument when inspecting another coroutine; omit it completely when inspecting the current thread.

<pre class="language-slua line-numbers"><code class="language-slua">-- debug.traceback()
local errors = {}

local function risky()
    local num = math.random(25)
    if num == 13 then
        table.insert(errors, debug.traceback("Bad luck!\n,"))
        error("Bad luck!")
    end
end

local function test()
    for i = 1, 100 do
        local success, result
        repeat
            success, result = pcall(risky)
            -- do something with result
        until success
    end
    for _, err in errors do
        print("---------------")
        print(err)
    end
end

test()</code></pre>

Here we have a nonsense function representing some process that could be retried, like an HTTP call, in case it doesn't answer.
- We are not letting the errors crash the script, we catch them and log them for later inspection.
- The errors are randomly generated in risky(), lines 4-10.
- When there is an "error", in line 7 we store the error message and the trace in a table and in line 8 we throw the error.
- In test(), lines 13-19, we use pcall() in line 16 to catch the error. We ignore the error and retry until it succeeds.
- And we print the stored errors and tracebacks in lines 20-23.

### `assert()`

- The function `assert()` is used to check if a condition is true. If the condition is false or nil, it throws an error and stops the program.

Its format is:  
<code class="language-slua">assert(condition, errorMessage)</code>

- If the condition is true, the program continues normally. It returns all the arguments passed to it, starting with the condition itself.  
	<code class="language-slua">local player = assert(getPlayer(), "Missing player")</code>

- If it’s false or nil, the program stops with an error (that can be caught with `pcall()` ). If `errorMessage` is omitted it defaults to "assertion failed!".

We can use it, for instance, to:
- validate input parameters to functions
- check for required tables or values
- catch possible errors earlier

It's clearer and shorter than:  
<code class="language-slua">if not (condition) then error(errorMessage) end</code>  
- With the difference that with `assert()` all arguments are evaluated before `assert()` is called.

<pre class="language-slua line-numbers"><code class="language-slua">-- assert()
local function formatError(message)
    local func, line = debug.info(3, "nl")
    message = `\nerror in {if func ~= "" then "function ".. func else "main script"} at line {line}:\n{message}\n`
    return message
end

local function setHealth(playerName, health)
    assert(type(playerName) == "string", formatError("Expected player name as string"))
    assert(type(health) == "number" and health >= 0, formatError("Health must be a non-negative number"))
    -- do something
end

setHealth("Suzanna", 100)        -- OK
setHealth("Random Linden", -10)  -- Will trigger assert with debug info</code></pre>

We are using two `assert()` calls to check the parameters in `setHealth()`, lines 8-12.
- The second call in line 15 will throw an error because the health is negative.

We are using formatError(), lines 2-6, to add the info to the error message.
- In this case we are using level 3, in line 3. Level 1 is `formatError()`, level 2 is `setHealth()`, level 3 is the call to `setHealth()`.

<pre class="language-slua line-numbers"><code class="language-slua">-- assert()
local function formatError(message)
    local func, line = debug.info(3, "nl")
    message = `\nerror in {if func ~= "" then "function ".. func else "main script"} at line {line}:\n{message}\n`
    return message
end

local function process(param1, param2, callback)
    assert(typeof(callback) == "function" and debug.info(callback, "a") == 2, formatError("Expected a callback function with 2 parameters"))
    return callback(param1, param2)
end

local function sum(a, b)
    return a + b
end

local function double(a)
    return a * 2
end

print(process(3, 4, sum))
print(process(10, 20, double))</code></pre>

Here we are using `assert()` to check that a callback function has the right number of parameters.

We use another format of `debug.info()` in line 9, with a different first parameter.

Instead of the level, now we use a function (the function `callback` in this example). We can use the same options with it.
- "s" : "lua_script" or "[C]"
- "n" : the name of the function, or "" if it is an anonymous function
- "l" : the line where the function is defined
- "a" : the number of parameters

The option "a" returns two values:
- the number of fixed parameters
- a boolean, if `true` the function has variadic `...` parameters

We are only using the first value returned by "a" in line 9 to assert that it has 2 fixed parameters.
- The second call in line 22 will throw an error.

### `xpcall()`

- The function `xpcall()` is like `pcall()`, but more powerful. It catches errors and lets us define a custom error handler function.

Its format is:  
<code class="language-slua">xpcall(functionToRun, errHandler, arg1, arg2)</code>

`errHandler` is a callback function that runs only if `functionToRun` throws an error. SLua passes the error message as the argument to `errHandler(err)`.

With `xpcall()` we can format or extend the error using the `errHandler`, formatting the error and adding debug info, to make it more usable for the `xpcall()` caller.
- On success `xpcall()` returns `true` followed by all return values of `functionToRun` (and `errHandler` is not called).
- When there is an error, `xpcall()` returns `false` followed by only the first return value of the error handler (unlike `pcall()` on success, which passes through all return values).
- We shouldn't use `error()` inside the `xpcall()` handler function.

Why does `xpcall()` exist?
- `xpcall()` runs `errHandler` before the call stack unwinds. That means inside `errHandler`, `debug.traceback()` and `debug.info()` can still inspect the function stack where the error occurred. After `pcall()` returns `false, err`, the stack has already unwound and that context is gone.

<pre class="language-slua line-numbers"><code class="language-slua">-- xpcall()
local function err(message)
    local errors = {
        ["call a nil value"] = "CHECK TYPOS, OR MISSING . IN A LL FUNCTION, ON THE LEFT OF ()",
        ["index nil with"] = "CHECK TYPOS ON THE LEFT OF []",
        ["perform arithmetic (add) on string"] = "CHECK USE OF .. (NOT +) TO CONCATENATE STRINGS",
        ["call a table value"] = "CHECK USE OF [] (NOT ()) TO INDEX A TABLE",
        ["concatenate nil with string"] = "CHECK TYPOS ON THE LEFT OF ..",
        ["concatenate string with nil"] = "CHECK TYPOS ON THE RIGHT OF ..",
    }
    local func, line = debug.info(2, "nl")
    local suggest = ""
    for msg in errors do
        if message:find(msg, 1, true) then
            suggest = `\n{errors[msg]} at line {line}\n\n`
            break
        end
    end
    message = `\nerror in {if func ~= "" then "function ".. func else "main script"} at line {line}:\n{message}\n{suggest}`
    return message
end

local function runTimeError1()
    _()
end

local function runTimeError2()
    local a, b = "a", "b"
    print(a + b)
end

-- local ok, result = xpcall(runTimeError1, err)
-- if not ok then error(result) end

local ok, result = xpcall(runTimeError2, err)
if not ok then error(result) end</code></pre>

The error handler is `err()` in lines 2-21.
- We are adding a suggestion to deal with some errors common for LSL scripters.
- We look if the error message contains any of the text of the suggestions in lines 14-17. We add the suggestion and the line in the script.
- We are using `xpcall()` to call two functions with runtime errors, in line 32 or 35.

<pre class="language-slua line-numbers"><code class="language-slua">-- xpcall()
local function funcWithError()
    _()
end

local function errHandlerWithError(err)
    print(err)
    _()
end

print(xpcall(funcWithError, errHandlerWithError))
--> lua_script:3: attempt to call a nil value
--> false    error in error handling</code></pre>

It could happen that there is also an error in the error handler function that we pass to `xpcall()`.

When the error is raised in the handler the error message is always "error in error handling". The real error message is lost.
- The handler has a predefined error message to avoid confusion with errors in the function.
- If the error is "error in error handling" it comes from the handler, any other message comes from the function.
  - Unless we have used `error("error in error handling")` in the function, which we shouldn't do.

In the script we have the function and the error handler, both have a `_()` that throws an "attempt to call a nil value".
- The `_` is an undefined variable, with a value of `nil`, and we are trying to call it as a function. It's the shortest way to get an error.

The message in line 13 comes from `print()` in line 8, in line 14 from `print()` in line 12.


### Type of the error message

<pre class="language-slua line-numbers"><code class="language-slua">-- error() message type
local function funcError()
    error(vector(1, 2, 3))
end

funcError()
--> runtime error: Unknown runtime error  -- (no traceback)</code></pre>

The message that we use in `error()` can be of any SLua data type.
- We are using a vector in this example in line 3.

If the error is intercepted with `pcall()` the message returned will have the same type, in this case it would be a vector.
- We can use this for structured error handling, throwing a table that, when caught by `pcall()` or `xpcall()`, the caller can inspect.

But if the error is not intercepted and the message is not a string or a number (that can be automatically coerced to a string) it will print "Unknown runtime error" and nothing else, no traceback.
- If we get an "Unknown runtime error", it is because we have used a non-string / non-number as the error message, perhaps by mistake.

### Coroutines

Errors raised inside a coroutine do not automatically crash the main program. Instead, the coroutine stops and changes to the "dead" state, and the error can be caught and handled.

When we call `coroutine.resume(co, ...)`, it behaves like a `pcall()`:
- returns `true, result` if successful
- returns `false, errorMessage` if an error occurred inside the coroutine

So, like `pcall()`, we always need to check the first return value to know if the coroutine failed.

We can use `debug.info()` or `debug.traceback()` to get info from the coroutine when it has crashed. It does not unwind its stack (unless `coroutine.close(co)` is called). We can inspect it from the outside by passing the coroutine as the first argument.

<pre class="language-slua line-numbers"><code class="language-slua">-- debug coroutine
local function funcCoroError()
    _()
end

local co = coroutine.create(funcCoroError)

local ok, err = coroutine.resume(co)
if not ok then
    print(debug.traceback(co, err))
    print(debug.info(co, 1, "nl"))
end

-- lua_script:3: attempt to call a nil value
-- lua_script:3 function funcCoroError</code></pre>

We can use `pcall()` or `xpcall()` in the coroutine to catch the errors before the coroutine crashes.

### Asserting coroutines

<pre class="language-slua line-numbers"><code class="language-slua">--  assert() coroutine
local function funcCoroError()
    _()
end

local co = coroutine.create(funcCoroError)

assert(coroutine.resume(co))
--> lua_script:8: lua_script:3: attempt to call a nil value</code></pre>

We have seen before that coroutines don't crash, we need to check their return values to know if there has been an error (unless we use `coroutine.wrap()` that propagates errors to the caller).
- If we don't check for errors and the coroutine unexpectedly crashes we will not know it.

A quick solution, if we don't expect errors to handle, and want to be sure not to miss any, is to use `assert()` as in line 8.
- In the error message in line 9, "lua_script:8:" comes from `assert()`, line 8, and "lua_script:3: attempt to call a nil value" is the error message returned to `assert()` from the error `_()`, line 3.

If we want the yielded/returned values from the coroutine we can use:  
	<code class="language-slua">local _, val1, val2, val3 = assert(coroutine.resume(co))</code>  
or  
	<code class="language-slua">local val1, val2, val3 = select(2, assert(coroutine.resume(co)))</code>  

### Messages in the debug window from LL functions

For instance, reading a notecard that doesn't exist:
<pre class="language-slua line-numbers"><code class="language-slua">-- LL error
print(pcall(ll.GetNumberOfNotecardLines, "test"))
--> true    3fdbb8cc-90da-111a-8e3e-03d6d9f71f9f  -- (query id for dataserver)
-- debug window: Could not find notecard 'test'.</code></pre>

Distinguishing runtime errors vs. simulator warnings:
- Invalid arguments/types passed to an ll.* function (like passing a string where a vector is expected) do raise a Luau runtime error that `pcall()` catches.
- Simulator-side warnings/debug messages (like a missing notecard in `ll.GetNotecardLine()`) cannot be caught by `pcall()`.

The simulator warnings go to the debug window and `pcall()` returns true and the return value from the function, in this case the query id.

### Yieldability

In SLua, yielding is the act of pausing a running function (a coroutine) so that it can be resumed later. This is done via `coroutine.yield()`.

Yielding is restricted in certain contexts. If we try to yield in these places, we will get an “attempt to yield across metamethod/C-call boundary” error.

The technical reason for the “C-Call Boundary” limitation is that SLua is a scripting language embedded within a C++ engine.
- When SLua code runs, it uses a SLua stack, which can be easily paused and resumed.
- However, when a SLua script calls a built-in C++ function (such as a metamethod), and that C++ function calls back into SLua (our function for the metamethod), a C++ stack frame is created.
- Unlike SLua, C++ cannot simply “pause” and “resume” its execution state mid-function. Therefore, SLua forbids yielding whenever there is a C++ function active in the middle of the call stack.

In SL, scripts must yield regularly to avoid using more runtime than the time slice assigned to them.

If we execute a long process in a place that can’t yield (like a function within a metamethod), the script exceeds its allotted running time, and the scheduler will force it to stop, resulting in a “Failed to perform mandatory yield” error.

Not yieldable places are:
- metamethods (except `__iter` and `__tojson`): we need to optimize the code and avoid using LL functions that call the simulator.
- the `xpcall()` handler (`pcall()` and the main function passed to `xpcall()` are yieldable).

Metamethods are not yieldable, "attempt to yield across metamethod/C-call boundary":
<pre class="language-slua line-numbers"><code class="language-slua">-- Yieldability
local t = setmetatable({}, {
    __index = function()
        print("yieldable: ", coroutine.isyieldable())
        coroutine.yield()
    end
})

print(coroutine.resume(coroutine.create(function()
    print(t.test)
end)))
--> yieldable: false
--> false    attempt to yield across metamethod/C-call boundary</code></pre>

In this example we try to yield from a coroutine inside a metamethod.
- In line 4, coroutine.isyieldable() returns a boolean, `true` if we can yield at this point, `false` if we can't.
- We use `coroutine.yield()`, line 5, in the `__index` metamethod.
- It's not allowed and we get an "attempt to yield across metamethod/C-call boundary" error.

Remember that, since it happens inside a coroutine, the script doesn't crash. It returns false and the error message that we print in line 9.

Metamethods are not yieldable, "Failed to perform mandatory yield":
<pre class="language-slua line-numbers"><code class="language-slua">-- Yieldability
local t = setmetatable({}, {
    __index = function()
        print("yieldable: ", coroutine.isyieldable())
        -- slow function that exceeds the time slice
        ll.SetText("test", vector(1, 1, 1), 1)
    end
})
print(t.test)
--> yieldable: false
--> runtime error: Failed to perform mandatory yield</code></pre>

In this example we use a slow LL function inside a metamethod.
- We use `coroutine.isyieldable()` again. It also works in the main thread, not only in coroutines.
- In line 6, `ll.SetText()` is too slow and exceeds the running time assigned. The VM detects that the script is taking too long, and forces it to stop, crashing with a "Failed to perform mandatory yield" error. 

`xpcall()` handlers are not yieldable, "Failed to perform mandatory yield":
<pre class="language-slua line-numbers"><code class="language-slua">-- Yieldability
local function funcWithError()
    _()
end

local function errHandlerWithError(err)
    ll.SetText(err, vector.one, 1)
end

print(xpcall(funcWithError, errHandlerWithError))
--> false    error in error handling</code></pre>

We use `ll.SetText()` again, in line 7, to exceed the scripting time.

Remember that an error in the `xpcall()` handler always returns "error in error handling". The real error is "Failed to perform mandatory yield".

### Summary

##### Error handling and assertion functions:

**`pcall(functionToRun, ...)`**
- Runs a function in protected mode so an error will not crash the script. Returns `true` followed by the function's return values on success, or `false` followed by the error message on failure.

**`xpcall(functionToRun, errHandler, ...)`**
- Like `pcall()`, but calls `errHandler(err)` when an error occurs before the call stack unwinds, allowing `debug.info()` and `debug.traceback()` to inspect the context of the error. Returns `true` and all return values on success, or `false` and only the first return value of `errHandler` on failure. If an error happens inside `errHandler`, the message is always "error in error handling".

**`error(message [, level])`**
- Manually raises an error and aborts the current function. `message` can be any SLua type (though uncaught non-string/non-number errors display "Unknown runtime error"). The optional `level` sets which call stack level is blamed (defaults to 1; 2 blames the caller; 0 omits the "lua_script:line:" prefix).

**`assert(condition [, errorMessage])`**
- Checks whether condition is truthy (not `false` or `nil`). On success, returns all arguments passed to it; on failure, raises an error with `errorMessage` (defaulting to "assertion failed!").

##### Debugging and stack inspection functions:

**`debug.info(levelOrFunc, options)`**
- Returns details about a function at a call stack level or a direct function reference, depending on the characters in `options`:
  - "n" : function name, or "".
  - "l" : line number.
  - "s" : "lua_script" or "[C]".
  - "f" : function reference.
  - "a" : fixed parameter count and a boolean indicating variadic ... parameters.

**`debug.traceback([co,] [message] [, level])`**
- Returns a string with the call stack traceback for the current thread, or for another coroutine if `co` is passed as the first argument. Optionally prepends `message` and starts tracing from stack level (defaults to 1).
