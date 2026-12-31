---
layout: default
title: Objects
---

## OBJECTS

In SLua, Object-Oriented Programming (OOP) is a way of organizing code so it stays clean, reusable, and easy to manage as scripts grow larger.
- Instead of keeping loose variables and separate functions scattered around a script, we bundle related data and behavior together into **objects**.
- An object holds both its own data (**properties**, like a name, position, or coordinates) and the functions that work with that data (**methods**, like drawing, moving, or calculating a distance).

To understand how objects are structured, it helps to separate two ideas:
- **Class (blueprint):** A template that defines what properties and methods an object has. You don't use a blueprint directly, you use it to create objects.
- **Object (instance):** A specific entity created from a class, holding its own individual data.
  - For example, `Animal` is a class (the blueprint), while a specific dog named `"Buddy"` or a cat named `"Whiskers"` is an instance (an object built from that blueprint).

Unlike some other languages, SLua doesn't have built-in `class` or `new` keywords.
- Instead, SLua builds objects out of **tables** and **metatables** (especially `__index`), along with a few simple conventions.
- Because it uses the same table system, OOP in SLua stays lightweight, fast, and flexible.

OOP is built around four core ideas that we will see in action across this page:
- **Encapsulation:** Bundling data and methods together into a single object, keeping related logic in one place and protecting internal details when needed.
- **Abstraction:** Exposing a simple, clear interface (like calling a method or using `+`) while hiding the implementation details behind it.
- **Inheritance:** Creating a new "child" class from an existing "parent" class so the child automatically reuses the parent's properties and methods, only adding or changing what makes it unique.
- **Polymorphism:** Allowing different child classes to respond differently to the same method call; for instance, a `Horse` and an `Eagle` both have a `speak()` method, but each produces its own sound.

We will build these ideas step by step: first by looking at how a single class works under the hood with a practical `FlatVector` object, then by exploring inheritance and polymorphism with an `Animal` hierarchy, and finally by putting everything together in a complete, reusable `Set` class.

### Anatomy of a class: a `FlatVector`

One way to build objects in SLua is to pack each object's data and all of its functions into a new table every time we create one. That works for a single utility table, but if we create dozens or hundreds of objects, duplicating functions and metatables for every single instance wastes script memory.

Instead, we can keep each instance as a tiny table holding only its own data, while all instances share **one** table of methods and **one** metatable. Let's build a 2D `flatVector` class step by step to see how this works.

##### Step 1: Sharing methods and a metatable

<pre class="language-slua line-numbers"><code class="language-slua">-- flat vector 1
local flatVector = {}

local flatVectorMt = {
    __index = flatVector
}

function flatVector.new(x, y)
    return setmetatable({
        x = x,
        y = y
    }, flatVectorMt)
end

local myVec1 = flatVector.new(1, 2)
local myVec2 = flatVector.new(3, 4)

print(myVec1.x)  --> 1
print(myVec2.y)  --> 4</code></pre>

Here is how the pieces fit together:
- `flatVector` (line 2) is our class table, which will hold the shared functions.
- `flatVectorMt` (lines 4–6) is the single metatable shared by every vector instance. Its `__index` points to `flatVector`, so whenever an instance is asked for a method it doesn't contain directly, SLua looks it up in `flatVector`.
- `flatVector.new(x, y)` (lines 8–13) is our **constructor**. It creates a brand-new table `{ x = x, y = y }` holding only that vector's coordinates, links it to `flatVectorMt` with `setmetatable()`, and returns it.
  - Note: in `{ x = x, y = y }` (lines 10–11), the `x` on the left of `=` is the table key (the same as `["x"] = x`), and the `x` on the right is the parameter passed to `new()`.
- In lines 15–16, `myVec1` and `myVec2` are two separate data tables, both sharing the same `flatVectorMt` and `flatVector` tables.

##### Step 2: Adding methods, `self`, and `__tostring`

Right now our vector only stores coordinates. Let's add methods to measure and manipulate it, plus `__tostring` so `print()` displays it nicely.

<pre class="language-slua line-numbers"><code class="language-slua">-- flat vector 2
local flatVector = {}

local flatVectorMt = {
    __index = flatVector,

    __tostring = function(self)
        return "<" .. self.x .. ", " .. self.y .. ">"
    end
}

function flatVector.new(x, y)
    return setmetatable({
        x = x,
        y = y
    }, flatVectorMt)
end

function flatVector.magnitude(self)
    return math.sqrt(self.x * self.x + self.y * self.y)
end

function flatVector.normalize(self)
    local mag = self.magnitude(self)
    if mag == 0 then
        return flatVector.new(0, 0)
    end
    return flatVector.new(self.x / mag, self.y / mag)
end

function flatVector.distanceTo(self, other)
    local dx = self.x - other.x
    local dy = self.y - other.y
    return math.sqrt(dx * dx + dy * dy)
end

local myVec1 = flatVector.new(1, 2)
local myVec2 = flatVector.new(3, 4)

print(myVec1)                             --> <1, 2>
print(myVec2)                             --> <3, 4>
print(myVec1.x)                           --> 1
print(myVec2.y)                           --> 4
print(myVec1.magnitude(myVec1))           --> 2.2360679774998
print(myVec2.normalize(myVec2))           --> <0.6, 0.8>
print(myVec1.distanceTo(myVec1, myVec2))  --> 2.8284271247462</code></pre>

Because every vector shares the same functions in `flatVector`, each method needs to know which vector instance is calling it:
- We pass that instance as the first parameter, named `self` by SLua convention:
  - `magnitude(self)` (lines 19–21) returns the vector's length.
  - `normalize(self)` (lines 23–29) returns a new unit `flatVector` by calling `flatVector.new()`.
  - `distanceTo(self, other)` (lines 31–35) takes a second vector in `other` and returns the distance between `self` and `other`.
- `__tostring` (lines 7–9) runs whenever `tostring()` or `print()` converts a vector to text, returning `"<1, 2>"` instead of a table memory address.

Notice the awkward repetition in lines 44–46: `myVec1.magnitude(myVec1)` and `myVec1.distanceTo(myVec1, myVec2)` force us to type `myVec1` twice: once to look up the method via `__index`, and again to pass it as `self`.

##### Step 3: Cleaner methods with `:` (colon) syntax

<pre class="language-slua line-numbers"><code class="language-slua">-- flat vector 3
local flatVector = {}

local flatVectorMt = {
    __index = flatVector,

    __tostring = function(self)
        return "<" .. self.x .. ", " .. self.y .. ">"
    end
}

function flatVector:new(x, y)
    return setmetatable({
        x = x,
        y = y
    }, flatVectorMt)
end

function flatVector:magnitude()
    return math.sqrt(self.x * self.x + self.y * self.y)
end

function flatVector:normalize()
    local mag = self:magnitude()
    if mag == 0 then
        return flatVector:new(0, 0)
    end
    return flatVector:new(self.x / mag, self.y / mag)
end

function flatVector:distanceTo(other)
    local dx = self.x - other.x
    local dy = self.y - other.y
    return math.sqrt(dx * dx + dy * dy)
end

local myVec1 = flatVector:new(1, 2)
local myVec2 = flatVector:new(3, 4)

print(myVec1)                      --> <1, 2>
print(myVec2)                      --> <3, 4>
print(myVec1.x)                    --> 1
print(myVec2.y)                    --> 4
print(myVec1:magnitude())          --> 2.2360679774998
print(myVec2:normalize())          --> <0.6, 0.8>
print(myVec1:distanceTo(myVec2))   --> 2.8284271247462</code></pre>

The `:` (colon) operator removes the repetition in both **calling** and **defining** methods:
- **When calling a method (`:`)** : `myVec1:magnitude()` automatically inserts `myVec1` as the first argument (`myVec1.magnitude(myVec1)`). If the method takes additional arguments, we only list those: `myVec1:distanceTo(myVec2)` (line 46).
- **When defining a method (`:`)** : `function flatVector:magnitude()` (line 19) automatically creates a hidden first parameter named `self`, so we don't have to write `(self)` in the parameter list.
- Notice `flatVector:new(x, y)` (line 12) also uses `:` here. It doesn't use `self` yet, but defining constructors with `:` becomes essential once we add inheritance later.

##### Step 4: Adding arithmetic operators

<pre class="language-slua line-numbers"><code class="language-slua">-- flat vector 4
local flatVector = {}
local flatVectorMt = {}

function flatVector:new(x, y)
    return setmetatable({
        x = x,
        y = y
    }, flatVectorMt)
end

function flatVector:magnitude()
    return math.sqrt(self.x * self.x + self.y * self.y)
end

function flatVector:normalize()
    local mag = self:magnitude()
    if mag == 0 then
        return flatVector:new(0, 0)
    end
    return flatVector:new(self.x / mag, self.y / mag)
end

function flatVector:distanceTo(other)
    local dx = self.x - other.x
    local dy = self.y - other.y
    return math.sqrt(dx * dx + dy * dy)
end

flatVectorMt = {
    __index = flatVector,

    __add = function(left, right)
        return flatVector:new(left.x + right.x, left.y + right.y)
    end,

    __sub = function(left, right)
        return flatVector:new(left.x - right.x, left.y - right.y)
    end,

    __mul = function(left, right)
        if type(right) == "number" then
            return flatVector:new(left.x * right, left.y * right)
        elseif type(left) == "number" then
            return flatVector:new(right.x * left, right.y * left)
        else
            return left.x * right.x + left.y * right.y
        end
    end,

    __tostring = function(self)
        return "<" .. self.x .. ", " .. self.y .. ">"
    end
}

local myVec1 = flatVector:new(1, 2)
local myVec2 = flatVector:new(3, 4)

print(myVec1)                      --> <1, 2>
print(myVec2)                      --> <3, 4>
print(myVec1.x)                    --> 1
print(myVec2.y)                    --> 4
print(myVec1:magnitude())          --> 2.2360679774998
print(myVec2:normalize())          --> <0.6, 0.8>
print(myVec1:distanceTo(myVec2))   --> 2.8284271247462
print(myVec1 + myVec2)             --> <4, 6>
print(myVec1 - myVec2)             --> <-2, -2>
print(myVec1 * 3)                  --> <3, 6>
print(myVec1 * myVec2)             --> 11</code></pre>

We declare `flatVectorMt` on line 3 so `new()` can reference it, and populate it on lines 30–54 after `new()` is defined:
- `__add` (lines 33–35) and `__sub` (lines 37–39) handle `+` and `-`, returning a new `flatVector`. Because binary operators take two operands (`left` and `right`, often also named `a` and `b`), they don't have a `self`.
- `__mul` (lines 41–49) supports two different operations with `*`:
  - Scaling a vector by a number (`myVec1 * 3` or `3 * myVec1`), returning a new `flatVector`.
  - Calculating the dot product of two vectors (`myVec1 * myVec2`), returning a `number`.
  - Because a table can only have one `__mul` key and SLua parameters don't have fixed types, we inspect `type(right)` and `type(left)` inside the same function to decide which operation to run.

Notice that `__add`, `__sub`, and the dot-product branch of `__mul` don't check whether both operands are actually `flatVector`s.
- This reflects SLua's lightweight philosophy: prioritizing speed and low memory overhead by trusting the scripter to pass valid values rather than spending script time validating every argument.
- Passing something invalid will cause a runtime error (for example, trying to read `.x` from a value that doesn't have it). When you do want to verify an object's type explicitly, you can compare its metatable: `if getmetatable(left) == flatVectorMt then`.

##### Step 5: Merging methods and metamethods into one table

So far we have used two tables: `flatVector` for methods and `flatVectorMt` for metamethods. Since all metamethods start with `__` and our own methods do not, they can safely live together in **one** table.

<pre class="language-slua line-numbers"><code class="language-slua">-- flat vector 5
local flatVector = {}

function flatVector:new(x, y)
    return setmetatable({
        x = x,
        y = y
    }, flatVector)
end

function flatVector:magnitude()
    return math.sqrt(self.x * self.x + self.y * self.y)
end

function flatVector:normalize()
    local mag = self:magnitude()
    if mag == 0 then
        return flatVector:new(0, 0)
    end
    return flatVector:new(self.x / mag, self.y / mag)
end

function flatVector:distanceTo(other)
    local dx = self.x - other.x
    local dy = self.y - other.y
    return math.sqrt(dx * dx + dy * dy)
end

flatVector.__index = flatVector

function flatVector.__add(left, right)
    return flatVector:new(left.x + right.x, left.y + right.y)
end

function flatVector.__sub(left, right)
    return flatVector:new(left.x - right.x, left.y - right.y)
end

function flatVector.__mul(left, right)
    if type(right) == "number" then
        return flatVector:new(left.x * right, left.y * right)
    elseif type(left) == "number" then
        return flatVector:new(right.x * left, right.y * left)
    else
        return left.x * right.x + left.y * right.y
    end
end

function flatVector:__tostring()
    return "<" .. self.x .. ", " .. self.y .. ">"
end

local myVec1 = flatVector:new(1, 2)
local myVec2 = flatVector:new(3, 4)

print(myVec1)                      --> <1, 2>
print(myVec2)                      --> <3, 4>
print(myVec1.x)                    --> 1
print(myVec2.y)                    --> 4
print(myVec1:magnitude())          --> 2.2360679774998
print(myVec2:normalize())          --> <0.6, 0.8>
print(myVec1:distanceTo(myVec2))   --> 2.8284271247462
print(myVec1 + myVec2)             --> <4, 6>
print(myVec1 - myVec2)             --> <-2, -2>
print(myVec1 * 3)                  --> <3, 6>
print(myVec1 * myVec2)             --> 11</code></pre>

Look at how clean this becomes:
- `flatVector:new()` (line 8) sets `flatVector` itself as the instance's metatable, and line 29 sets `flatVector.__index = flatVector`.
- `function flatVector:__tostring()` (line 49) uses `:`, giving it `self` automatically, while binary operators (`__add`, `__sub`, `__mul`) stay with `.` because they receive two operands `(left, right)`.
- This `Class.__index = Class` pattern is the standard idiom for writing classes in SLua.

##### Step 6: Calling the class like a function (`__call`) and constants

Built-in SLua types like `vector(1, 2, 3)` don't require calling `:new()`. We can give `flatVector` the same shortcut using `__call`, and add a `ZERO_VECTOR` constant on the class table.

<pre class="language-slua line-numbers"><code class="language-slua">-- flat vector 6
local flatVector = {}

setmetatable(flatVector, {
    __call = function(t, ...)
        return flatVector:new(...)
    end
})

function flatVector:new(x, y)
    return setmetatable({
        x = x,
        y = y
    }, flatVector)
end

flatVector.ZERO_VECTOR = flatVector:new(0, 0)

function flatVector:magnitude()
    return math.sqrt(self.x * self.x + self.y * self.y)
end

function flatVector:normalize()
    local mag = self:magnitude()
    if mag == 0 then
        return flatVector:new(0, 0)
    end
    return flatVector:new(self.x / mag, self.y / mag)
end

function flatVector:distanceTo(other)
    local dx = self.x - other.x
    local dy = self.y - other.y
    return math.sqrt(dx * dx + dy * dy)
end

flatVector.__index = flatVector

function flatVector.__add(left, right)
    return flatVector:new(left.x + right.x, left.y + right.y)
end

function flatVector.__sub(left, right)
    return flatVector:new(left.x - right.x, left.y - right.y)
end

function flatVector.__mul(left, right)
    if type(right) == "number" then
        return flatVector:new(left.x * right, left.y * right)
    elseif type(left) == "number" then
        return flatVector:new(right.x * left, right.y * left)
    else
        return left.x * right.x + left.y * right.y
    end
end

function flatVector:__tostring()
    return "<" .. self.x .. ", " .. self.y .. ">"
end

local myVec1 = flatVector(1, 2)
local myVec2 = flatVector(3, 4)
local myVec3 = flatVector.ZERO_VECTOR

print(myVec1)                      --> <1, 2>
print(myVec2)                      --> <3, 4>
print(myVec3)                      --> <0, 0>
print(myVec1.x)                    --> 1
print(myVec2.y)                    --> 4
print(myVec1:magnitude())          --> 2.2360679774998
print(myVec2:normalize())          --> <0.6, 0.8>
print(myVec1:distanceTo(myVec2))   --> 2.8284271247462
print(myVec1 + myVec2)             --> <4, 6>
print(myVec1 - myVec2)             --> <-2, -2>
print(myVec1 * 3)                  --> <3, 6>
print(myVec1 * myVec2)             --> 11</code></pre>

Why can't we just write `flatVector.__call = ...`?
- Because keys stored inside `flatVector` act as metamethods for the **vector instances** (`myVec1`, `myVec2`), not for the `flatVector` table itself.
- When we write `flatVector(1, 2)` (lines 61–62), we are calling the `flatVector` table as a function, so `__call` has to live in a separate metatable attached to `flatVector` itself (lines 4–8).
- Inside `__call(t, ...)`, SLua passes the called table (`flatVector`) as `t`, followed by any arguments (`...`), which we forward straight to `flatVector:new(...)`.

