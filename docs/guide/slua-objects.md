---
layout: default
title: Objects
---

## OBJECTS

In SLua, Object-Oriented Programming (OOP) is a way of organizing code so it stays clean, reusable, and easy to manage as scripts grow larger.
- Instead of keeping loose variables and separate functions scattered around a script, we bundle related data and behavior together into **objects**.
- An object holds both its own data (**properties**, like a name, position, or coordinates) and the functions that work with that data (**methods**, like drawing, moving, or calculating a distance).

To understand how objects are structured, it helps to separate two ideas:
- **Class (blueprint)** : A template that defines what properties and methods an object has. You don't use a blueprint directly, you use it to create objects.
- **Object (instance)** : A specific entity created from a class, holding its own individual data.
  - For example, `Animal` is a class (the blueprint), while a specific dog named `"Buddy"` or a cat named `"Whiskers"` is an instance (an object built from that blueprint).

Unlike some other languages, SLua doesn't have built-in `class` or `new` keywords.
- Instead, SLua builds objects out of **tables** and **metatables** (especially `__index`), along with a few simple conventions.
- Because it uses the same table system, OOP in SLua stays lightweight, fast, and flexible.

OOP is built around four core ideas that we will see in action across this page:
- **Encapsulation** : Bundling data and methods together into a single object, keeping related logic in one place and protecting internal details when needed.
- **Abstraction** : Exposing a simple, clear interface (like calling a method or using `+`) while hiding the implementation details behind it.
- **Inheritance** : Creating a new "child" class from an existing "parent" class so the child automatically reuses the parent's properties and methods, only adding or changing what makes it unique.
- **Polymorphism** : Allowing different child classes to respond differently to the same method call; for instance, a `Horse` and an `Eagle` both have a `speak()` method, but each produces its own sound.

We will build these ideas step by step: first by looking at how a single class works under the hood with a practical `flatVector` object, then by exploring inheritance and polymorphism with an `Animal` hierarchy, and finally by putting everything together in a complete, reusable `Set` class.

### Anatomy of a class: a `flatVector`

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

flatVectorMt.__index = flatVector

flatVectorMt.__add = function(left, right)
    return flatVector:new(left.x + right.x, left.y + right.y)
end

flatVectorMt.__sub = function(left, right)
    return flatVector:new(left.x - right.x, left.y - right.y)
end

flatVectorMt.__mul = function(left, right)
    if type(right) == "number" then
        return flatVector:new(left.x * right, left.y * right)
    elseif type(left) == "number" then
        return flatVector:new(right.x * left, right.y * left)
    else
        return left.x * right.x + left.y * right.y
    end
end

flatVectorMt.__tostring = function(self)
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

We declare `flatVectorMt` on line 3 so `new()` can reference it, and populate it on lines 30–52 after `new()` is defined:
- `__add` (lines 32–34) and `__sub` (lines 36–38) handle `+` and `-`, returning a new `flatVector`. Because binary operators take two operands (`left` and `right`, often also named `a` and `b`), they don't have a `self`.
- `__mul` (lines 40–48) supports two different operations with `*`:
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

### Inheritance and polymorphism: `Animal` hierarchy

Our `flatVector` class stood on its own. Often, though, we have several related types of objects that share common data and behavior—and we don't want to copy and paste the same code into every class.

**Inheritance** lets a child class reuse properties and methods from a parent (base) class, while adding its own specialized features or overriding shared behaviors (**polymorphism**).

##### Base class: `Animal`

<pre class="language-slua line-numbers"><code class="language-slua">-- animal (base class)
local Animal = {}
Animal.__index = Animal

function Animal:new(name, age)
    return setmetatable({
        name = name or "Unknown",
        age = age or 0,
    }, self)
end

function Animal:speak()
    print(self.name .. " makes a generic animal sound.")
end

function Animal:introduce()
    print("Hi, I am " .. self.name .. " and I am " .. self.age .. " years old.")
end

function Animal:__tostring()
    return "[Animal] Name: " .. self.name .. ", Age: " .. self.age
end</code></pre>

Notice one crucial detail in `Animal:new()` (lines 5–10):
- Instead of writing `setmetatable({ ... }, Animal)`, line 9 passes **`self`**.
- When we call `Animal:new(...)`, `self` is `Animal`, so it creates an `Animal` instance.
- When a child class calls `Animal.new(self, ...)` later, `self` will be the child class table, so `Animal:new()` will automatically attach the child class's metatable instead.

##### Single inheritance: `Horse`

Now let's create a `Horse` class that inherits everything from `Animal`, overrides `speak()`, and adds horse-specific data (`color`) and behavior (`gallop()`).

<pre class="language-slua line-numbers"><code class="language-slua">-- horse (inherits from Animal)
local Horse = {}
Horse.__index = Horse
setmetatable(Horse, { __index = Animal })

function Horse:new(name, age, color)
    local instance = Animal.new(self, name, age)
    instance.color = color or "Unknown"
    return instance
end

function Horse:speak()
    print(self.name .. " says: Neigh!")
end

function Horse:gallop()
    print(self.name .. " is galloping majestically in the wind.")
end

function Horse:__tostring()
    return "[Horse] " .. self.name .. " is a " .. self.color .. " horse."
end</code></pre>

Here is how inheritance works step by step:

**Linking the blueprints (lines 3–4)**
- `Horse.__index = Horse` links `Horse` instances to `Horse`.
- `setmetatable(Horse, { __index = Animal })` links `Horse` to `Animal`.
- When we call `myHorse:introduce()`, SLua checks `myHorse` (not found) → checks `Horse` via its metatable (not found) → checks `Animal` via `Horse`'s metatable (found and executed!).

**Reusing the parent constructor (lines 6–10)**
- Line 7 calls `Animal.new(self, name, age)` with a **dot** (`.`) instead of a colon (`:`), manually passing `self` (which is `Horse`). That tells `Animal.new` to build the shared `name` and `age` fields, but set the instance's metatable to `Horse`.
- Line 8 then extends that instance with `color`.

**Overriding behavior — Polymorphism (lines 12–14)**
- `Horse:speak()` replaces `Animal:speak()`. When looking up `speak()`, SLua finds it on `Horse` first and stops, never reaching `Animal`.

**Adding new behavior (lines 16–18)**
- `gallop()` exists only on `Horse`, so plain `Animal` objects cannot call it.

**Metamethods in subclasses (lines 20–22)**
- Note that SLua reads metamethods like `__tostring` directly from an object's metatable (`Horse`), not through `__index` (`Animal`). That is why each subclass defines its own `__tostring`.

##### Sibling classes: `Eagle`

Once the pattern is established, creating another subclass like `Eagle` follows the exact same structure:

<pre class="language-slua line-numbers"><code class="language-slua">-- eagle (inherits from Animal)
local Eagle = {}
Eagle.__index = Eagle
setmetatable(Eagle, { __index = Animal })

function Eagle:new(name, age, wingspan)
    local instance = Animal.new(self, name, age)
    instance.wingspan = wingspan or 0
    return instance
end

function Eagle:speak()
    print(self.name .. " says: Screeeech!")
end

function Eagle:fly()
    print(self.name .. " is flying high with a wingspan of " .. self.wingspan .. "m.")
end

function Eagle:__tostring()
    return "[Eagle] " .. self.name .. " (Wingspan: " .. self.wingspan .. "m)"
end</code></pre>

`Horse` and `Eagle` are sibling classes sharing the same `Animal` parent:
- Both reuse `Animal.new()` for `name` and `age`, and both inherit `introduce()`.
- Each stores its own unique properties (`color` vs `wingspan`), provides its own `speak()`, and defines its own unique abilities (`gallop()` vs `fly()`).
- If we later add shared logic to `Animal` (for example, a hunger system or an `eat()` method), both `Horse` and `Eagle` get it automatically without touching their code.

##### Useful OOP patterns

Before moving to multiple inheritance, here are three small patterns you will often see in class hierarchies:

- **Abstract base classes** : Sometimes a parent class (like a generic `Shape` or `Animal`) is only meant to be inherited from, never instantiated directly. You can enforce this with `assert()` inside the parent's `new()`:

<pre class="language-slua"><code class="language-slua">function Animal:new(name, age)
    assert(self ~= Animal, "Animal is an abstract class and cannot be instantiated directly")
    return setmetatable({
        name = name or "Unknown",
        age = age or 0,
    }, self)
end</code></pre>

  - Calling `Animal:new(...)` fails because `self == Animal`. Calling `Horse:new(...)` works because `self == Horse`. *(In the full test below, we leave `Animal` instantiable so we can test it directly.)*

- **Method chaining** : When a method performs an action or updates a setting without needing to return another value, returning `self` allows chaining multiple calls in one line:

<pre class="language-slua"><code class="language-slua">function Horse:gallop()
    print(self.name .. " is galloping majestically in the wind.")
    return self
end

-- h:gallop():speak()</code></pre>

- **Calling parent methods ("super" calls)** : SLua has no `super` keyword. When a child class overrides a method but still wants to run the parent's version, extending it instead of replacing it, call the parent's method with a **dot** (`.`) and pass `self` explicitly, just like in the constructor:

<pre class="language-slua"><code class="language-slua">function Horse:introduce()
    Animal.introduce(self)  -- runs Animal's version using this Horse as self
    print("I am a " .. self.color .. " horse.")
end</code></pre>

  - Writing `Animal.introduce(self)` passes the `Horse` instance as `self`. Calling `Animal:introduce()` with a colon instead would pass `Animal` itself as `self` (printing `"Unknown"` and `0` instead of the horse's name and age).

##### Multiple inheritance: `Pegasus`

In many languages, a class can only inherit from a single parent. Because SLua's `__index` can be a **function**, we can combine two parent classes, making a `Pegasus` that is both a `Horse` and an `Eagle`.

<pre class="language-slua line-numbers"><code class="language-slua">-- pegasus (inherits from both Horse and Eagle)
local Pegasus = {}
Pegasus.__index = Pegasus
setmetatable(Pegasus, {
    __index = function(t, key)
        return Horse[key] or Eagle[key]
    end
})

function Pegasus:new(name, age, color, wingspan, aura)
    local instance = Horse.new(self, name, age, color)
    for k, v in Eagle.new(self, name, age, wingspan) do
        if rawget(instance, k) == nil then
            instance[k] = v
        end
    end
    instance.aura = aura or "Golden"
    return instance
end

function Pegasus:ascendToOlympus()
    print(self.name .. " glows with a " .. self.aura .. " aura and ascends to Mount Olympus!")
end

function Pegasus:speak()
    print(self.name .. " neighs and screeches simultaneously!")
end

function Pegasus:__tostring()
    return "[Pegasus] " .. self.name .. " (Aura: " .. self.aura .. ")"
end

-- ---------- Tests ----------

print("--- 1. INSTANTIATION ---")
local a = Animal:new("Generic Beast", 10)
local h = Horse:new("Spirit", 5, "Mustang color")
local e = Eagle:new("Freedom", 3, 2.5)
local p = Pegasus:new("Hercules", 1000, "White", 10.0, "Celestial")
print(a)  --> [Animal] Name: Generic Beast, Age: 10
print(h)  --> [Horse] Spirit is a Mustang color horse.
print(e)  --> [Eagle] Freedom (Wingspan: 2.5m)
print(p)  --> [Pegasus] Hercules (Aura: Celestial)

print("\n--- 2. INHERITANCE (introduce) ---")
a:introduce()  --> Hi, I am Generic Beast and I am 10 years old.
h:introduce()  --> Hi, I am Spirit and I am 5 years old.
e:introduce()  --> Hi, I am Freedom and I am 3 years old.
p:introduce()  --> Hi, I am Hercules and I am 1000 years old.

print("\n--- 3. POLYMORPHISM (speak) ---")
a:speak()  --> Generic Beast makes a generic animal sound.
h:speak()  --> Spirit says: Neigh!
e:speak()  --> Freedom says: Screeeech!
p:speak()  --> Hercules neighs and screeches simultaneously!

print("\n--- 4. SPECIALIZED METHODS ---")
h:gallop()  --> Spirit is galloping majestically in the wind.
e:fly()     --> Freedom is flying high with a wingspan of 2.5m.
p:gallop()  --> Hercules is galloping majestically in the wind.
p:fly()     --> Hercules is flying high with a wingspan of 10m.

print("\n--- 5. UNIQUE METHODS ---")
p:ascendToOlympus()  --> Hercules glows with a Celestial aura and ascends to Mount Olympus!

print("\n--- 6. ERROR CHECKING ---")
print(select(2, pcall(h.fly, h)))               --> attempt to call a nil value
print(select(2, pcall(e.gallop, e)))            --> attempt to call a nil value
print(select(2, pcall(h.ascendToOlympus, h)))   --> attempt to call a nil value</code></pre>

Multiple inheritance has two parts in `Pegasus`:

**The lookup (lines 4–8)**
- Instead of pointing `__index` to a single table, we assign a function `return Horse[key] or Eagle[key]`.
- Calling `p:fly()` checks `Pegasus` (nil) → `Horse["fly"]` (nil) → `Eagle["fly"]` (found!).
- Calling `p:introduce()` checks `Horse["introduce"]`, which walks up `Horse`'s own metatable to `Animal` and finds it there.
- Because `Horse[key]` comes first, if both `Horse` and `Eagle` define a method with the same name, `Horse`'s version takes priority (unless `Pegasus` overrides it, like `speak()` in lines 25–27).

**The constructor (lines 10–19)**
- Line 11 builds a complete `Horse` instance (with `name`, `age`, `color`, and metatable `Pegasus`).
- Lines 12–16 create a temporary `Eagle` instance and copy over any properties that aren't already set (`rawget(instance, k) == nil`), bringing in `wingspan` without overwriting `name` or `age`.
- Line 17 adds `Pegasus`'s own `aura` property.

### Encapsulation and complete objects: a `Set` class

To bring everything together—constructors, `__call`, encapsulation, defensive checks, operators, iteration, and string formatting—let's build a `Set` class.

A **set** is a collection of unique elements with no duplicates and no guaranteed order, supporting mathematical set operations like union (`+`), intersection (`*`), difference (`-`), and subset comparisons (`<`, `<=`).

##### The `Set` class

<pre class="language-slua line-numbers"><code class="language-slua">-- set class

local Set = {}
Set.__index = Set

setmetatable(Set, {
    __call = function(t, ...)
        return Set:new(...)
    end,
})

function Set:new(...)
    local iset = if typeof((...)) == "table" then ... else {...}
    local set = {}
    for index, element in ipairs(iset) do
        set[element] = true
    end
    local res = setmetatable({ _set = set }, self)
    table.freeze(res)
    return res
end

function Set:update(...)
    local iset = if typeof((...)) == "table" then ... else {...}
    for index, element in ipairs(iset) do
        self._set[element] = true
    end
end

function Set:add(element)
    self._set[element] = true
end

function Set:remove(element)
    assert(self._set[element], `Cannot remove {element}: element not found in the set`)
    self._set[element] = nil
end

function Set:discard(element)
    self._set[element] = nil
end

function Set:has(element)
    return self._set[element] ~= nil
end

function Set:len()
    local count = 0
    for _ in self._set do
        count += 1
    end
    return count
end

function Set:clear()
    for element in self._set do
        self._set[element] = nil
    end
end

function Set:list()
    local res = {}
    for element in self._set do
        table.insert(res, element)
    end
    return res
end

function Set:copy()
    local copy = {}
    for element in self._set do
        table.insert(copy, element)
    end
    return Set(copy)
end

function Set:pop()
    local res = next(self._set)
    if res ~= nil then
        self._set[res] = nil
    end
    return res
end

function Set:isdisjoint(other)
    assert(getmetatable(other) == Set, "Parameter must be of type Set")
    for element in self._set do
        if other._set[element] then
            return false
        end
    end
    return true
end

function Set.__add(A, B)  -- union
    assert(getmetatable(A) == Set and getmetatable(B) == Set, "Operands must be of type Set")
    local res = {}
    for element in pairs(A._set) do
        table.insert(res, element)
    end
    for element in pairs(B._set) do
        table.insert(res, element)
    end
    return Set(res)
end

function Set.__mul(A, B)  -- intersection
    assert(getmetatable(A) == Set and getmetatable(B) == Set, "Operands must be of type Set")
    local res = {}
    for element in pairs(A._set) do
        if B._set[element] then
            table.insert(res, element)
        end
    end
    return Set(res)
end

function Set.__sub(A, B)  -- difference
    assert(getmetatable(A) == Set and getmetatable(B) == Set, "Operands must be of type Set")
    local res = {}
    for element in pairs(A._set) do
        if not B._set[element] then
            table.insert(res, element)
        end
    end
    return Set(res)
end

function Set.__pow(A, B)  -- symmetric difference
    assert(getmetatable(A) == Set and getmetatable(B) == Set, "Operands must be of type Set")
    local res = {}
    for element in pairs(A._set) do
        if not B._set[element] then
            table.insert(res, element)
        end
    end
    for element in pairs(B._set) do
        if not A._set[element] then
            table.insert(res, element)
        end
    end
    return Set(res)
end

function Set.__eq(A, B)  -- equal
    assert(getmetatable(A) == Set and getmetatable(B) == Set, "Operands must be of type Set")
    for element in pairs(A._set) do
        if not B._set[element] then
            return false
        end
    end
    for element in pairs(B._set) do
        if not A._set[element] then
            return false
        end
    end
    return true
end

function Set.__lt(A, B)  -- proper subset
    assert(getmetatable(A) == Set and getmetatable(B) == Set, "Operands must be of type Set")
    for element in pairs(A._set) do
        if not B._set[element] then
            return false
        end
    end
    for element in pairs(B._set) do
        if not A._set[element] then
            return true
        end
    end
    return false
end

function Set.__le(A, B)  -- subset or equal
    assert(getmetatable(A) == Set and getmetatable(B) == Set, "Operands must be of type Set")
    for k in pairs(A._set) do
        if not B._set[k] then return false end
    end
    return true
end

function Set:__len()
    return self:len()
end

function Set:__iter()
    return pairs(self._set)
end

function Set:__tostring()
    local res = {}
    for element in pairs(self._set) do
        table.insert(res, tostring(element))
    end
    return table.concat(res, ", ")
end</code></pre>

##### How the `Set` class works

**Dual metatables (lines 3–10)**
- `Set` itself is the metatable assigned to every set *instance* (`Set.__index = Set` on line 4).
- The anonymous table in `setmetatable(Set, ...)` (lines 6–10) is the metatable for the `Set` *class* table.
- It defines `__call` so we can write `Set("a", "b")` or `Set{"a", "b"}` instead of `Set:new(...)`.

**Flexible constructor (lines 12–21)**
- Line 13 uses `typeof((...))` to accept either a single array table (`Set({"apple", "banana"})` or `Set{"apple", "banana"}`) or separate arguments (`Set("apple", "banana")`).
  - The extra parentheses perform expression adjustment, forcing `...` to evaluate to a single value (the first argument, or `nil` if none were passed) so calling `Set()` with no arguments doesn't error inside `typeof()`.
- Line 16 stores each element as a **key** with value `true` (`set[element] = true`), automatically discarding any duplicates.

**Encapsulation — "safe but minimal" (lines 18–19, 34–41, 86)**
- Instead of placing elements directly at the top level of the instance (where an element named `"add"` or `"clear"` would collide with a method name!), we store them inside a private table `self._set`. Starting internal fields with `_` is the SLua convention marking them as private.
- `table.freeze(res)` (line 19) freezes the outer instance wrapper `{ _set = set }`. Because `table.freeze()` is shallow, it stops accidental mistakes like adding or overwriting fields directly on the instance (`mySet.foo = 1` throws an error), while still allowing `Set` methods to modify `self._set`.
- It doesn't block someone who intentionally accesses `mySet._set`, and that is by design: SLua favors lightweight code that protects against common mistakes without heavy overhead.
- `assert()` is used selectively where errors matter: `remove()` (line 35) raises an error if the element isn't present (while `discard()` on lines 39–41 silently ignores missing elements), and `isdisjoint()` and the operators verify that arguments are actually `Set`s with `getmetatable(...) == Set`.

**Arithmetic operators and mixed-type dispatch (lines 95–143)**
- `__add` (`+`, union), `__mul` (`*`, intersection), `__sub` (`-`, difference), and `__pow` (`^`, symmetric difference) all return a new `Set`.
- What happens if you mix a `Set` with another type using `+`?
  - `mySet + "Hello"` or `42 + mySet`: only `mySet` has `__add`, so `Set.__add` runs and throws `"Operands must be of type Set"`.
  - `mySet + myVec` (where `myVec` is a `flatVector` that *also* defines `__add`): SLua checks the **left** operand first (`mySet`), runs `Set.__add`, and throws `"Operands must be of type Set"`.
  - `myVec + mySet`: SLua checks the left operand (`myVec`) first and runs `flatVector.__add`, which doesn't check types and will fail when trying to read `.x` from `mySet`.

**Comparison operators and why `__le` matters (lines 145–181)**
- SLua has metamethods for `__eq` (`==`), `__lt` (`<`), and `__le` (`<=`), and derives the remaining three automatically:
  - `a ~= b` runs `not (a == b)` using `__eq`.
  - `a > b` runs `b < a` using `__lt`.
  - `a >= b` runs `b <= a` using `__le`.
- If `__le` is omitted, SLua falls back to `not (b < a)` using `__lt`, which only works when every pair of values has a strict total order. That fallback breaks in two cases:
  - **Numbers with `NaN`** : any comparison with `NaN` is `false`, so `not (b < a)` would wrongly evaluate to `true`.
  - **Partial orders like sets** : for `A = Set{1}` and `B = Set{2}`, `B < A` is `false`, so `not (B < A)` would wrongly say `A <= B` is `true`! Defining `__le` explicitly (lines 175–181) ensures subset checks work properly.

**SLua integration (lines 183–197)**
- `__len` enables `#mySet`, `__iter` enables `for element in mySet do`, and `__tostring` formats the elements when printing.

##### Using and testing `Set`

<pre class="language-slua line-numbers"><code class="language-slua">local function printSet(name, set)
    print(name .. " = {" .. tostring(set) .. "} (size: " .. #set .. ")")
end

-- Create sets (duplicates are automatically removed)
local fruits = Set({"apple", "banana", "kiwi", "banana"})
local veggies = Set{"carrot", "broccoli", "kiwi"}
local mythical = Set{"unicorn", "dragon", "phoenix"}
local emptySet = Set{}

printSet("fruits", fruits)      --> fruits = {apple, kiwi, banana} (size: 3)
printSet("veggies", veggies)    --> veggies = {broccoli, kiwi, carrot} (size: 3)
printSet("mythical", mythical)  --> mythical = {dragon, unicorn, phoenix} (size: 3)
printSet("emptySet", emptySet)  --> emptySet = {} (size: 0)

-- Add, remove, discard, pop
fruits:add("durian")
printSet("fruits after adding durian", fruits)
--> fruits after adding durian = {apple, durian, kiwi, banana} (size: 4)

veggies:remove("broccoli")
printSet("veggies after removing broccoli", veggies)
--> veggies after removing broccoli = {kiwi, carrot} (size: 2)

veggies:discard("celery")  -- safe even though "celery" is not in the set
printSet("veggies after discarding celery", veggies)
--> veggies after discarding celery = {kiwi, carrot} (size: 2)

local popped = mythical:pop()
print("Mythical set pop: " .. (popped or "empty"))
--> Mythical set pop: dragon
printSet("mythical after pop", mythical)
--> mythical after pop = {unicorn, phoenix} (size: 2)

-- Set algebra operators
local market = fruits + veggies
printSet("market (fruits + veggies)", market)
--> market (fruits + veggies) = {carrot, kiwi, apple, durian, banana} (size: 5)

local traitors = fruits * veggies
printSet("traitors (fruits * veggies)", traitors)
--> traitors (fruits * veggies) = {kiwi} (size: 1)

local pureFruit = fruits - veggies
printSet("pureFruit (fruits - veggies)", pureFruit)
--> pureFruit (fruits - veggies) = {apple, durian, banana} (size: 3)

local weirdMix = mythical ^ fruits
printSet("weirdMix (mythical ^ fruits)", weirdMix)
--> weirdMix (mythical ^ fruits) = {unicorn, kiwi, apple, phoenix, durian, banana} (size: 6)

-- Comparisons and checks
print("emptySet is disjoint with fruits?", tostring(emptySet:isdisjoint(fruits)))   --> true
print("fruits <= market?", tostring(fruits <= market))                              --> true
print("veggies <= market?", tostring(veggies <= market))                            --> true

local fruitsCopy = fruits:copy()
print("fruitsCopy equals fruits?", tostring(fruitsCopy == fruits))                  --> true

-- Testing an expected error with pcall()
local status, err = pcall(function() veggies:remove("pizza") end)
print("Removing 'pizza':", status and "Succeeded?" or "Failed as expected!", err or "")
--> Removing 'pizza': Failed as expected! Cannot remove pizza: element not found in the set

-- Clear, update, has, and length
mythical:clear()
printSet("mythical after clear", mythical)  --> mythical after clear = {} (size: 0)
print("Length of mythical:", #mythical)     --> Length of mythical: 0

fruits:update({"elderberry", "fig"})
fruits:update(Set{"grape", "honeydew"}:list())
printSet("fruits after update", fruits)
--> fruits after update = {honeydew, grape, kiwi, fig, apple, elderberry, durian, banana} (size: 8)

print("Do fruits have durian?", tostring(fruits:has("durian")))  --> true
print("Do fruits have pizza?", tostring(fruits:has("pizza")))    --> false
print("Length of fruits:", #fruits)                              --> 8

for fruit in fruits do
    print("Fruit:", fruit)
end</code></pre>

Notice two details in the tests above:
- **Element order is arbitrary** : Because sets store elements as hash keys in `_set`, the exact order printed by `tostring()` or returned by `pop()` can vary.
- **Testing expected errors with `pcall()` (lines 61–63)** : Wrapping `veggies:remove("pizza")` in `pcall()` catches the `assert()` error cleanly instead of crashing the script, letting us verify that error handling works as intended.

### Summary

SLua implements Object-Oriented Programming using tables, metatables, and a handful of lightweight conventions.

**Standard class blueprint**
- **Combined class & metatable** : Store methods and instance metamethods in one table with `MyClass.__index = MyClass`.
- **Constructor (`:new`)** : Build the instance table and attach the metatable with `setmetatable({ ... }, self)`. Using `self` instead of hardcoding `MyClass` lets subclasses reuse the constructor.
- **Direct class calls (`__call`)** : Attach a separate metatable to the class table itself (`setmetatable(MyClass, { __call = function(t, ...) return MyClass:new(...) end })`) to instantiate with `MyClass(...)` instead of `MyClass:new(...)`.

**Methods, `self`, and operators**
- **Colon syntax (`:`)** : Defining `function MyClass:method(...)` gives the function an automatic `self` parameter; calling `obj:method(...)` passes `obj` as `self`.
- **Method chaining** : Returning `self` from action or setter methods allows chaining calls like `obj:step1():step2()`.
- **Operators** : Binary metamethods (`__add`, `__sub`, `__mul`, `__eq`, `__lt`, `__le`, etc.) receive `(left, right)` and use `.` instead of `:` because they have no `self`.
- **Explicit `__le`** : Always define `__le` if values can lack a strict total order (such as subsets in `Set` or floating-point `NaN`), rather than letting SLua fall back to `not (b < a)`.

**Inheritance & polymorphism**
- **Single inheritance** : Set `Child.__index = Child` and `setmetatable(Child, { __index = Parent })`.
- **Reusing the parent constructor** : Call `Parent.new(self, ...)` with `.` (not `:`) inside `Child:new()` so the new instance receives `Child`'s metatable.
- **Overriding methods** : Defining a method with the same name on `Child` overrides `Parent`'s version.
- **Calling parent methods ("super")** : To extend a parent method rather than replace it, call `Parent.method(self, ...)` with `.` so `self` remains the child instance.
- **Metamethods in subclasses** : Metamethods like `__tostring` are read directly from an instance's metatable rather than through `__index`, so subclasses define their own when needed.
- **Abstract base classes** : Add `assert(self ~= BaseClass, ...)` inside `BaseClass:new()` to prevent creating instances of a class meant only to be inherited.
- **Multiple inheritance** : Point `__index` on the child class's metatable to a lookup function (`return ParentA[key] or ParentB[key]`) and copy non-conflicting properties from additional parents in `new()`.

**Encapsulation & safety ("safe but minimal")**
- **Private fields (`_`)** : Prefix internal properties with `_` (such as `self._set`) by convention to signal they shouldn't be accessed directly.
- **Shallow protection (`table.freeze`)** : Freezing the instance table prevents accidental typos or stray keys on the object itself while still letting methods mutate nested internal tables like `self._set`.
- **Type checks (`getmetatable` & `assert`)** : SLua favors speed and minimal checks, trusting callers by default; when validation is important, check `getmetatable(obj) == MyClass` with `assert()`, and test expected failures with `pcall()`.
