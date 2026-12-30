---
layout: default
title: Metatables
---

## METATABLES

In SLua, a metatable is a table that can change the behavior of another table.
- It acts like a "rule book" that tells SLua what to do when something happens, like trying to read or write a field that doesn't exist.
- When we create a table, we can assign a metatable to it. This metatable defines how the table will behave in different situations.
- A metatable isn't a special data type, it's just a regular table that works as a metatable once it is attached to another table.

A metatable has metamethods, which are functions or values stored inside the metatable.
- We can think of metamethods like events, but for tables.
- Metamethods run when something specific happens to a table, like accessing or writing to a key that doesn't exist.
- They also let us customize normal operations on a table, like arithmetic operators.

Just like events let us react to what happens in the world, metatables let us react to operations on tables using metamethods.
- And also like events, metamethods are already predefined, we can't create new ones.
- All metamethod names start with `__` (double underscore). We could start our variable names with `__`, but the best practice is not to do it.

Let's start with two of the more commonly used metamethods: `__index` and `__newindex`.

**`__index`**
- It controls what happens when we try to read a key that doesn’t exist in a table.
- It acts like a backup or a fallback: if SLua doesn’t find the key in the table itself, it checks `__index` to see where to look next.
- We can think of `__index` like an event "on_missing_key".
- With `__index` we can use:
  - a function (`function(t, key)`): to provide default values or dynamically compute values when needed. SLua passes the table `t` and the missing `key` to it, and uses whatever the function returns.
  - a table: to look for the value in another table.
- Assigning something that can't be indexed (like a number or boolean) will cause a runtime error.

**`__newindex`**
- It controls what happens when we try to assign a value to a key that doesn’t exist in a table.
- `__newindex` would be like an event "on_new_key".
- If we assign a table to `__newindex`, the value will be written to this table.
- If it is defined as a function (`function(t, key, value)`) in the metatable, SLua doesn't store the value in the table directly, but calls the function with the table `t`, the missing `key`, and the `value`, letting us intercept or redirect that write.

Reviewing:
- `__index` is called when we READ a key that doesn't exist in the table.
- `__newindex` is called when we WRITE a key that doesn't exist in the table.

To make SLua call metamethods like `__index` or `__newindex` when something happens to a table, we need to attach a metatable to it.

We do this using the global function `setmetatable()` :
- <code class="language-slua">setmetatable( myTab, myMetatab )</code>
- Whenever we try to access `myTab` in a way that triggers a metamethod, SLua will look inside `myMetatab` to see how to handle it.
- Reviewing:
  - `myTab` holds our regular data.
  - `myMetatab` holds special behavior.
  - `setmetatable()` links them together.
- You will also often see the metatable written directly inline as an anonymous table:
  - <code class="language-slua">setmetatable( myTab, { __index = ... } )</code>
 
Why use two separate tables instead of putting `__index` directly inside `myTab`?
- Because `__index` is a key like any other, and it would get mixed in with our data.
- It would show up when looping over the table with `pairs()`, and if our data ever happened to use a key named `__index`, the script could break.
- Keeping data in `myTab` and metamethods in `myMetatab` keeps them cleanly separated. *(A table can technically be its own metatable, `setmetatable(t, t)`, and sometimes that is convenient, but usually keeping them separate is better.)*

Here are **Parts 2, 3, and 4**, rewritten to match the style of your existing documentation—with the Section 1 redundancies, class comments, and `uuid` digression removed, the syntax typos fixed, and the `(Viewing lines ...)` markers kept in place.

---

### Parameters by name and default values

<pre class="language-slua line-numbers"><code class="language-slua">-- params default one by one
local function rezzing(params)
    params.pos = params.pos or ll.GetPos() + vector(10, 10, 10)
    params.rot = params.rot or ZERO_ROTATION
    params.size = params.size or vector(1, 1, 1)
    -- and more parameters
    
    -- do things and rezz a new object using params[paramName]
end</code></pre>

Let's look at a common pattern: using a table to pass named parameters to a function, such as a function that rezzes an object.
- Here we only have 3 parameters as an example, but a real function could easily have 20 or more, meaning 20 or more lines just to assign default values.
- Using `or` also has a subtle bug: if a parameter is a boolean and the caller passes `false`, `false or true` will wrongly overwrite it with `true`.

A cleaner starting point is to put all default values in a separate `defaults` table, and then connect it to `params`. First, let's see two ways to do that without metatables.

<pre class="language-slua line-numbers"><code class="language-slua">-- option 1: defaults table and loop for
local function rezzing(params)
    local defaults = { pos = ll.GetPos() + vector(10, 10, 10), rot = ZERO_ROTATION, size = vector(1, 1, 1) }  -- and more parameters

    for k, v in defaults do
        if params[k] == nil then
            params[k] = v
        end
    end

    -- do things and rezz a new object using params[paramName]
end</code></pre>

**Option 1** : Use a `for` loop to copy any missing default values into `params`.
- Notice we check <code class="language-slua">if params[k] == nil then</code> instead of <code class="language-slua">if not params[k] then</code>, so a caller passing `false` keeps `false`.
- This works, though it modifies the `params` table passed into the function by copying every missing default into it up front.

<pre class="language-slua line-numbers"><code class="language-slua">-- option 2: defaults table and function
local function rezzing(params)
    local defaults = { pos = ll.GetPos() + vector(10, 10, 10), rot = ZERO_ROTATION, size = vector(1, 1, 1) }  -- and more parameters

    local function P(paramName)
        return if params[paramName] == nil then
            defaults[paramName]
        else
            params[paramName]
    end

    -- do things and rezz a new object using P(paramName)
end</code></pre>

**Option 2** : Avoid copying altogether by using a helper function `P()` that checks `params` first and falls back to `defaults` only when a key is `nil` 
- This avoids the loop and keeps `params` clean, but now we can't read `params.size` or `params["size"]` normally, we have to wrap every parameter lookup in `P("size")`, which is awkward and repetitive.

What we want is the fallback rule—*"if it's missing in `params`, look in `defaults`"*, while still reading `params` normally. That is what `__index` does.

<pre class="language-slua line-numbers"><code class="language-slua">-- option 3: defaults table and a metatable
local function rezzing(params)
    local defaults = { pos = ll.GetPos() + vector(10, 10, 10), rot = ZERO_ROTATION, size = vector(1, 1, 1) }  -- and more parameters

    local linkTable = {
        __index = defaults
    }
    setmetatable(params, linkTable)

    -- do things and rezz a new object using params[paramName]
end</code></pre>

**Option 3** : Use a metatable with `__index = defaults`.
- When we read a key from `params` that wasn't passed, for example, calling <code class="language-slua">rezzing({ pos = vector(10, 10, 10), rot = rotation(1, 1, 1, 1) })</code> without a `size`, `params["size"]` doesn't exist.
- `__index` triggers and SLua reads `defaults["size"]` instead. If the key isn't in `defaults` either, we get `nil`.
- Because `__index` only fires when a key is `nil`, passing `false` works properly automatically, and we don't need any `for` loop or `P()` wrapper.
- We can also skip the `linkTable` variable and pass the metatable inline:
  - <code class="language-slua">setmetatable(params, { __index = defaults })</code>
- Keep two details in mind:
  - Unlike the `for` loop, looping over `params` will only iterate the keys actually passed to the function, not the fallback keys in `defaults`.
  - You might assume the `for` loop is faster because later lookups don't go through `__index`, and each individual read is more direct, but SLua table accesses are very fast, so it would take a huge number of reads inside the function to outweigh the cost of running the loop upfront.

### Checking in several tables

<pre class="language-slua line-numbers"><code class="language-slua">-- checking people in several tables

-- tables with people in each one
local staff = { [uuid("0f16c0e1-384e-4b5f-b7ce-886dda3bce41")] = "suzannalinn" }
local friends = { [uuid("ebff743c-5e47-400a-8ea6-a3bdb417b457")] = "sungali" }
local vips = { [uuid("a1f62da5-dfab-4bfa-a918-75519517b753")] = "sungmanitu" }
local subscribers = { [uuid("552e76a0-8ed8-499f-ba2e-0ab1ba0fa018")] = "suzannalinn2" }

-- empty table
local allOfThem = {}

-- we need to add something here

function LLEvents.touch_start(events)
    if allOfThem[events[1]:getKey()] then
        -- do something
    else
        -- don't do it
    end
end</code></pre>

In this example we have 4 separate tables (`subscribers`, `vips`, `friends`, and `staff`) and an empty table `allOfThem`.
- In `touch_start`, we want to check if the toucher is in `allOfThem`, meaning in any of the 4 tables, without duplicating all the data into `allOfThem`.
- One option would be chaining metatables together:
  - <code class="language-slua">setmetatable(vips, { __index = subscribers })</code>
  - <code class="language-slua">setmetatable(friends, { __index = vips })</code>
  - <code class="language-slua">setmetatable(staff, { __index = friends })</code>
  - <code class="language-slua">setmetatable(allOfThem, { __index = staff })</code>
- That works for short chains, but it changes the behavior of the individual tables: looking up a key in `staff` would also return entries from `friends`, `vips`, and `subscribers`, which may not be what we want.

<pre class="language-slua line-numbers"><code class="language-slua">-- checking people in several tables

-- tables with people in each one
local staff = { [uuid("0f16c0e1-384e-4b5f-b7ce-886dda3bce41")] = "suzannalinn" }
local friends = { [uuid("ebff743c-5e47-400a-8ea6-a3bdb417b457")] = "sungali" }
local vips = { [uuid("a1f62da5-dfab-4bfa-a918-75519517b753")] = "sungmanitu" }
local subscribers = { [uuid("552e76a0-8ed8-499f-ba2e-0ab1ba0fa018")] = "suzannalinn2" }

-- empty table
local allOfThem = {}

setmetatable(allOfThem, {
    __index = function(t, k)
        return staff[k] or friends[k] or vips[k] or subscribers[k]
    end,
})

function LLEvents.touch_start(events)
    if allOfThem[events[1]:getKey()] then
        -- do something
    else
        -- don't do it
    end
end</code></pre>

A better approach is to assign a function to `__index` on `allOfThem` instead of chaining tables.
- When a key is missing in `allOfThem`, SLua calls our `__index` function with `(t, k)`—where `t` is `allOfThem` and `k` is the key we are looking up (the toucher's UUID).
- In this example we don't need `t`, because the metatable is only used on `allOfThem`. (It becomes important in the next section when one metatable is shared across multiple tables.)
- The function checks each of the 4 tables in turn and returns the matching value, or `nil` if the key isn't in any of them.
- In `touch_start`, we can now read and print the toucher's name directly:
  - <code class="language-slua">print(allOfThem[events[1]:getKey()])</code>

### Debugging missing keys

<pre class="language-slua line-numbers"><code class="language-slua">-- WRONG!!!
-- debugging with metatables
local DEBUG = {}  -- set to nil to stop debugging

local debugCheckNils = {
    __index = function (t, k)
        if t[k] == nil then
            if DEBUG then print(`Warning: nil in table {DEBUG[t]} key {k}`) end
        end
    end
}

local myTab = { 1, 2, 3, 4, 5 }

if DEBUG then
    DEBUG[myTab] = "myTab"
    setmetatable(myTab, debugCheckNils)
end</code></pre>

Sometimes we expect every key we read from a table to exist, and getting `nil` means there is a bug (such as a misspelled key).
- Here we use `__index` to print a warning message whenever a missing key is read.
- We store the metatable in a named variable, `debugCheckNils`, so we can attach the same metatable to several tables while debugging:
  - <code class="language-slua">setmetatable(myTab, debugCheckNils)</code>
- Because `debugCheckNils` can be shared across multiple tables, the parameter `t` tells us which table triggered `__index`.

However, `t` is a reference to the table, not its variable name, and there is no built-in way to get a table's name, because a table can have multiple variable names pointing to it, or none at all.
- To solve this, we store the names in a `DEBUG` table using the table reference itself as the key:
  - <code class="language-slua">DEBUG[myTab] = "myTab"</code>

When we run this first version, though, it fails with a **`stack overflow`** runtime error.

Because there is a tricky thing there. In fact there are two, but let's go for the first one:

<pre class="language-slua line-numbers"><code class="language-slua">-- debugging with metatables (working one)
local DEBUG = {}  -- set to nil to stop debugging

local debugCheckNils = {
    __index = function (t, k)
        -- if t[k] == nil then
        if rawget(t, k) == nil then
            if DEBUG then print(`Warning: nil in table {DEBUG[t]} key {k}`) end
        end
    end
}

local myTab = { 1, 2, 3, 4, 5 }

if DEBUG then
    DEBUG[myTab] = "myTab"
    setmetatable(myTab, debugCheckNils)
end</code></pre>

Why does it crash?
- Inside `__index`, checking `t[k]` tries to read the missing key `k` from `t`, which triggers `__index` again, which reads `t[k]` again, causing infinite recursion until the stack overflows.
- To read from `t` without triggering `__index`, we use `rawget()`:
  - <code class="language-slua">if rawget(t, k) == nil then</code>

But there is still something else:

<pre class="language-slua line-numbers"><code class="language-slua">-- debugging with metatables (better one)
local DEBUG = {}  -- set to nil to stop debugging

local debugCheckNils = {
    __index = function (t, k)
        -- if t[k] == nil then
        -- if rawget(t, k) == nil then
        if DEBUG then print(`Warning: nil in table {DEBUG[t]} key {k}`) end
        -- end
    end
}

local myTab = { 1, 2, 3, 4, 5 }

if DEBUG then
    DEBUG[myTab] = "myTab"
    setmetatable(myTab, debugCheckNils)
end</code></pre>

`__index` is only called when a key is already `nil`.
- That means we don't need the `if rawget(t, k) == nil` check at all.
- If SLua enters `__index`, the key is guaranteed to be missing, so we can just print the warning directly.
- Still, `rawget()` is good to keep in mind for situations where we do need to inspect a table inside a metamethod without triggering `__index` again.

### A constant (read-only) table

Let's use a metatable to make a table to be read-only, like this enumeration of seasons:
- <code class="language-slua">SEASONS = { WINTER = 1, SPRING = 2, SUMMER = 3, AUTUMN = 4 }</code>

We can use `__newindex` to avoid more keys being added.

But there aren't metamethods called when a key is modified or deleted (`__newindex` only fires when a key is missing; if the key already exists in the table, SLua updates or deletes it directly without asking the metatable). We will need to be more creative.

The only table that will call `__newindex` whatever we do to change its data is the empty table, `{}`.

<pre class="language-slua line-numbers"><code class="language-slua">-- constant table 1
local function constantTable(data)
    local mt = {
        __index = data,
        __newindex = function(t, key, value)
            print("Not allowed")
        end
    }
    return setmetatable({}, mt)
end

local SEASONS = constantTable{ WINTER = 1, SPRING = 2, SUMMER =3, AUTUMN = 4 }

SEASONS["WINTER"] = 5  --> Not allowed
SEASONS["WINTER"] = nil  --> Not allowed
SEASONS["DUSKHOLLOW"] = 5   --> Not allowed
print(SEASONS.WINTER)  --> 1</code></pre>

Let's start in line 12.
- We are making a table `SEASONS`, with our function `constantTable()` that returns a read-only table.
- `SEASONS` has an enumeration of the seasons, and the script can't modify it, as we can see in the tests in lines 14-17.

By the way, do you see anything strange in line 12?
- We always call a function with the parameters between parentheses, and there are no `()` here.
- In the case that the function has only one parameter that is a table literal, the parentheses are not needed.
- This is done for a cleaner look, to avoid `({` and `})`. It's optional, you can write it with parentheses if you prefer.

Now let's see `constantTable()`, lines 2-10
- We are creating the metatable, with the name `mt` and assigning it in line 9.
- But we are not assigning it to `data`, the table that has the seasons.
- We are assigning the metatable to a new, empty, table, and returning this empty table with the metatable linked to it.
- This means that `SEASONS` is an empty table.
- Being empty, any key that we write to it will call `__newindex`, lines 5-7, which is a function that prints a message.

But we need to read the values of SEASONS, and it is empty.
- We solve it with `__index`, in line 4, that is the table `data`.
- When we read any key from `SEASONS`, `__index` will be called, and the value will be read from the table `data`.
- Note that because we passed the table literal directly to `constantTable{...}` without storing it in a variable first, nothing outside the function holds a reference to data. Once it is created, the only way to access it is through `SEASONS`.
- We can't bypass the read only feature by writing directly to it after `constantTable()` is called.

The table `SEASONS` is the empty table that we return in line 9 with the metatable added to it.
- `constantTable()` returns an empty table, that will stay empty, with its metatable that indexes it to the data that we have passed to the function.
- The objective is to have a table that can't be modified.

Let's look at an improved version of it:

<pre class="language-slua line-numbers"><code class="language-slua">-- constant table 2
local function constantTable(data)
    local mt = {
        __index = data,
        __newindex = function(t, key, value)
            if value == nil then
              if data[key] ~= nil then
                print(`Not allowed to delete key {key} ({data[key]})`)
              end
            else
              if data[key] ~= nil then
                print(`Not allowed to set key {key} ({data[key]}) to {value}`)
              else
                print(`Not allowed to add key {key} ({data[key]}) with {value}`)
              end
            end
        end,
        __metatable = "Not allowed to access the metatable"
    }
    return setmetatable({}, mt)
end

local SEASONS = constantTable{ WINTER = 1, SPRING = 2, SUMMER =3, AUTUMN = 4 }

SEASONS["WINTER"] = 5  --> Not allowed to set key WINTER (1) to 5
SEASONS["WINTER"] = nil  --> Not allowed to delete key WINTER (1)
SEASONS["DUSKHOLLOW"] = 5   --> Not allowed to add key DUSKHOLLOW (nil) with 5
print(SEASONS.WINTER)  --> 1

--[[ without __metatable
local datatab = getmetatable(SEASONS).__index
datatab.WINTER = 5
print(SEASONS.WINTER)  --> 5
]]

print(getmetatable(SEASONS))  --> Not allowed to access the metatable</code></pre>

Now `__newindex`, lines 5-17 is more talkative.
- We check if the key exists, and what is the value, to see what is intended to be done and write a suitable message.
- We can see the tests in lines 23-28.

And the previous script had a problem. We still could find a way to modify the table.

With the global function `getmetatable()` and the key `__index`, we can get the table with the data:
- <code class="language-slua">datatab = getmetatable(SEASONS).__index</code>
- `datatab`, with the seasons data, has no metatable (the metatable is linked to the empty table that we return in line 20) and we can modify it, as we can see in the tests in lines 31-33.
- The lines are commented in the script because we have already solved it.

In line 18 we are using another metamethod: `__metatable`.
- `__metatable` is accesses by `getmetatable()`, and `getmetatable()` returns, instead of the metatable, whatever is assigned to `__metatable`.
- if `__metatable` is set the metatable is blocked, calling `setmetatable(SEASONS, ...)` to overwrite or remove the metatable will throw an error.

We can see it in line 36. It's a string, so if we try to get `__index` from it, we will get `nil`.

### An extended table with more functions

<pre class="language-slua line-numbers"><code class="language-slua">-- extended table 1
local function xTable(data)
  local mt = {
    __index = table
  }
  return setmetatable(data, mt)
end

local fruits = xTable{ "apple", "banana", "lemon", "orange" }
fruits.insert(fruits, "pear")
fruits:insert("melon")
print( #fruits, fruits:unpack() )   --> 6    apple    banana    lemon    orange    pear    melon</code></pre>

We know that we can't do this:
- <code class="language-slua">myTab.insert(123)  -- WRONG!!!</code>  
And we need this:
- <code class="language-slua">table.insert(myTab, 123)</code>  
Let's see how to improve it.

Here we have our function `xTable()`, that returns a table that allows us to use `myTab.function()`.
- The metatable, lines 3-5, has the metamethod `__index`.
- If we use a key that doesn't exist in our table, in this case library table functions like `table.insert()`, it will look in the table `table`, which is the library `table` with the table functions.
- In line 6 we return the same table that we have received as parameter, with the fruits.
- In this case `fruits` has the data. If we read a fruit, it will come from `fruits`. If we call a table function, it will come from `table`.

And now we can do:
- <code class="language-slua">fruits.insert(fruits, "pear")</code>  
which is not much improvement, we still need to use `fruits` as parameter.

There is a better way:
- <code class="language-slua">fruits:insert("melon")</code>  
with `:` (colon) instead of `.` (point).

The : (colon) tells SLua to add fruits as the first parameter when calling the function:
- <code class="language-slua">something:someFunction(someParam)</code>   ==>>  <code class="language-slua">something.someFunction(something,someParam)</code>

We can do it a bit more complete:

<pre class="language-slua line-numbers"><code class="language-slua">-- extended table 2
local TABLE_TYPES = { ARRAY = 1, DICT = 2, MIX = 3 }

local function xTable(data)

  local fn = {
      
    length = function(t)
      local count = 0
      for _ in pairs(t) do
        count = count + 1
      end
      return count
    end,
    
    tableType = function(t)
      local arrayLen = #t
      local dictLen = t:length()
      if arrayLen == dictLen then
        return TABLE_TYPES.ARRAY
      elseif arrayLen == 0 then
        return TABLE_TYPES.DICT
      else
        return TABLE_TYPES.MIX
      end
    end
    
  }
  
  local mt = {
      
    __index = function(t,k)
      if fn[k] then
        return fn[k]
      else
        return table[k]
      end
    end
    
  }
  
  return setmetatable(data, mt)
end

local fruits = xTable{ "apple", "banana", "lemon", "orange" }

fruits.insert(fruits, "pear")
fruits:insert("melon")

print(fruits:length())  --> 6
print(fruits:tableType())  --> 1

fruits["key111"] = 111

print(fruits:length())  --> 7
print(fruits:tableType())  --> 3</code></pre>

We have added a table, with the name fn, with two functions.
- The function `length`, lines 8-14, that returns the length of the table.
  - We use `pairs()` in the `for` loop, that works for any table.
- And another function `tableType`, lines 16-26, that returns a type in the `TABLE_TYPES` in line 2.
  - We use our function `length` and the operator # to compare lengths and find out if the table is an array, a dictionary, or a mix of both.

Now the functions in the extended table can come from our table of functions `fn`, or from the library `table`.
- We need to return the right function in `__index`.
- Now `__index` can't be a table, and we use a function, lines 32-38.
- If the function exists in `fn`, we return it, otherwise we return the function from `table`. If the function doesn't exist in any of them, it will return `nil`.

And a final improvement:

<pre class="language-slua line-numbers"><code class="language-slua">-- extended table 3
local TABLE_TYPES = { ARRAY = 1, DICT = 2, MIX = 3 }

local function xTable(data)

  local fn = {
      
    length = function(t)
      local count = 0
      for _ in pairs(t) do
        count += 1
      end
      return count
    end,
    
    tableType = function(t)
      -- local arrayLen = #t
      -- local dictLen = t:length()
      local arrayLen = rawlen(t)
      local dictLen = #t
      if arrayLen == dictLen then
        return TABLE_TYPES.ARRAY
      elseif arrayLen == 0 then
        return TABLE_TYPES.DICT
      else
        return TABLE_TYPES.MIX
      end
    end
    
  }
  
  local mt = {
      
    __index = function(t,k)
      if fn[k] then
        return fn[k]
      else
        return table[k]
      end
    end,
    
    __len = function(t)
        return t:length()
    end
    
  }
  
  return setmetatable(data, mt)
end

local fruits = xTable{ "apple", "banana", "lemon", "orange" }

fruits.insert(fruits, "pear")
fruits:insert("melon")

print(fruits:length())  --> 6
print(#fruits)  --> 6
print(fruits:tableType())  --> 1

fruits["key111"] = 111

print(fruits:length())  --> 7
print(#fruits)  --> 7
print(fruits:tableType())  --> 3</code></pre>

Instead of `:length()` we could use `#`.

There is a metamethod for it, `__len`, that is called when we use `#` with the table.
- We have added it in the metatable, in lines 42-44. We call our function `length()` and return its value.
- The operator `#` will return this length as the length of the table.

But now our function `tableType()` is not working, it always says that the table is an array. Why?

Because `tableType()` uses `#` to get the length of an array table to compare it with `length()`:
- <code class="language-slua">arrayLen = #t</code> and <code class="language-slua">dictLen = t:length()</code>  
Now both are the same, because `#` calls `length()`.

We solve it using the function `rawlen()` in line 19.
- `rawlen()` returns the length of the table without calling `__len`.
- And, we use `#` in line 20, that now is calling `length()`.

SLua has these "raw*" functions:
- **`rawset(t, k ,v)`** : to set a value without triggering `__newindex`.
- **`rawget(t, k)`** : to get a value without triggering `__index`.
- **`rawlen(t)`** : to get the length of the table without triggering `__len`.

Usually we use the raw* functions inside metamethods, not outside of them, to work with values directly, or to avoid infinite recursion (calling the metamethod over and over in a loop until the script fails with a `stack overflow` error).

### Custom operators: a `Time` type

Metatables don't just handle missing keys, they also let us define how a table behaves with arithmetic operators, comparisons, and `tostring()`.

Let's build a `Time` type that parses strings like `"1:40"` or `"1:05:00"`, lets us add, subtract, and compare times directly, and formats them back nicely when printed.

<pre class="language-slua line-numbers"><code class="language-slua">-- time with operators
local mt = {}

local function Time(value)
    local total = 0
    if type(value) == "number" then
        total = value
    else
        for _, part in string.split(value, ":") do
            total = total * 60 + (tonumber(part) or 0)
        end
    end
    return setmetatable({ seconds = total }, mt)
end

mt.__add = function(a, b)
    return Time(a.seconds + b.seconds)
end

mt.__sub = function(a, b)
    return Time(math.max(0, a.seconds - b.seconds))
end

mt.__eq = function(a, b)
    return a.seconds == b.seconds
end

mt.__lt = function(a, b)
    return a.seconds < b.seconds
end

mt.__tostring = function(t)
    local h = t.seconds // 3600
    local m = (t.seconds % 3600) // 60
    local s = t.seconds % 60
    return if h > 0
        then string.format("%d:%02d:%02d", h, m, s)
        else string.format("%d:%02d", m, s)
end

local t1 = Time("1:40")
local t2 = Time("0:30")
local t3 = Time("1:05:00")

print(t1 + t2)                        --> 2:10
print(Time("45:00") + Time("20:00"))  --> 1:05:00
print(t3 - t1)                        --> 1:03:20
print(t2 < t1)                        --> true
print(Time("0:01:40") == t1)          --> true

local times = {
    Time("1:05:00"),
    Time("0:30"),
    Time("12:15"),
    Time("1:40"),
    Time("0:02:00"),
}

table.sort(times)

print(table.unpack(times))  --> 0:30    1:40    2:00    12:15    1:05:00</code></pre>

Let's look at how the pieces fit together:
- In line 2 we create an empty metatable `mt`, and in line 13 `Time()` attaches it to a new table holding `{ seconds = total }`.
- Notice that `mt` is declared above `Time()`, while its metamethods are added below `Time()` (lines 16–39). That's because `Time()` needs `mt` to exist, and `__add` and `__sub` need `Time()` to exist so they can return new `Time` objects.
- `Time()` accepts either a string like `"1:05:00"` (converting hours, minutes, and seconds into total seconds in lines 9–11) or a number of seconds directly (lines 6–7), which `__add` and `__sub` pass to it.

Now let's look at the metamethods we added to `mt`:
- **`__add`** (lines 16–18) and **`__sub`** (lines 20–22) handle `+` and `-`. They return a new `Time` table instead of a plain number, so we can keep working with the result as a `Time` (like in lines 45–47). In `__sub`, `math.max(0, ...)` prevents negative times.
- **`__eq`** (lines 24–26) handles `==` (and `~=`, which automatically negates `__eq`). Without `__eq`, <code class="language-slua">Time("0:01:40") == t1</code> in line 49 would be `false`, because by default SLua only considers two tables equal if they are the exact same table reference.
- **`__lt`** (lines 28–30) handles `<` (and `>`, by swapping the two operands).
  - Defining `__lt` also makes `table.sort(times)` in line 59 work automatically: `table.sort()` uses `<` internally, so it can now sort a list of `Time` tables from shortest to longest without needing a custom sort function.
- **`__tostring`** (lines 32–39) tells SLua how to turn our table into text whenever `tostring()`, `print()`, or string interpolation is used.
  - Because `print()` calls `tostring()` on every value it prints, lines 45–47 and line 61 display clean formatted times like `2:10` and `1:05:00` instead of a table address.

### Advanced SL example: Linkset Data as a table

In this final example, we combine several metamethods (`__index`, `__newindex`, `__len`, and `__iter`) with the **empty proxy table** pattern from `constantTable` to make Second Life's Linkset Data behave just like a normal SLua table.

Instead of calling `ll.LinksetDataRead()`, `ll.LinksetDataWrite()`, and `ll.LinksetDataDelete()` everywhere in a script, we can read, write, count, delete, and loop over Linkset Data keys using standard table syntax.

<pre class="language-slua line-numbers"><code class="language-slua">-- linkset data as a table
local function lsdTable(tableName)
    local prefix = if tableName and tableName ~= "" then `{tableName}_` else ""
    local BATCH_SIZE = 25

    local mt = {
        __index = function(t, key)
            local value = ll.LinksetDataRead(prefix .. tostring(key))
            return if value ~= "" then lljson.sldecode(value) else nil
        end,

        __newindex = function(t, key, value)
            local fullKey = prefix .. tostring(key)
            if value ~= nil then
                ll.LinksetDataWrite(fullKey, lljson.slencode(value))
            else
                ll.LinksetDataDelete(fullKey)
            end
        end,

        __len = function(t)
            return if prefix == ""
                then ll.LinksetDataCountKeys()
                else ll.LinksetDataCountFound("^" .. prefix)
        end,

        __iter = function(t)
            local start = 1
            local keys = {}
            local i = 0
            local done = false
            local prefixLen = #prefix

            return function()
                i += 1
                if i > #keys then
                    if done then
                        return nil
                    end

                    keys = if prefix == ""
                        then ll.LinksetDataListKeys(start, BATCH_SIZE)
                        else ll.LinksetDataFindKeys("^" .. prefix, start, BATCH_SIZE)

                    if #keys == 0 then
                        return nil
                    end

                    if #keys < BATCH_SIZE then
                        done = true
                    end

                    start += #keys
                    i = 1
                end

                local shortKey = string.sub(keys[i], prefixLen + 1)
                return shortKey, t[shortKey]
            end
        end
    }

    return setmetatable({}, mt)
end

local config  = lsdTable("config")
local players = lsdTable("players")
local root    = lsdTable()  -- optional: no prefix

config.channel = 42          -- stored in LSD as "config_channel"
players.SuzannaLinn = 250    -- stored in LSD as "players_SuzannaLinn"
players.RandomLinden = 100   -- stored in LSD as "players_RandomLinden"
root.version = "1.0"         -- stored in LSD as "version"

print(config.channel)        --> 42
print(players.SuzannaLinn)   --> 250

print(#config)               --> 1
print(#players)              --> 2
print(#root)                 --> 4 (assuming LSD started empty)

for name, score in players do
    print(name, score)
end
--> RandomLinden    100
--> SuzannaLinn    250

players.RandomLinden = nil   -- deletes "players_RandomLinden"
print(#players)              --> 1</code></pre>

Just like in `constantTable`, line 63 returns an empty table `{}` with our metatable attached.
- Because the proxy table itself always stays empty, nothing is ever stored in SLua memory inside `config`, `players`, or `root`.
- Every read always triggers `__index`, and every write, overwrite, or deletion (`= nil`) always triggers `__newindex`.

Here is what each part does:
- Namespaces via `prefix` (line 3): Passing a name like `"config"` or `"players"` (lines 66–67) prepends `"config_"` or `"players_"` to every Linkset Data key behind the scenes, letting us keep separate virtual tables inside the same Linkset Data. Leaving it empty (line 68) accesses all keys directly.
- `__index` (lines 7–10): Reads the key from Linkset Data and decodes it with `lljson.sldecode()`.
  - If the key doesn't exist, `ll.LinksetDataRead()` returns `""`, so we return `nil`.
  - Using `lljson.slencode()` / `lljson.sldecode()` preserves SLua types (numbers, booleans, tables, vectors, etc.), even an empty string `""` encodes as `'""'`, so it won't be confused with a missing key.
- `__newindex` (lines 12–19): When assigning a value, encodes it and writes it with `ll.LinksetDataWrite()`. When assigning `nil` (like in line 88), deletes the key with `ll.LinksetDataDelete()`.
- `__len` (lines 21–25): Lets us use `#config` or `#players` (lines 78–80, 89) to count how many keys belong to that prefix without loading them all into memory.
- `__iter` (lines 27–60): Lets us loop directly over a Linkset Data table with <code class="language-slua">for name, score in players do</code> (lines 82–84).
  - `__iter` returns a single stateful iterator function (lines 34–59) that remembers its position (`start`, `keys`, `i`, `done`) across loop steps, fetching Linkset Data keys in chunks of `BATCH_SIZE` (`25`).
  - For each key, line 57 strips the prefix back off and line 58 returns `shortKey, t[shortKey]`, where `t[shortKey]` triggers `__index` to fetch and decode the value.

We can write `__iter` much more cleanly using a coroutine:

<pre class="language-slua line-numbers"><code class="language-slua">-- linkset data as a table (with coroutine)
local function lsdTable(tableName)
    local prefix = if tableName and tableName ~= "" then `{tableName}_` else ""
    local BATCH_SIZE = 25

    local mt = {
        __index = function(t, key)
            local value = ll.LinksetDataRead(prefix .. tostring(key))
            return if value ~= "" then lljson.sldecode(value) else nil
        end,

        __newindex = function(t, key, value)
            local fullKey = prefix .. tostring(key)
            if value ~= nil then
                ll.LinksetDataWrite(fullKey, lljson.slencode(value))
            else
                ll.LinksetDataDelete(fullKey)
            end
        end,

        __len = function(t)
            return if prefix == ""
                then ll.LinksetDataCountKeys()
                else ll.LinksetDataCountFound("^" .. prefix)
        end,

        __iter = function(t)
            return coroutine.wrap(function()
                local start = 1
                repeat
                    local keys = if prefix == ""
                        then ll.LinksetDataListKeys(start, BATCH_SIZE)
                        else ll.LinksetDataFindKeys("^" .. prefix, start, BATCH_SIZE)

                    for _, fullKey in keys do
                        local shortKey = fullKey:sub(#prefix + 1)
                        coroutine.yield(shortKey, t[shortKey])
                    end

                    start += #keys
                until #keys < BATCH_SIZE
            end)
        end
    }

    return setmetatable({}, mt)
end

local config  = lsdTable("config")
local players = lsdTable("players")
local root    = lsdTable()  -- optional: no prefix

config.channel = 42          -- stored in LSD as "config_channel"
players.SuzannaLinn = 250    -- stored in LSD as "players_SuzannaLinn"
players.RandomLinden = 100   -- stored in LSD as "players_RandomLinden"
root.version = "1.0"         -- stored in LSD as "version"

print(config.channel)        --> 42
print(players.SuzannaLinn)   --> 250

print(#config)               --> 1
print(#players)              --> 2
print(#root)                 --> 4 (assuming LSD started empty)

for name, score in players do
    print(name, score)
end
--> RandomLinden    100
--> SuzannaLinn    250

players.RandomLinden = nil   -- deletes "players_RandomLinden"
print(#players)              --> 1</code></pre>

Only `__iter` (lines 27–43) has changed here:
- `coroutine.wrap()` (line 28) returns an iterator function, just like our closure did before, so `for name, score in players do` works identically.
- Instead of tracking `keys`, `i`, and `done` manually between calls, the function simply loops through each batch, pauses at `coroutine.yield(shortKey, t[shortKey])` (line 37) to pass the next pair to the `for` loop, and resumes right where it left off on the next step.
- When the `repeat ... until` loop ends (line 41), the coroutine finishes and the `for` loop stops.

### Summary

All metamethods are predefined keys starting with `__` (double underscore). Most hold a **function**, though a few accept a **table** or a **value/string**.

##### Table access & modification
- **`__index`** *(function `(t, key)` or table)*: Triggered when reading a key that doesn't exist (`nil`) in the table.
- **`__newindex`** *(function `(t, key, value)` or table)*: Triggered when assigning a value to a key that doesn't exist (`nil`) in the table.

##### Length
- **`__len`** *(function `(t)`)*: Triggered by the `#` length operator (`#t`).

##### iteration
- **`__iter`** *(function `(t)`)*: Triggered by generalized `for` loops (`for k, v in t do`). Should return an iterator function (such as a custom closure or next), optionally followed by a state value and an initial key (both default to nil if omitted).

##### Operators (arithmetic & concatenation)
- **`__add`** *(function `(left, right)`)*: Addition (`+`).
- **`__sub`** *(function `(left, right)`)*: Subtraction (`-`).
- **`__mul`** *(function `(left, right)`)*: Multiplication (`*`).
- **`__div`** *(function `(left, right)`)*: Division (`/`).
- **`__idiv`** *(function `(left, right)`)*: Floor division (`//`).
- **`__mod`** *(function `(left, right)`)*: Modulo (`%`).
- **`__pow`** *(function `(left, right)`)*: Exponentiation (`^`).
- **`__unm`** *(function `(t)`)*: Unary minus (`-t`).
- **`__concat`** *(function `(left, right)`)*: Concatenation (`..`).

##### Comparisons
- **`__eq`** *(function `(left, right)`)*: Equality (`==`, and automatically `~=` via `not (a == b)`).
- **`__lt`** *(function `(left, right)`)*: Less than (`<`, and automatically `>` by swapping operands).
- **`__le`** *(function `(left, right)`)*: Less than or equal (`<=`, and automatically `>=` by swapping operands).

Comparison metamethods only run if both operands are tables that share the same metamethod function (the same reference to the function).

##### String conversion
- **`__tostring`** *(function `(t)`)*: Triggered by `tostring(t)` (and `print(t)` / string interpolation). Should return a `string`.

##### Calling
- **`__call`** *(function `(t, ...)`)*: Triggered when calling a table as if it were a function (`t(...)`).

##### Protection & memory (garbage collection)
- **`__metatable`** *(any non-`nil` value)*: Protects the metatable. When set, `getmetatable(t)` returns this value instead of the actual metatable, and `setmetatable(t, ...)` throws an error.
- **`__mode`** *(string: `"k"`, `"v"`, or `"kv"`)*: Makes a weak table so keys (`"k"`), values (`"v"`), or both (`"kv"`) don't prevent garbage collection.

##### SLua JSON serialization (`lljson`)
- **`__tojson`** *(function `(t, ctx)`)*: Called by `lljson.encode()` and `lljson.slencode()`. Returns an alternative value/table to be serialized as JSON in place of `t`. `ctx` is a table `{ mode = "json" | "sljson", tight = boolean }` describing the encoding context.
- **`__jsonhint`** *(string: `"array"` or `"object"`)*: Tells `lljson.encode()` whether to serialize the table as a JSON array (`[]`) or a JSON object (`{}`), useful for empty or sparse/mixed tables.

##### Metatable functions
- **`setmetatable(t, mt)`**: Attaches `mt` as the metatable of `t` (or removes it if `mt` is `nil`) and returns `t`. Raises an error if `t` already has a protected metatable (`__metatable`).
- **`getmetatable(obj)`**: Returns the metatable of `obj` (or `nil` if it has none). If the metatable has a `__metatable` field, returns that value instead.

##### `raw*` functions (bypassing metamethods)
Usually used inside metamethods to avoid infinite recursion (stack overflow), or when you want direct access without triggering custom behavior:
- **`rawget(t, k)`**: Reads `t[k]` directly, bypassing `__index`.
- **`rawset(t, k, v)`**: Sets `t[k] = v` directly, bypassing `__newindex`.
- **`rawlen(t)`**: Returns the length `#t` of a table or string directly, bypassing `__len`.
- **`rawequal(a, b)`**: Compares `a` and `b` directly (same type and value/reference), bypassing `__eq`.
