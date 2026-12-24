---
layout: default
title: Upcoming Features
slua_beta: true
---

## Upcoming Luau Features in SLua

**IMPORTANT!!!** These features are **NOT** in SLua yet. They will arrive in a more or less near future.

Some of them are already released in Luau, they can be used here:
- Roblox Studio: <https://create.roblox.com/docs/studio/setting-up-roblox-studio#installing-studio>
- Luau Playground: <https://play.luau.org>

Others are in development in Luau.

### const

*status in Luau: released, we can use it in Luau, coming in the next SLua release.*

The **const** keyword is designed for declaring local variables that cannot be reassigned after their initial value is set, providing a way to enforce read-only variables within a script.

**const** offers several practical benefits for codebase maintenance, safety, and development workflow:
- Accidental Reassignment Protection: Restricting reassignment helps eliminate accidentally overwriting of variables or functions.
- Clear Developer Intent: Using constant declarations makes code more self-documenting. It explicitly communicates which variables are intended to remain unchanged throughout their lifecycle.
- Early Bug Detection: Because reassignment is checked at the compiler level, tools like linters and script analyzers can detect invalid reassignments immediately.
- Optimization Potential: When the compiler has a guarantee that a local variable will not be reassigned, it can optimize bytecode generation more effectively.

It can be used in any context where a local variable declaration is valid, with **const** instead of **local**. They must be initialized in the declaration:

<pre class="language-sluab"><code class="language-sluab">-- declaring constants
const x = 5
const tab = { a = 1 }

const a, b = 1, 2

const function f()
  -- do something
end

-- they can be initialized to nil
const val = tab.b</code></pre>

A **const** variable is equivalent to a variable declared with **local** however **const** variables cannot be reassigned after they are initialized.

A key aspect of the const keyword is the distinction between binding immutability and value immutability:
- Binding Immutability: Once a variable is declared with the **const** keyword, the variable name is permanently bound to the initialized reference. The compiler will prevent any subsequent attempt to reassign that variable to a different value.
- Value Immutability: **const** does not make the underlying data structure deeply immutable.
  - For primitive types (such as numbers, booleans, and strings), the variable is effectively constant because the types themselves cannot be mutated.
  - For reference types (such as tables), the variable cannot be reassigned to point to a new table, but the internal elements or properties of the table can still be modified.

<pre class="language-sluab"><code class="language-sluab">-- constant tables

-- constant tables can be modified
const tab = { count = 0 }
tab.count += 1 -- ok (modifying the table)
-- tab = {}    -- error (reassigning the constant)

-- we need to freeze the table for full immutability
const tabFrozen = table.freeze({
	count = 0,
})
-- tabFrozen.count += 1 -- error (modifying a frozen table)
-- tabFrozen = {}       -- error (reassigning the constant)</code></pre>

Constant support standard scoping and shadowing rules, meaning a constant can still be shadowed by a new declaration in a nested or subsequent scope:
<pre class="language-sluab"><code class="language-sluab">-- shadowing constants
const a = 1
do
	const a = 2 -- ok: new constant in inner scope
end

const b = 1
const b = 2 -- also ok: redeclaring a constant in same scope</code></pre>

**const** is a contextual keyword that is only valid in positions where **local** is valid. This makes the introduction fully backwards compatible with existing code:
<pre class="language-sluab"><code class="language-sluab">-- using const as identifier (but better don't do it)
const const = 1
print(const) --> 1</code></pre>

*Luau RFC: [Const Keyword](https://rfcs.luau.org/const-keyword.html)*

### math library constants

*status in Luau: released, we can use it in Luau, coming in the next SLua release.*

New constants added to the math library:

<pre class="language-slua"><code class="language-sluab">-- new constants
print(math.nan)	   -- > nan                      -- 0/0
print(math.e)      -- > 2.71828182845904523536	 -- math.exp(1)
print(math.phi)	   -- > 1.61803398874989484820	 -- the golden ratio
print(math.sqrt2)  -- > 1.41421356237309504880	 -- math.sqrt(2)
print(math.tau)	   -- > 6.28318530717958647692	 -- 2 * math.pi</code></pre>

*Luau RFC: [Math constants](https://rfcs.luau.org/math-constants.html)*

### coroutine.finally

*status in Luau: released, we can use it in Luau, coming in the next SLua release.*

**`coroutine.finally`** registers a callback function on a coroutine that automatically runs when the coroutine reaches a terminal state—whether it returns normally, throws an unhandled error, or is closed with `coroutine.close`.

This provides a simple, composable way to handle cleanup (such as closing child coroutines or releasing resources) and observe task completion without needing to wrap `coroutine.resume` or poll `coroutine.status`.

##### Signature & Callback Behavior

`coroutine.finally(co, callback)`

When `co` terminates, `callback` is invoked with a `status` string and any relevant result values:
- **`"finished"`:** `callback("finished", ...results)` — The coroutine returned normally. All return values are forwarded to the callback.
- **`"error"`:** `callback("error", err)` — The coroutine stopped due to an unhandled error. The error value is passed as the second argument.
- **`"cancelled"`:** `callback("cancelled")` — The coroutine was closed externally via `coroutine.close`. No extra arguments are passed.

##### Key Rules
- **Multiple callbacks:** You can register multiple callbacks on the same coroutine (useful when independent systems observe the same task). They run in **LIFO** order (last registered, first called).
- **Synchronous execution:** Callbacks fire once, right before `coroutine.resume` or `coroutine.close` returns to its caller.
- **Active coroutines only:** `co` must be a coroutine created with `coroutine.create` that has not already finished (registering on a `"dead"` coroutine throws an error).

<pre class="language-sluab"><code class="language-sluab">-- tracking coroutine outcomes with coroutine.finally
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

<pre class="language-sluab"><code class="language-sluab">-- automatic cleanup: closing a child coroutine when its parent stops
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

*Luau RFC: [coroutine.finally](https://rfcs.luau.org/function-coroutine-finally.html)*

### buffer library vectors

*status in Luau: released, we can use it in Luau, coming in the next SLua release.*

The **`buffer.readvectorf32*`** and **`buffer.writevectorf32*`** functions let you read and write `vector` values directly from a `buffer` as contiguous 32-bit floating-point (`f32`) numbers in a single call.

Instead of manually calling `buffer.readf32` or `buffer.writef32` multiple times for each component, you can pack and unpack 2D or 3D vectors directly—making binary serialization of positions, velocities, and coordinates faster and cleaner.

##### Functions & Byte Sizes

`buffer.readvectorf32x2(b: buffer, offset: number): vector`  
- Reads 8 bytes (two `f32` values) at `offset` into `x` and `y`, setting `z` to `0`.

`buffer.readvectorf32x3(b: buffer, offset: number): vector`  
- Reads 12 bytes (three `f32` values) at `offset` into `x`, `y`, and `z`.

`buffer.writevectorf32x2(b: buffer, offset: number, value: vector): ()`  
- Writes 8 bytes (`value.x` and `value.y` as `f32`) starting at `offset` (ignoring `value.z`).

`buffer.writevectorf32x3(b: buffer, offset: number, value: vector): ()`  
- Writes 12 bytes (`value.x`, `value.y`, and `value.z` as `f32`) starting at `offset`.

*Note: `buffer.readvectorf32x4` and `buffer.writevectorf32x4` (16 bytes) also exist when the Luau VM is configured for 4-component vectors, not in SLua*

##### Key Rules
- **Contiguous little-endian `f32` layout:** Writing a vector is identical to writing consecutive `f32` values (`offset`, `offset + 4`, `offset + 8`, ...), so these functions are fully interoperable with `buffer.readf32` and `buffer.writef32`.
- **0-based offsets & bounds checking:** Just like other `buffer` functions, `offset` is 0-based, and reading or writing past the end of the buffer throws `"buffer access out of bounds"`.

<pre class="language-sluab"><code class="language-sluab">-- reading and writing 2D/3D vectors and interoperating with readf32
local b = buffer.create(20) -- 8 bytes (x2) + 12 bytes (x3)

-- Write a 2D vector (8 bytes: offsets 0..7)
buffer.writevectorf32x2(b, 0, vector.create(1.5, -2.25, 99))
local v2 = buffer.readvectorf32x2(b, 0)
print(v2.x, v2.y, v2.z) -- Output: 1.5  -2.25  0 (z is zeroed)

-- Write a 3D vector (12 bytes: offsets 8..19)
buffer.writevectorf32x3(b, 8, vector.create(3, 4, 5))
local v3 = buffer.readvectorf32x3(b, 8)
print(v3.x, v3.y, v3.z) -- Output: 3  4  5

-- Equivalent to reading contiguous f32 values
print(buffer.readf32(b, 8), buffer.readf32(b, 12), buffer.readf32(b, 16)) -- Output: 3  4  5</code></pre>

<pre class="language-sluab"><code class="language-sluab">-- packing an array of 3D vectors tightly into a buffer
local STRIDE = 12 -- 3 components * 4 bytes per f32
local points = {
    vector.create(10, 20, 30),
    vector.create(-5, 0, 12.5),
    vector.create(1.25, 2.5, 3.75),
}

local buf = buffer.create(#points * STRIDE)

for i, pos in points do
    buffer.writevectorf32x3(buf, (i - 1) * STRIDE, pos)
end

-- Read the second vector back
local second = buffer.readvectorf32x3(buf, 1 * STRIDE)
print(second.x, second.y, second.z) -- Output: -5  0  12.5</code></pre>

### class

*status in Luau: implemented, in testing, not released.*

The native **class** feature is a built-in language construct designed to define object-oriented class structures directly.

It introduces dedicated contextual keywords (such as `class`, `open`, `extends`, and visibility modifiers like `public` and `private`) to natively declare constructor behaviors, instance fields, inheritance, and methods.

##### Comparing: Metatable-Based OOP vs. Native Classes

**The Metatable Way (Traditional)**
- Traditionally, Lua emulates object-oriented programming (OOP) using prototype-based patterns via standard tables and metatables. An instance is created by assigning a table a metatable whose fallback metamethod points to a prototype table containing the class's methods.
- While functional, this approach has several drawbacks:
  - **Boilerplate Code:** Every class requires repetitive boilerplate to hook up the metatable, configure the index fallback, and define custom instantiation behaviors.
  - **No Built-in Encapsulation:** Standard tables do not easily support private or protected fields without creating separate closures for every instance, which causes high memory overhead.
  - **Fragile Type Annotations:** Type-checking metatables in Lua is complex. To make classes type-safe in strict mode, developers must often write verbose type aliases, manually separate instance properties from methods, and manage complex intersection types.

**The Native class Way (New)**
- Instead of relying on runtime table manipulation, native classes allow us to declare the entire structure of an object within a single, cohesive block. Instance fields, accessibility modifiers, initialization parameters, inheritance, and methods are defined formally. This shifts class definition from a dynamic, emulated runtime mechanism to a structured, compile-time construct.
- Key Advantages of Native Classes:
  - **Standardized Syntax:** By introducing dedicated keywords for class declarations, the feature establishes a uniform way to write object-oriented code. This reduces the variety of custom class implementations across different libraries and frameworks, making large codebases easier to read, maintain, and share.
  - **Encapsulation and Access Control:** The introduction of access modifiers (`public` and `private`) provides formal boundaries for class interfaces. This prevents external scripts from modifying or accessing internal class states, which was previously difficult to enforce cleanly using standard tables.
  - **Performance and Cache Locality:** Standard tables are dynamically sized, hashed structures, and resolving methods through metatables requires traversing index chains at runtime. Native classes allow the virtual machine to allocate instances with a fixed, predictable memory layout. This improves cache locality and enables the compiler to optimize property and method lookups.
  - **Direct Type-System Integration:** Metatable-based classes are difficult for Lua's gradual type checker to analyze. Native classes resolve this by allowing the type checker to easily recognize and validate properties, method signatures, and constructor requirements out of the box, without requiring manual and fragile type-mapping boilerplate.

<pre class="language-sluab"><code class="language-sluab">-- example of class
class Point
    public x: number
    public y: number

    function __init(self, x: number, y: number)
        self.x = x
        self.y = y
    end

    function length(self)
        return math.sqrt(self.x * self.x + self.y * self.y)
    end

    function __add(self, other: Point)
        return Point(self.x + other.x, self.y + other.y)
    end

    function __tostring(self)
        return `Point \{ x = {self.x}, y = {self.y} \}`
    end
end

local p = Point(3, 4)
print(`my point: {p}  length = {p:length()}`)</code></pre>

##### Class Declarations & Scope
Class definitions are a block construct, enclosed in **class** and **end**:
- Classes can be declared at the top level or locally inside functions and blocks using **local class** (which also allows shadowing an existing class name within a local scope).
- By default, classes are closed and cannot be inherited from. To allow a class to be extended, prefix it with **open** (`open class` or `local open class`).
- Within a class block, two declarations are allowed: **fields** and **methods**.

##### Fields & Visibility
- Fields are introduced with the **public** or **private** keyword, and optionally accept Luau type annotations (e.g., `public x: number`). In the future, **const** may also be added.
- Uninitialized fields default to `nil`.
- **public** fields can be read and written from anywhere, including dynamically with bracket notation (`obj["x"]`). Reading or writing a nonexistent property throws an error.
- **private** fields are only accessible from inside methods of the declaring class (whether on `self` or on another instance of that class). Attempting to access them from external code, or even from a subclass, raises an error.
	- **private** members must use a single leading underscore (double underscores `__` are reserved for `__init` and metamethods).
	- **Gotcha with tables:** Inside a class method body, any dot access `.` with an underscore-prefixed name (such as `tbl._key`) is treated as a private field access on the declaring class, even if `tbl` is a regular table. To access an underscore-prefixed key on a table inside a method, use bracket notation (`tbl["_key"]`). Conversely, bracket notation (`self["_x"]`) cannot be used to dynamically access private fields.

<pre class="language-sluab"><code class="language-sluab">-- private fields are accessible across instances of the declaring class
class Money
    private _cents: number

    function __init(self, cents: number)
        self._cents = cents
    end

    function __eq(self, other)
        return self._cents == other._cents
    end

    function plus(self, other)
        return Money(self._cents + other._cents)
    end

    function cents(self)
        return self._cents
    end
end

print(Money(150):plus(Money(25)):cents()) -- Output: 175
print(Money(100) == Money(100))         -- Output: true</code></pre>

##### Methods (Instance & Static)
- Methods are introduced with the **function** keyword. Both **public function** and **private function** are permitted (methods are public by default).
- Methods defined on class objects can be accessed either via **Class.method()** or **instance:method()** syntax:
  - If a method’s first argument is named **self**, it should be invoked with the **instance:method()** call syntax. This is not strictly required, but the compiler and optimizers may deoptimize code that doesn’t.
  - If a method accepts no arguments or if its first argument is not named **self**, it should be invoked via the **Class.method()** syntax. This is the same as “static methods” from other languages.
- **private** instance and static methods follow the same encapsulation rules as private fields and can only be called from within methods of the declaring class.
- Methods are read-only and cannot be reassigned or overwritten at runtime on either the class or an instance.

##### Constructors & Instantiation (`__init`)
To create a new instance of a class, we invoke the class as if it were a function:
- **Custom constructor (`__init`):** Defining `function __init(self, ...)` lets you accept custom arguments when calling `ClassName(...)`. Any return value from `__init` is discarded during instantiation.
- **Default table constructor:** If no `__init` is defined (and neither the class nor any ancestor defines `private` fields or `__init`), calling the class requires a single table containing initial values for its public fields (e.g., `Point { x = 1, y = 2 }`). Any omitted fields default to `nil`, though calling the class with no arguments at all (e.g., `Point()`) raises an error, use `Point {}` instead.
- **Classes with `private` fields:** Any class that declares (or inherits) `private` fields must define an `__init` constructor; the default table constructor cannot be used.
- **Explicit calls:** You can explicitly call `instance:__init(...)` on an existing object to re-initialize it, or call `BaseClass.__init(self, ...)` from a subclass constructor.
- **No automatic table mapping with `__init`:** Once a class defines `__init`, the default table constructor is replaced, calling `ClassName { x = 1 }` will pass that table as the first argument to `__init` rather than automatically populating fields.

<pre class="language-sluab"><code class="language-sluab">-- default table constructor (partial fields + bracket access)
class Box
    public item
    public count
end

local b = Box { item = "gold coin" } -- count defaults to nil
print(b.item, b.count)               -- Output: gold coin  nil

b["count"] = 3                       -- dynamic access with brackets
print(b["item"], b.count)            -- Output: gold coin  3</code></pre>

<pre class="language-sluab"><code class="language-sluab">-- custom constructor with varargs
class Variadic
    public sum: number

    function __init(self, ...)
        local s = 0
        for _, v in {...} do
            s += v
        end
        self.sum = s
    end
end

local v = Variadic(1, 2, 3, 5)
print(v.sum) -- Output: 11</code></pre>

##### Inheritance (`open` and `extends`)
Classes support single (and multi-level) inheritance using **open** and **extends**:
- Mark a base class with **open class** so that other classes can extend it using `class Child extends Parent`.
- Child classes inherit all **public** fields, instance methods, static methods, and metamethods from their ancestors.
- Child classes can override methods (with virtual dispatch through `self:method()`) and call the parent implementation explicitly via `Parent.method(self, ...)`.
- **Rules and restrictions:**
  - **Constructors are not inherited:** If a base or ancestor class defines `__init` or has `private` fields, the child class must define its own `__init` (typically delegating to `Parent.__init(self, ...)`).
  - **No public field overriding:** A child class cannot redeclare a `public` field that already exists in an ancestor class. (`private` fields with the same name in a parent and child are kept separate and do not collide.)
  - **No comparison metamethod overriding:** Child classes cannot override `__eq`, `__lt`, or `__le`.

<pre class="language-sluab"><code class="language-sluab">-- constructor delegation and calling parent methods
open class Animal
    public species: string

    function __init(self, species: string)
        self.species = species
    end

    function speak(self)
        return "..."
    end
end

class Cat extends Animal
    public name: string

    function __init(self, name: string)
        Animal.__init(self, "Felis catus")
        self.name = name
    end

    function speak(self)
        return `{self.name} says meow! ({Animal.speak(self)})`
    end
end

local c = Cat("Whiskers")
print(c:speak()) -- Output: Whiskers says meow! (...)</code></pre>

<pre class="language-sluab"><code class="language-sluab">-- virtual dispatch via self
open class Shape
    public sides: number

    function perimeter(self)
        return self.sides * self:sideLength()
    end

    function sideLength(self)
        return 1
    end
end

class RegularPolygon extends Shape
    public length: number

    function sideLength(self)
        return self.length
    end
end

local rp = RegularPolygon { sides = 6, length = 5 }
-- perimeter() is inherited from Shape, but calls RegularPolygon's sideLength()
print(rp:perimeter()) -- Output: 30</code></pre>

##### Metamethods
Classes can define the following metamethods. They all work just like they do on a metatable:
- `__unm`, `__add`, `__sub`, `__mul`, `__div`, `__idiv`, `__mod`, `__pow`
- `__eq`, `__lt`, `__le`
- `__concat`, `__tostring`
- `__call`, `__iter`
- `__len`

SLua might also define **`__tojson`**.

**Note:** Metamethods declared in a class apply to **instances** (`object`), not to the **class** itself. Calling `ClassName(...)` always constructs an instance rather than invoking `__call`, and `tostring(ClassName)` always returns the default `"class: ..."` string even if `__tostring` is defined.

<pre class="language-sluab"><code class="language-sluab">-- making an object iterable with __iter
class Set
    function __iter(self)
        return next, {1, 2, 3, 4}
    end
end

local s = Set {}
for k, v in s do
    print(k, v)
end</code></pre>

<pre class="language-sluab"><code class="language-sluab">-- making objects sortable with __lt
class Entry
    public priority: number
    public name: string

    function __lt(self, other)
        return self.priority < other.priority
    end
end

local entries = {
    Entry { priority = 2, name = "Second" },
    Entry { priority = 1, name = "First" },
}
table.sort(entries)
print(entries[1].name, entries[2].name) -- Output: First  Second</code></pre>

##### New Datatypes: `"class"` and `"object"`
There are two new datatypes: **"class"** and **"object"**:
- The datatype **"class"** serves as a factory for instances of the class and as a namespace for any functions that are defined on the class.
  - Class objects are read-only (immutable) at runtime, you cannot add, modify, or overwrite methods or keys on them.
  - Class objects use reference equality (`==` / `~=`), do not support relational comparisons (`<`, `<=`), and format as `"class: ..."` when passed to `tostring()`.
- The datatype **"object"** is the instance of the class, similar but not quite the same as a table.
  - **pairs**, **ipairs**, **getmetatable**, and **setmetatable** do not work on class instances. They also cannot be iterated over with the generic **for** loop (unless the class implements **__iter**).
  - Reading or writing a nonexistent class property throws an error. This makes it easy to disambiguate between a nonexistent property and a property whose value is `nil`.
  - Comparisons between instances work like tables: if **__eq** is not defined, object comparisons use reference equality. **__eq** is only invoked when both operands share the same `__eq` implementation (including between a parent and child class that inherit the same `__eq`).

<pre class="language-sluab"><code class="language-sluab">-- new datatypes "class" and "object"
class Cls end
local inst = Cls {}

type(Cls) == "class"
typeof(Cls) == "class"

type(inst) == "object"
typeof(inst) == "object"</code></pre>

##### The `class` Library
A new library for classes.

- **`class.isa(o: any, C: class): boolean`**  
  Returns `true` if the object `o` is an instance of class `C` (or any subclass of `C`), and `false` otherwise.
- **`class.classof(o: any): class?`**  
  Returns the most specific class of the object `o`, or `nil` if `o` is not a class instance (including if `o` is a class object itself).

<pre class="language-sluab"><code class="language-sluab">-- using Animal and Cat from above
local c = Cat("Whiskers")

print(class.classof(c) == Cat) -- Output: true (most specific class)
print(class.isa(c, Cat))       -- Output: true
print(class.isa(c, Animal))    -- Output: true

-- Non-instances (including class objects themselves) return nil / false
print(class.classof(Cat))      -- Output: nil
print(class.classof({}))       -- Output: nil
print(class.isa({}, Cat))      -- Output: false</code></pre>

Generic classes and `const` fields might be added in the future.

<pre class="language-sluab"><code class="language-sluab">-- example combining constructors, private fields, and inheritance
open class Spaceship
    -- Properties
    public name: string
    public shieldsActive: boolean
    private _fuel: number

    -- Constructor
    function __init(self, name: string, fuel: number)
        self.name = name
        self._fuel = fuel
        self.shieldsActive = false
    end

    -- Methods
    function toggleShields(self)
        self.shieldsActive = not self.shieldsActive
        local status = if self.shieldsActive then "ON" else "OFF"
        print(`Shields for {self.name} are now {status}.`)
    end

    function travel(self, distance: number)
        local fuelNeeded = distance * 0.5
        if self._fuel >= fuelNeeded then
            self._fuel -= fuelNeeded
            print(`{self.name} traveled {distance} lightyears. Fuel remaining: {self._fuel}`)
        else
            print(`{self.name} lacks the fuel to travel {distance} lightyears!`)
        end
    end
end

class CargoShip extends Spaceship
    public capacity: number

    function __init(self, name: string, fuel: number, capacity: number)
        Spaceship.__init(self, name, fuel)
        self.capacity = capacity
    end
end

-- Instantiation with __init
local myShip = Spaceship("Galactica", 100)
local hauler = CargoShip("Nostromo", 150, 500)

-- Calling methods on the instance
myShip:toggleShields()      -- Output: Shields for Galactica are now ON.
myShip:travel(40)           -- Output: Galactica traveled 40 lightyears. Fuel remaining: 80
myShip:travel(200)          -- Output: Galactica lacks the fuel to travel 200 lightyears!

-- Inheritance check
print(class.isa(hauler, Spaceship)) -- Output: true</code></pre>

*Luau RFC: [Classes](https://rfcs.luau.org/syntax-classes.html)* (this was the initial idea, it hasn't been updated since then)

### export

*status in Luau: implemented, in testing, not released.*

The **export** keyword serves as a mechanism to expose definitions from a module script so they can be accessed by other scripts that import it via **require()**.

**export** support variables and functions (**export local**, **export const**, and **export function**). This eliminates the need to manually construct and return a table at the end of a module script.

We can export types, variables, and functions at the top level of our module. The compiler automatically packages these into an exported module structure, meaning no return statement is needed at the bottom of the script.

The **export** contextual keyword is allowed anywhere before variable and function declarations at the top level of a module, including **local**, **const** and **function** declarations.

<pre class="language-sluab"><code class="language-sluab">-- exporting in a module script

-- Exporting variables (using local or const)
export local version = "1.0.0"
export const PI = 3.14159

-- Exporting a function (implicitly treated as const)
export function areaOfCircle(radius)
    return PI * (radius ^ 2)
end</code></pre>

Advantages of **export** compared to **return**
- Boilerplate: we just prefix top-level variables/functions with export, no need to define a local table, bind methods to it, and manually return it.
- Reassignability: exported values are immutable, protecting them from accidental reassignment.
- Performance Optimizations: immutability unlocks cross-module inlining and constant folding.

*Luau RFC: [Export by Value](https://rfcs.luau.org/export-keyword.html)*
