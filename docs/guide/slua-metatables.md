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
