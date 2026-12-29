---
layout: default
title: Metatables
---

## METATABLES

In SLua, a metatable is a table that can change the behavior of another table.
- It acts like a "rule book" that tells SLua what to do when something happens, like trying to read or write a field that doesn't exist.
- When we create a table, we can assign a metatable to it. This metatable defines how the table will behave in different situations.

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
  - a function: to provide defaults values or dynamically compute values when needed.
  - a table: to look for the value in another table

**`__newindex`**
- It controls what happens when we try to assign a value to a key that doesn’t exist in a table.
- If it is defined in the metatable, SLua doesn't store the value in the table directly but it calls the `__newindex` function, letting us intercept or redirect that write.
- If we assign `__newindex` to a table, the value will be written to this table.
- `__newindex` would be like an event "on_new_key".

Reviewing:
- `__index` is called when we READ a key that doesn't exist in the table.
- `__newindex` is called when we WRITE a key that doesn't exist in the table.

To make SLua call metamethods like `__index` or `__newindex` when something happens to a table, we need to attach a metatable to it.

We do this using the global function `setmetatable()` :
- <code class="language-slua">setmetatable( myTab, myMetaTab )</code>
- Whenever we try to access `myTab` in a way that triggers a metamethod, SLua will look inside `myMetatab` to see how to handle it.
- Reviewing:
  - `myTab` holds our regular data.
	- `myMetatab` holds special behavior.
	- `setmetatable()` links them together.

A CONSTANT (READ-ONLY) TABLE

Let's use a metatable to make a table to be read-only, like this enumeration of seasons:
	SEASONS = { WINTER = 1, SPRING = 2, SUMMER = 3, AUTUMN = 4 }

We can use __newindex to avoid more keys being added.

But there aren't metamethods called when a key is modified or deleted.

We will need to be more creative.

The only table that will call __newindex whatever we do to change its data is the empty table, {}.

"Script constant table 1".

(viewing lines 1 to 16)

Let's start in line 11.

(viewing lines 11 to 16)

We are making a table SEASONS, with our function constantTable() that returns a read-only table.

SEASONS has an enumeration of the seasons, and the script can't modify it, as we can see in the tests in lines 13-16.

By the way, do you see anything strange in line 11?

We always call a function with the parameters between parentheses, and there are no () here.

In the case that the function has only one parameter that is a table literal, the parentheses are not needed.

This is done for a cleaner look, to avoid ({ and }).It's optional, you can write it with parentheses if you prefer.

It also works if the function has only one parameter that is a string literal:
	ll.OwnerSay "Hello"

Now let's see constantTable(), lines 1-9

(viewing lines 1 to 9)

We are creating the metatable, with the name mt and assigning it in line 8.

But we are not assigning it to "data", the table that has the seasons.

We are assigning the metatable to a new, empty, table, and returning this empty table with the metatable linked to it.

This means that SEASONS is an empty table.

Being empty, any key that we write to it will call __newindex, lines 4-6, which is a function that prints a message.

But we need to read the values of SEASONS, and it is empty.

We solve it with __index, in line 3, that is the table "data".

When we read any key from SEASONS, __index will be called, and the value will be read from the table "data".

Note that the data table is anonymous. Once it is created, the only way to access it is through SEASONS.

We can't bypass the read only feature by writing directly to it after constantTable() is called.

The table SEASONS is the empty table that we return in line 8 with the metatable added to it.

constantTable() returns an empty table, that will stay empty, with its metatable that indexes it to the data that we have passed to the function.

The objective is to have a table that can't be modified

Let's look at an improved version of it.

"Script constant table 2".

(viewing lines 1 to 35)

Now __newindex, lines 4-16 is more talkative

(viewing lines 4 to 16)

We check if the key exists, and what is the value, to see what is intended to be done and write a suitable message.

Look at the strings in the print() functions. Instead of " (double quotes) they use ` (backticks, ascii code 96).

Inside backticks, whatever is between { and } is interpreted as code. It can be variables or expressions.

We can see the tests in lines 24-27.

(viewing lines 22 to 27)

And the previous script had a problem. We still could find a way to modify the table.

With the global function   getmetatable()  and the key __index, we can get the table with the data:
	datatab = getmetatable(SEASONS).__index

datatab, with the seasons data, has no metatable (the metatable is linked to the empty table that we return in line 18) and we can modify it, as we can see in the tests in lines 30-32.

(viewing lines 30 to 32)

The lines are commented in the script because we have already solved it.

In line 17 we are using another metamethod:   __metatable.

(viewing lines 17 to 17)

__metatable is called by   getmetatable()  , and   getmetatable()   returns, instead of the metatable, whatever  is assigned to __metatable.

We can see it in line 35. It's a string, so if we try to get __index from it, we will get nil.

(viewing lines 35 to 35)


AN EXTENDED TABLE WITH MORE FUNCTIONS

"Script extended table 1".

(viewing lines 1 to 14)

We have seen that we can't do this:
	myTab.insert(123)  --WRONG!
and we need this:
	table.insert(myTab, 123)

Let's see how to improve it.

(viewing lines 1 to 6)

Here we have our function xTable(), that returns a table that allows us to use myTab.function().

The metatable, lines 2-4, has the metamethod __index.

If we use a key that doesn't exist in our table, in this case library table functions like insert(), it will look in the table "table", which is the library "table" with the table functions.

In line 5 we return the same table that we have received as parameter, with the fruits.

In this case fruits has the data. If we read a fruit, it will come from fruits. If we call a table function, it will come from table.

And now we can do:
	fruits.insert(fruits, "pear")
which is not much improvement, we still need to use fruits as parameter.

There is a better way:
	fruits:insert("melon")
with : (colon) instead of . (point).

(viewing lines 8 to 14)

The : (colon) tells SLua to add fruits as the first parameter when calling the function:
	something:someFunction(someParam)   ==>> something.someFunction(something,someParam).

We can do it a bit more complete.

"Script extended table 2".

(viewing lines 1 to 55)

We have added a table, with the name fn, with two functions.

(viewing lines 5 to 27)

The function "length", lines 7-13, that returns the length of the table.

We use "pairs" in the loop for, that works for any table.

And another function "tableType", lines 15-25, that returns a type in the TABLE_TYPES in line 1.

We use our function "length" and the operator # to compare lengths and find out if the table is an array, a dictionary, or a mix of both.

Now the functions in the extended table can come from our table of functions "fn", or from the library "table".

We need to return the right function in __index.

(viewing lines 29 to 39)

Now __index  can't be a table, and we use a function, 31-37.

If the function exists in "fn", we return it, otherwise we return the function from "table". If the function doesn't exist in any of them, it will return nil.

And a final improvement.

"Script extended table 3".

(viewing lines 1 to 63)

Instead of :length() we could use #.

There is a metamethod for it,   __len,  that is called when we use # with the table.

(viewing lines 31 to 45)

We have added it in the metatable, in lines 41-43. We call our function   length()   and return its value.

The operator # will return this length as the length of the table.

But now our function tableType() is not working, it always says that the table is an array.

Why?

Because tableType() uses # to get the length of an array table to  compare it with length():
	arrayLen = #t
	dictLen = t:length()
now both are the same, because # calls length().

(viewing lines 15 to 27)

We solve it using the function rawlen() in line 18.

rawlen() returns the length of the table without calling   __len.

And, we use # in line 19, that now is calling length().

SLua has these "raw*" functions:
	rawset(t, k ,v) : to set a value without triggering   __newindex.
	rawget(t, k): to get a value without triggering   __index.
	rawlen(t) : to get the length of the table without triggering   __len.

Usually we use the raw* functions inside metamethods, not outside of them, to work with values directly, or to avoid infinite recursion (calling the metamethod over and over in a loop).
