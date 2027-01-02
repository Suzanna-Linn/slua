---
layout: default
title: Tables
---

## TABLES

In SLua, a table is the fundamental and most versatile tool for organizing data.
- Think of a table as an organized box where every item we put inside (the **value**) has a unique label (the **key**) so we can look it up later.
- This combination of a key and its associated value is called a **key-value pair**, similar in structure to JSON objects or Second Life's Linkset Data.
- While other programming languages have separate data types for lists, arrays, dictionaries, and objects, SLua uses tables for all of them.
- Even SLua's built-in libraries, such as `table`, `string`, `math`, and `ll`, are tables containing functions and constants.
  - These built-in tables are read-only, so attempting to modify or add keys to them causes a runtime error.

Tables are flexible containers with very few rules about what they can hold:
- **Values** can be of any data type: numbers, strings, booleans, vectors, rotations, functions, and even other tables.
- **Keys** can also be almost any type, most commonly numbers or strings, as well as UUIDs, **except `nil` and `NaN`** (not-a-number, such as `0/0`).
- Assigning `nil` as a value removes that entry from the table, while trying to use `nil` or `NaN` as a key causes a runtime error. *(Note that an empty string `""` is a valid value and key, not `nil`.)*

A few important behaviors to keep in mind when working with tables:
- **Dynamic size:** Tables don't have a fixed size; they grow and shrink automatically as we add or remove items, up to the available script memory.
- **Stored in script memory:** Like any other variable, tables live in script memory and are cleared when the script is reset or saved.
- **Mutable and passed by reference:** Tables are modified directly in place, and variables store a *reference* to a table rather than a separate copy.
  - If we write `local copy = original`, both variables point to the exact same table; changing one also changes the other.

All tables work the same way under the hood, but in practice we mostly use them with two main "personalities":
- **As an array:** An ordered sequence of items where the keys are consecutive integer numbers starting at `1` (`1`, `2`, `3`, ...), ideal for a list of similar things like names or scores.
- **As a dictionary:** A collection of labeled information where keys are descriptive (like `"name"`, `"age"`, and `"city"` for a person, or a user's UUID).
  - Unlike arrays, dictionaries have no guaranteed order, entries are stored internally for fast lookup, so looping through them produces an unpredictable order.
- We can also **nest** tables inside one another, such as an array of dictionaries or a dictionary of dictionaries, to represent complex, structured data.

### Array tables

An **array table** is simply a regular table whose keys are consecutive integers starting from `1` (`1`, `2`, `3`, ...). We use arrays whenever order matters, or when we have a collection of similar items.

<pre class="language-slua line-numbers"><code class="language-slua">-- creating, reading, modifying, and joining into a string
local myTab = {}
local tabFruits = { "Apple", "Orange", "Banana" }

print(`We have {#tabFruits} fruits`)  --> We have 3 fruits

-- read and modify by index (1-based)
print(tabFruits[2])  --> Orange
tabFruits[3] = "Melon"
print(tabFruits[3])  --> Melon

-- join all elements into a single string
local myStr = table.concat(tabFruits, ", ")
print(myStr)  --> Apple, Orange, Melon</code></pre>

Let's look at the basics shown above:
- **Creating an array:** We enclose values inside `{ }` separated by commas. SLua automatically assigns consecutive integer keys starting at **`1`** (**1-based indexing**): `"Apple"` is at `1`, `"Orange"` is at `2`, and `"Banana"` is at `3`.
- **Reading and modifying:** Use square brackets `[index]` with the item's position.
- **Length (`#`):** Putting `#` before an array table returns how many elements it contains.
- **Converting to text (`table.concat`):** `table.concat(t, sep?, i?, j?)` joins array elements into a single `string`, placing the separator between each item.
  - `sep` is optional and defaults to `""` (joining items directly together with no separator).
  - Optional `i` and `j` indices let us join only a slice of the array from `i` through `j` (defaulting to `1` and `#t`).
  - Only works on **strings and numbers**. If the array contains booleans, tables, vectors, or other types, it throws a runtime error.
- **Proper arrays vs. sparse arrays:** All functions in the `table` library (and the `#` operator) are designed for **proper arrays**: tables with consecutive integer keys from `1` up to `#t` and no `nil` gaps ("holes"). If an array has missing indices in the middle, `#` and `table.*` functions will no longer behave reliably.

#### Adding and removing elements

<pre class="language-slua line-numbers"><code class="language-slua">local tabFruits = { "Apple", "Orange", "Melon" }

-- add to the end
tabFruits[#tabFruits + 1] = "Pear"
table.insert(tabFruits, "Mango")
print(`We have {#tabFruits} fruits`)  --> We have 5 fruits

-- insert at a specific position (shifts later elements up)
table.insert(tabFruits, 1, "Lemon")
table.insert(tabFruits, 3, "Grape")
print(table.concat(tabFruits, ", "))  --> Lemon, Apple, Grape, Orange, Melon, Pear, Mango

-- remove the last item, then remove the item at index 3
local lastFruit = table.remove(tabFruits)
local thirdFruit = table.remove(tabFruits, 3)
print(lastFruit, thirdFruit)          --> Mango    Grape
print(table.concat(tabFruits, ", "))  --> Lemon, Apple, Orange, Melon, Pear</code></pre>

Notice how adding and removing works in SLua:
- **Adding at the end:** Assigning to `tabFruits[#tabFruits + 1]` or calling `table.insert(tabFruits, "Mango")` appends a single value to the end of the array.
- **Inserting at a position:** Passing three arguments, `table.insert(t, index, value)`, inserts `value` *before* `index` and shifts all elements from `index` onward one spot to the right.
  - Keep `index` between `1` and `#t + 1`. Using a larger index leaves `nil` gaps in between, turning the table into a sparse array.
- **Removing elements:** `table.remove(t)` removes the last item, while `table.remove(t, index)` removes the item at `index` and shifts everything after it one spot to the left to close the gap.
- **In-place modification:** Both `table.insert()` and `table.remove()` modify the table directly in place
  - We do **not** reassign the result back to `tabFruits`. (`table.insert()` returns nothing, while `table.remove()` returns the element that was removed.)

#### Finding and sorting

<pre class="language-slua line-numbers"><code class="language-slua">local tabFruits = { "Lemon", "Apple", "Orange", "Melon", "Pear" }

-- find the exact position of an element
local indexOrange = table.find(tabFruits, "Orange")
print(indexOrange, tabFruits[indexOrange])  --> 3    Orange

-- insert a new fruit right after "Orange"
if indexOrange then
    table.insert(tabFruits, indexOrange + 1, "Kiwi")
end

-- sort alphabetically (or numerically for numbers)
table.sort(tabFruits)
print(table.concat(tabFruits, ", "))  --> Apple, Kiwi, Lemon, Melon, Orange, Pear</code></pre>

- **`table.find(t, value, init?)`** searches from index `1` (or from `init`, if provided; handy for finding repeated occurrences) for an **exact match** (wildcards are not supported) and returns its index, or `nil` if the value isn't found.
  - Because `table.insert(t, index, ...)` inserts *before* `index`, inserting at `indexOrange + 1` places the new element right *after* `"Orange"`.
- **`table.sort(t)`** sorts the array in place, alphabetically for strings and numerically for numbers.
  - All elements must be comparable with `<`; mixing incompatible types (such as numbers and strings) in the same array throws a runtime error. 
  - For custom sorting rules, `table.sort()` also accepts a comparison function as a second argument.

#### Adding multiple elements and combining arrays

<pre class="language-slua line-numbers"><code class="language-slua">local tabFruits = { "Apple", "Lemon", "Melon", "Orange", "Pear" }

-- append several individual values at once
table.append(tabFruits, "Mango", "Peach", "Pineapple")
print(table.concat(tabFruits, ", "))
--> Apple, Lemon, Melon, Orange, Pear, Mango, Peach, Pineapple

-- join another array onto the end
local tabJapaneseFruits = { "Yuzu", "Satsuma Mandarin", "Fuji Apple" }
table.extend(tabFruits, tabJapaneseFruits)
print(table.concat(tabFruits, ", "))
--> Apple, Lemon, Melon, Orange, Pear, Mango, Peach, Pineapple, Yuzu, Satsuma Mandarin, Fuji Apple

-- copy elements or slice a range with table.move()
local baseFruits = { "Apple", "Lemon", "Melon", "Orange", "Pear" }
local exoticFruits = { "DragonFruit", "Rambutan", "Lychee" }

-- copy all of exoticFruits onto the end of baseFruits (same as table.extend)
table.move(exoticFruits, 1, #exoticFruits, #baseFruits + 1, baseFruits)
print(table.concat(baseFruits, ", "))
--> Apple, Lemon, Melon, Orange, Pear, DragonFruit, Rambutan, Lychee

-- extract a slice (indices 2 to 4) into a brand-new array
local someFruits = table.move(baseFruits, 2, 4, 1, {})
print(table.concat(someFruits, ", "))
--> Lemon, Melon, Orange</code></pre>

When adding more than one item at a time, SLua gives us three options:
- **`table.append(t, v1, v2, ...)`** adds any number of individual values to the end of `t` in a single call.
- **`table.extend(t, otherArray)`** appends every element from `otherArray` to the end of `t`. It modifies `t` in place and also returns `t`, so we can chain calls when combining several arrays:
  - <code class="language-slua">table.extend(table.extend(tab1, tab2), tab3)</code>
- **`table.move(src, from, to, destIndex, dest)`** copies elements from index `from` through `to` in `src` into `dest`, starting at `destIndex`, and returns `dest`. `dest` is optional and defaults to `src`.
  - Despite its name, `table.move()` **copies** values rather than moving them; `src` stays unchanged unless `dest` is the same table as `src` (either passed explicitly or omitted).
  - Passing `{}` as `dest` with `destIndex` `1` is a handy way to copy a slice of an array into a new table (lines 23–25).
  - Unlike `table.insert()`, `table.move()` writes directly starting at `destIndex` without shifting existing items out of the way.

#### Looping through an array

<pre class="language-slua line-numbers"><code class="language-slua">local tabFruits = { "Apple", "Orange", "Banana", "Pear" }

-- loop with index and value
for i, fruit in ipairs(tabFruits) do
    print(`index {i} is {fruit}`)
end
--> index 1 is Apple
--> index 2 is Orange
--> index 3 is Banana
--> index 4 is Pear

-- ignore the index using _
for _, fruit in ipairs(tabFruits) do
    print(fruit)
end
--> Apple
--> Orange
--> Banana
--> Pear</code></pre>

**`ipairs(t)`** iterates through an array in order (`1`, `2`, `3`, ...), giving both the index (`i`) and the value (`fruit`) on each step, and stopping if it hits a `nil` gap.
- We can also iterate directly without `ipairs()` using a generalized `for` loop: <code class="language-slua">for i, fruit in tabFruits do</code>.
  - Note that generalized `for` actually behaves like `pairs()` rather than `ipairs()`; if a table has `nil` gaps or extra dictionary keys, it will visit those too in an unspecified order.
- Using `_` as the first variable name is a common convention to show that we don't need the index and only care about the value.

**`table.unpack(t)`** converts an array's elements into separate values, handy for passing them as arguments or assigning several variables at once or when printing:
  - <code class="language-slua">print(table.unpack(tabFruits))</code>
  - <code class="language-slua">local first, second, third = table.unpack(tabFruits)</code>

**`table.pack(...)`** does the reverse: it packs multiple values into a new array table and stores the total count in a `.n` field, preserving any `nil` values in between:

<pre class="language-slua line-numbers"><code class="language-slua">local packed = table.pack("Apple", nil, "Banana")
print(packed.n, packed[1], packed[3])     --> 3    Apple    Banana
print(table.unpack(packed, 1, packed.n))  --> Apple    nil    Banana</code></pre>

- Because `table.unpack(t)` normally stops at `#t` (which is unreliable when there are `nil` holes), passing `1, packed.n` tells `table.unpack()` the exact range to unpack.

We can also use a **numeric `for` loop** (`for i = start, stop, step do`) when we want direct index control, such as looping over a slice of an array, or looping **backwards** when removing items:

<pre class="language-slua line-numbers"><code class="language-slua">local tabFruits = { "Apple", "Pear", "Orange", "Kiwi", "Banana", "Pineapple" }

-- loop over a specific range using a numeric for (indices 2 to 4)
for i = 2, 4 do
    print(`Index {i}: {tabFruits[i]}`)
end
--> Index 2: Pear
--> Index 3: Orange
--> Index 4: Kiwi

-- loop backwards when removing short fruit names (< 6 characters)
for i = #tabFruits, 1, -1 do
    if #tabFruits[i] < 6 then
        table.remove(tabFruits, i)
    end
end

print(table.concat(tabFruits, ", "))  --> Orange, Banana, Pineapple</code></pre>

- **Why loop backwards when removing?** If we looped forwards (`1` to `#tabFruits`) or used `ipairs()`, removing `"Apple"` at index `1` would shift `"Pear"` down into index `1`, and the next loop step (`i = 2`) would jump straight to `"Orange"`—skipping `"Pear"` completely. Looping from `#tabFruits` down to `1` only shifts elements we have already checked.
 
#### Sparse arrays (why holes break array functions)

Earlier we noted that array functions only behave reliably on **proper arrays** with no `nil` gaps. Here is what happens when you create a **sparse array** (an array with missing indices in the middle) and try to use `#` and `table.*` functions on it:

<pre class="language-slua line-numbers"><code class="language-slua">local x = {}
for _, v in { 1, 2, 4, 6, 8, 9, 10, 12, 13, 16 } do
    x[v] = 1
end

-- missing indices: 3, 5, 7, 11, 14, 15
print(#x)  --> 16

-- ipairs() stops at the first nil (index 3)
for index, value in ipairs(x) do
    print(index, value)
end
--> 1    1
--> 2    1

-- table.find() also stops at the first nil (index 3)
x[4] = "hello"
print(table.find(x, "hello"))  --> nil

-- table.insert() writes at #x + 1 (index 17), and #x jumps to 13!
table.insert(x, "bye")
print(x[17])  --> bye
print(#x)     --> 13

-- table.remove() ignores indices outside 1..#x
table.remove(x, 17)
print(x[17])  --> bye (still there!)</code></pre>

Why does it behave so erratically?
- **How `#` works on sparse arrays:** SLua computes `#t` using a binary search for *any* boundary `n` where `t[n]` exists and `t[n + 1]` is `nil`. In a sparse array there are multiple boundaries. `13` is just as valid a boundary as `16` because `x[13]` exists and `x[14]` is `nil`. The only guarantee `#t` gives is that `t[#t]` is not `nil` and `t[#t + 1]` is `nil`.
- **`ipairs()` and `table.find()` stop at the first hole:** Both walk sequentially from `1` and stop the moment they hit `nil` at index `3`, making `"hello"` at index `4` invisible to `table.find()`. *(Unlike `ipairs()`, a `pairs(x)` or generalized `for` loop will still visit every key, though without guaranteed order after the gaps.)*
- **`table.insert()` and `table.remove()` rely on `#t`:** `table.insert(x, "bye")` puts `"bye"` at `#x + 1` (`17`), which causes SLua to recalculate `#x` as `13`. Then `table.remove(x, 17)` ignores the call completely because `table.remove()` only operates on indices from `1` to `#x`.
- **Finding the highest numeric key (`table.maxn`):** If you ever need the largest positive numeric key in a sparse array (or dictionary), use `table.maxn(t)` (`0` if there are none). In the example above, `table.maxn(x)` returns `17` even when `#x` returns `13`.
- **Rule of thumb:** Always use `table.remove()` instead of `= nil` to delete items from the middle of an array. If you intentionally need gaps or non-consecutive numeric keys, treat the table as a dictionary instead of using `#` or array functions.

### Dictionary tables

A **dictionary table** stores **key-value pairs** using descriptive labels (keys) instead of numbered positions (`1`, `2`, `3`, ...). Instead of asking *"what is at position 2?"*, we ask *"what value belongs to this key?"*.

<pre class="language-slua line-numbers"><code class="language-slua">-- creating, reading, adding, updating, and deleting
local tabFruitQuantities = {
    Apple = 5,
    Orange = 10,
    Banana = 12,
}

-- read with dot notation or square brackets
print(tabFruitQuantities.Orange)            --> 10
print(tabFruitQuantities["Passion Fruit"])  --> nil

local myFruit = "Apple"
print(tabFruitQuantities[myFruit])          --> 5

-- add new entries
tabFruitQuantities.Grape = 20
tabFruitQuantities["Passion Fruit"] = 3

-- update an existing entry
tabFruitQuantities.Apple = 15
tabFruitQuantities.Apple += 3
print(tabFruitQuantities.Apple)             --> 18

-- delete an entry by setting it to nil
tabFruitQuantities.Orange = nil
print(tabFruitQuantities.Orange)            --> nil</code></pre>

Let's look at how dictionary syntax works:

**Dot notation (`.`):** Clean and easy to read (`tabFruitQuantities.Orange`), but it only works for **literal** keys that have no spaces or special characters and don't start with a number. You cannot use dot notation with a variable holding a key name.

**Square bracket notation (`[]`):** Works everywhere. Use `[]` whenever a key:
- has spaces or special characters (`tabFruitQuantities["Passion Fruit"]`),
- is stored in a variable (`tabFruitQuantities[myFruit]`), or
- is a non-string type like a number or a UUID (`players[playerUUID]`).

**Missing keys return `nil`:** Trying to read a key that isn't in the table returns `nil` (for example, `tabFruitQuantities[1]` is `nil` because `1` is not a key in this table).

**Key types are strict:** Lookup requires both the same value and the same data type. For example, `t[1]` and `t["1"]` are separate keys, and a `uuid` key (`t[ll.GetOwner()]`) is **not** the same as a `string` key (`t[tostring(ll.GetOwner())]`). It's better to stick to one consistent key type per dictionary.

**Adding, updating, and deleting:**
- Assigning to a new key adds it; assigning to an existing key overwrites it.
- Assigning `nil` to a key deletes the entry completely and frees its memory.
- Array functions like `table.insert()`, `table.remove()`, `table.concat()`, and the `#` length operator do **not** work for dictionaries, because dictionaries have no numbered sequence of positions.

#### Looping and counting with `pairs()`

<pre class="language-slua line-numbers"><code class="language-slua">local tabFruitQuantities = {
    Apple = 18,
    Banana = 12,
    Grape = 20,
    ["Passion Fruit"] = 3,
}

-- loop through all key-value pairs (order is not guaranteed)
for name, quantity in pairs(tabFruitQuantities) do
    print(`{name} has a quantity of {quantity}`)
end
--> Grape has a quantity of 20
--> Apple has a quantity of 18
--> Passion Fruit has a quantity of 3
--> Banana has a quantity of 12

-- count how many entries are in the dictionary
local totalKeys = 0
for _ in pairs(tabFruitQuantities) do
    totalKeys += 1
end
print(`Total fruits: {totalKeys}`)  --> Total fruits: 4</code></pre>

- **Keys with spaces inside `{ }`:** When creating a dictionary literal with a key that has spaces, special characters, or comes from a variable/expression, wrap the key in square brackets: `["Passion Fruit"] = 3`.
- **`pairs(t)`:** Loops through all key-value pairs in a dictionary. (A generalized `for` loop, <code class="language-slua">for name, quantity in tabFruitQuantities do</code>, also works directly.)
- **No guaranteed order:** Dictionaries store keys using an internal hashing layout for fast lookup, not in alphabetical or insertion order. Effectively, the order you get when looping is unpredictable. *(If you need sorted output, collect the keys into an array, sort them with `table.sort()`, and loop over that array.)*
- **Don't add new keys while looping:** Adding new keys to a dictionary inside a loop causes unpredictable behavior, because there's no way to know whether the new key falls before or after the loop's current position. Collect new entries in a separate table and add them after the loop finishes.
- **Counting keys:** Because `#` only measures sequential array indices starting at `1`, we count dictionary entries using a loop with a counter. If you check the count very often without adding/removing keys as frequently, keeping a separate counter variable and updating it (`+= 1` / `-= 1`) when entries change is faster than looping every time.
- **Checking if a dictionary is empty:** Because `#t == 0` only works for arrays, use `next(myTab) == nil` to check whether a dictionary is empty (`next()` also works on arrays).
  - Avoid shortening this to `not next(myTab)` if `false` could ever be used as a key, since `not false` evaluates to `true`.

### Nested tables

Because tables can store other tables as values, we can nest them to represent rich, structured data; there is no depth limit beyond available script memory, and we can freely combine arrays and dictionaries.

<pre class="language-slua line-numbers"><code class="language-slua">-- a dictionary of dictionaries
local tabFruitData = {
    Apple = {
        color = "Red",
        averageWeight = 0.15, -- in kilograms
        pricePerKg = 2.50,
    },
    Orange = {
        color = "Orange",
        averageWeight = 0.20,
        pricePerKg = 1.75,
    },
    Banana = {
        color = "Yellow",
        averageWeight = 0.12,
        pricePerKg = 1.99,
    },
}

-- store a reference to an inner table, or chain accesses directly
local appleInfo = tabFruitData.Apple
print("Apple color:", appleInfo.color)                    --> Apple color: Red
print("Apple price:", appleInfo.pricePerKg)               --> Apple price: 2.5

print("Orange price per kg:", tabFruitData.Orange.pricePerKg)      --> Orange price per kg: 1.75
print("Banana average weight:", tabFruitData.Banana.averageWeight) --> Banana average weight: 0.12

-- add a new nested table
tabFruitData.Grape = {
    color = "Purple",
    averageWeight = 0.005,
    pricePerKg = 4.50,
}
print("Grape color:", tabFruitData.Grape.color)           --> Grape color: Purple

-- update a single nested field
tabFruitData.Apple.pricePerKg = 2.99
print("New Apple price:", tabFruitData.Apple.pricePerKg)  --> New Apple price: 2.99

-- remove an entry and all its nested data
tabFruitData.Banana = nil

-- check safely before accessing nested fields
if tabFruitData.Banana == nil then
    print("There is no data for Banana.")
end
--> There is no data for Banana.</code></pre>

- **Trailing commas:** The comma after the last entry in a table (like after `Banana = { ... },` or `pricePerKg = 2.50,`) is optional, and keeping it is good practice so adding another entry later won't trigger a syntax error.
- **Chaining and references:** You can chain keys from the outside in (`tabFruitData.Orange.pricePerKg`), or store an inner table in a variable (`local appleInfo = tabFruitData.Apple`).
  - Remember that `appleInfo` holds a **reference** to that inner table; modifying `appleInfo.pricePerKg` also modifies `tabFruitData.Apple.pricePerKg`.
- **Safe checking:** Always make sure a parent key exists before indexing deeper into it (for example, checking <code class="language-slua">if tabFruitData.Banana ~= nil then</code> or <code class="language-slua">if tabFruitData.Banana then</code>). Trying to read `tabFruitData.Banana.color` when `tabFruitData.Banana` is `nil` causes a runtime error.

You can also combine arrays with nested tables; for example, arrays of arrays (like a 2D grid) or arrays of dictionaries (like a list of items or players):

<pre class="language-slua line-numbers"><code class="language-slua">-- array of arrays
local grid = {
    { 1, 2, 3 },
    { 4, 5, 6 },
}
print(grid[2][1])  --> 4

-- array of dictionaries
local inventory = {
    { name = "Apple", quantity = 5 },
    { name = "Orange", quantity = 10 },
}
print(inventory[1].name, inventory[1].quantity)  --> Apple    5</code></pre>

- **Arrays of arrays:** SLua doesn't support comma-separated multidimensional indexing like `grid[row, col]`. Instead, chain brackets (`grid[row][col]`): `grid[2]` retrieves the second inner array, and `[1]` reads its first element.
- **Arrays of dictionaries:** You can mix bracket and dot notation along the chain; `inventory[1].name` gets the dictionary at index `1` and then reads its `name` key.

### References, copying, and comparing

As mentioned in the introduction, a table variable does not hold the table's data directly; it holds a **reference** (an internal handle) pointing to where that table lives in script memory, much like a UUID refers to an object in-world rather than storing the object itself inside the variable.

This affects how assigning, passing to functions, and comparing tables work.

<pre class="language-slua line-numbers"><code class="language-slua">-- assigning a table copies the reference, not the table
local tab1 = { 10, 20, 30 }
local tab2 = tab1

tab1[2] = 15
print(tab1[2], tab2[2])  --> 15    15

-- use table.clone() to make a separate copy
local tab3 = table.clone(tab1)
tab3[2] = 99
print(tab1[2], tab3[2])  --> 15    99

-- comparing tables checks references, not contents
local a = { 10, 20, 30 }
local b = { 10, 20, 30 }
print(a == b)            --> false (two separate tables in memory)
print(tab1 == tab2)      --> true  (both reference the same table)</code></pre>

**Copying references (`tab2 = tab1`):** There is still only one table in memory, with two variables pointing to it. Changing a value through either variable is visible through both.

**Making a copy (`table.clone(t)`):** `table.clone()` creates a new table with its own reference and copies the top-level keys and values into it.
- **Shallow copy:** `table.clone()` only copies the first level. If a table contains nested tables, the cloned table still shares references to those same inner tables.
- **Merging without modifying originals:** Combining `table.clone()` with `table.extend()` or `table.move()` lets you join two arrays into a brand-new table while leaving both originals untouched:
  - <code class="language-slua">local combined = table.extend(table.clone(tab1), tab2)</code>
  - <code class="language-slua">local combined = table.move(tab2, 1, #tab2, #tab1 + 1, table.clone(tab1))</code>

**Comparing with `==`:** Writing <code class="language-slua">a == b</code> checks whether `a` and `b` point to the **exact same table** in memory, not whether they contain the same values. Even two tables with identical contents compare as `false` if they were created separately (and comparing variables of different types is always `false`).
- To compare array lengths instead, compare `#a == #b`.
- To check if a table is empty, use `#t == 0` for arrays or `next(t) == nil` for any table.

#### Passing tables to functions

In SLua, all function arguments are passed **by value**, meaning a function receives a copy of whatever is stored in the variable. For a table variable, that value is the **reference** to the table.

<pre class="language-slua line-numbers"><code class="language-slua">-- reassigning the parameter variable does NOT affect the outside variable
local function replaceTable(tab)
    tab = { "x", "y", "z" }
    print("Inside:", tab[1])   --> Inside: x
end

local tabTest = { "a", "b", "c" }
replaceTable(tabTest)
print("Outside:", tabTest[1])  --> Outside: a

-- modifying the table's contents DOES affect the original table
local function modifyTable(tab)
    tab[1] = "x"
    print("Inside:", tab[1])   --> Inside: x
end

modifyTable(tabTest)
print("Outside:", tabTest[1])  --> Outside: x</code></pre>

- In `replaceTable()`, `tab = { "x", "y", "z" }` simply points the local parameter `tab` to a brand-new table, leaving `tabTest` untouched.
- In `modifyTable()`, `tab[1] = "x"` follows the shared reference and modifies the original table directly, so the change is visible outside the function too.
- If you want a function to modify a table without causing side effects for the caller, clone it first inside the function: <code class="language-slua">local copy = table.clone(tab)</code>.

#### Deep copying and comparing contents

Because `table.clone()` only makes a shallow copy and `==` only compares references, SLua does not include built-in functions for deep copying or comparing table contents. When you need them, you can write your own helper functions:

<pre class="language-slua line-numbers"><code class="language-slua">-- recursively copy a table and all nested tables inside it
local function deepClone(t)
    if typeof(t) ~= "table" then
        return t
    end

    local clone = table.clone(t)
    for key, value in clone do
        if typeof(value) == "table" then
            clone[key] = deepClone(value)
        end
    end

    return clone
end

-- compare top-level keys and values only (nested tables are compared by reference)
local function shallowCompare(t1, t2)
    if t1 == t2 then
        return true
    end
    if typeof(t1) ~= "table" or typeof(t2) ~= "table" then
        return false
    end

    for key, value in t1 do
        if t2[key] ~= value then
            return false
        end
    end

    for key in t2 do
        if t1[key] == nil then
            return false
        end
    end

    return true
end

-- recursively compare two tables and any nested tables inside them
local function deepCompare(t1, t2)
    if t1 == t2 then
        return true
    end
    if typeof(t1) ~= "table" or typeof(t2) ~= "table" then
        return false
    end

    for key, value1 in t1 do
        local value2 = t2[key]
        if value2 == nil or not deepCompare(value1, value2) then
            return false
        end
    end

    for key in t2 do
        if t1[key] == nil then
            return false
        end
    end

    return true
end

-- example: deepClone vs. shallow table.clone
local original = { name = "Alice", scores = { 10, 20 } }
local copy = deepClone(original)
copy.scores[1] = 99
print(original.scores[1], copy.scores[1])  --> 10    99

-- example: shallowCompare vs. deepCompare
local t1 = { a = 1, nested = { 10, 20 } }
local t2 = { a = 1, nested = { 10, 20 } }
local t3 = { a = 1, nested = t1.nested }

print(shallowCompare(t1, t2))  --> false (nested tables have different references)
print(shallowCompare(t1, t3))  --> true  (t1.nested and t3.nested share a reference)
print(deepCompare(t1, t2))     --> true  (nested contents match)</code></pre>

- **`deepClone(t)`** uses `table.clone()` on each table level and calls itself whenever a value is another table, ensuring nested tables are duplicated instead of shared.
- **`shallowCompare(t1, t2)`** checks that both tables have the exact same keys and matching top-level values (faster when you don't have nested tables, or when nested tables only need to match by reference).
- **`deepCompare(t1, t2)`** walks into nested tables recursively to verify that every level has matching keys and values.
- **Keep in mind:** Both `deepClone()` and `deepCompare()` assume your tables don't contain circular references (for example, a table that stores a reference back to itself or an ancestor table), which would cause infinite recursion.

### Custom sorting and sorting dictionaries

By default, `table.sort()` sorts an array in ascending order (alphabetically for strings, numerically for numbers).
- To sort in descending order, or to sort dictionaries or tables of nested values, we pass a **comparison function** as a second argument.

Dictionaries have no defined order, so we cannot sort a dictionary directly.
- Only arrays can be sorted with `table.sort()`.
- To display or process a dictionary in a specific order, we copy its keys into an array, sort that array, and look up the values from the dictionary.

<pre class="language-slua line-numbers"><code class="language-slua">local farmAnimals = {
    Cow = "Milk",
    Chicken = "Eggs",
    Sheep = "Wool",
    Pig = "Meat",
    Goat = "Milk",
    Duck = "Eggs",
    Horse = "Labor",
}

-- Extract the dictionary keys into an array and sort them alphabetically
local sortedAnimals = {}
for animal in pairs(farmAnimals) do
    table.insert(sortedAnimals, animal)
end

table.sort(sortedAnimals)

for _, animal in ipairs(sortedAnimals) do
    print(`{animal} -> {farmAnimals[animal]}`)
end
--> Chicken -> Eggs
--> Cow -> Milk
--> Duck -> Eggs
--> Goat -> Milk
--> Horse -> Labor
--> Pig -> Meat
--> Sheep -> Wool

-- Custom sort: sort by product first, then by animal name on ties
table.sort(sortedAnimals, function(a, b)
    if farmAnimals[a] == farmAnimals[b] then
        return a < b
    else
        return farmAnimals[a] < farmAnimals[b]
    end
end)

for _, animal in ipairs(sortedAnimals) do
    print(`{farmAnimals[animal]} <- {animal}`)
end
--> Eggs <- Chicken
--> Eggs <- Duck
--> Labor <- Horse
--> Meat <- Pig
--> Milk <- Cow
--> Milk <- Goat
--> Wool <- Sheep</code></pre>

- **Step 1 (lines 12–17):** Collecting the keys into `sortedAnimals` and calling `table.sort(sortedAnimals)` sorts the keys in ascending alphabetical order.
- **Step 2 (lines 31–37):** `table.sort()` accepts an optional comparison function as a second argument. It calls that function with two elements `(a, b)` from the array and expects `true` if `a` belongs **before** `b`, or `false` otherwise.
  - Because `sortedAnimals` contains animal names, we use `farmAnimals[a]` and `farmAnimals[b]` to compare their products, falling back to `a < b` when two animals produce the same thing.
  - When a comparison function is only needed once, it's common to write it inline as an anonymous function (`function(a, b) ... end`).

You can also pass a **named** function, useful when sorting an array of dictionaries, or when sorting in descending order (`>`):

<pre class="language-slua line-numbers"><code class="language-slua">local players = {
    { name = "Alice", points = 150 },
    { name = "Bob", points = 250 },
    { name = "Charlie", points = 250 },
}

local function byScore(a, b)
    if a.points == b.points then
        return a.name < b.name
    else
        return a.points > b.points
    end
end

-- pass the function itself (without parentheses)
table.sort(players, byScore)

for _, player in ipairs(players) do
    print(`{player.points} - {player.name}`)
end
--> 250 - Bob
--> 250 - Charlie
--> 150 - Alice</code></pre>

**How the comparison function works:** `table.sort()` calls our function with two elements `(a, b)` from the array. It should return `true` if `a` belongs **before** `b`, and `false` otherwise.
- Always use strict comparisons (`<` or `>`), **never** `<=` or `>=`. Returning `true` when two elements are equal causes `table.sort()` to fail with an `"invalid order function for sorting"` runtime error.

**Passing the function without `()`:** In SLua, functions are values just like numbers or tables, so we write `table.sort(players, byScore)` without parentheses. Writing `byScore()` would *call* the function immediately and pass its result instead.
- We can also write the comparator inline as an anonymous function:
  - <code class="language-slua">table.sort(players, function(a, b) return a.points > b.points end)</code>

### Memory helpers (`table.create`, `table.clear`, and `table.shrink`)

Because Second Life scripts run with limited memory, SLua provides functions for optimizing how tables allocate space:

<pre class="language-slua line-numbers"><code class="language-slua">-- pre-allocate an array of 10 slots initialized to 0
local totals = table.create(10, 0)

-- remove all entries while keeping the table's allocated capacity for reuse
table.clear(totals)

-- free unused memory after removing many entries from a large table
table.shrink(totals)

-- for sparse arrays, pass true to allow moving sparse keys into the dictionary part
table.shrink(sparseTab, true)</code></pre>

**`table.create(count, value)`** creates an array of `count` elements (`value` is optional).
- If `value` is provided, slots `1` through `count` are filled with `value` and `#t` is `count`.
- If `value` is omitted, the table starts empty (`#t == 0`) with its array memory already reserved, ready to be filled without repeated reallocations.
- Only reserves space for the **array** part, so it does not pre-allocate memory for dictionaries.
- Pre-sizing a large array avoids resizing it repeatedly as you fill it.

**`table.clear(t)`** empties every key-value pair from `t` (both array and dictionary entries) **without** releasing its allocated capacity, and returns nothing.
- Reusing a cleared table in loops or frequent event handlers avoids repeatedly freeing and reallocating memory.

**`table.shrink(t, shrink_sparse)`** releases unused internal capacity after you have deleted entries from a table.
- `shrink_sparse` is optional (`false` by default); setting it to `true` lets SLua move keys from a sparse array into dictionary storage when doing so saves memory.

### Read-only tables (`table.freeze` and `table.isfrozen`)

When we want to prevent a table from being modified accidentally, such as configuration settings or lookup tables, we can lock it with **`table.freeze(t)`** and check its status with **`table.isfrozen(t)`**:

<pre class="language-slua line-numbers"><code class="language-slua">local tabPrices = table.freeze({
    Apple = 2.50,
    Orange = 1.75,
})

print(table.isfrozen(tabPrices))  --> true
-- tabPrices.Apple = 3.00        --> runtime error: attempt to modify a readonly table

-- table.clone() always creates a new, unfrozen copy
local editablePrices = table.clone(tabPrices)
print(table.isfrozen(editablePrices))  --> false
editablePrices.Apple = 3.00
print(editablePrices.Apple)            --> 3</code></pre>

- **`table.freeze(t)`** marks `t` as read-only in place and returns `t`. Any later attempt to add, change, or delete keys raises a runtime error.
- **Shallow freeze:** `table.freeze()` only freezes the top-level table; any nested tables inside it remain writable unless we freeze them individually too.
- **Don't freeze twice:** Calling `table.freeze()` on a table that is already frozen (or has a protected metatable) raises an error. Check `table.isfrozen(t)` first if you aren't sure.
- **Unfreezing via clone:** A frozen table cannot be unfrozen in place, but `table.clone(t)` always returns an unfrozen shallow copy.

### Summary

#### Array-only functions
These assume a **proper array** (consecutive integer keys starting at `1`, with no `nil` holes).

##### Adding & removing
- **`table.insert(t, value)`** / **`table.insert(t, index, value)`**: Inserts an element at the end of `t`, or before `index` (shifting later elements up).
- **`table.remove(t, index?)`**: Removes the last element (or the one at `index`), shifting later elements down to close the gap.
- **`table.append(t, v1, v2, ...)`**: Appends one or more individual values to the end of `t`.
- **`table.extend(t, other)`**: Appends all elements from `other` to the end of `t`.
- **`table.move(src, from, to, destIndex, dest?)`**: Copies indices `from`..`to` from `src` into `dest` (default `src`) starting at `destIndex`.

##### Searching, sorting & converting
- **`table.find(t, value, init?)`**: Searches sequentially from `1` (or `init`) for an exact match and returns its index, or `nil` if not found.
- **`table.sort(t, comp?)`**: Sorts `t` in place (ascending by default, or using a custom strict comparison function `comp(a, b)`).
- **`table.concat(t, sep?, i?, j?)`**: Joins string/number elements into a single string separated by `sep`.
- **`table.unpack(t, i?, j?)`**: Returns the elements of `t` as separate values.
- **`table.pack(...)`**: Packs values into a new array table with `.n` set to the total argument count (preserving `nil` holes).

##### Creating, measuring & iterating
- **`table.create(count, value?)`**: Creates a pre-sized array of `count` elements (optionally filled with `value`).
- **`#t`** *(operator)*: Returns the length of a proper array (unreliable if `t` has `nil` holes).
- **`ipairs(t)`**: Iterates `1, 2, 3, ...` in order, stopping at the first `nil`.

#### Functions for any table
These work on arrays, dictionaries, and mixed tables.

##### Copying, freezing & memory
- **`table.clone(t)`**: Creates a shallow copy of `t` (top-level keys and values only; nested tables still share references).
- **`table.freeze(t)`**: Makes `t` read-only (shallow) and returns `t`; errors if already frozen.
- **`table.isfrozen(t)`**: Returns `true` if `t` is frozen, `false` otherwise.
- **`table.clear(t)`**: Empties all entries from `t` while keeping its allocated memory capacity for reuse.
- **`table.shrink(t, shrink_sparse?)`**: Frees unused allocated memory in `t`. When `shrink_sparse` is `true` (default `false`), sparse array keys can be moved into the dictionary part to save memory.

##### Inspecting & iterating
- **`pairs(t)`**: Iterates over all key-value pairs in `t` (in an unspecified order for dictionary keys; generalized `for k, v in t do` also works).
- **`next(t, key?)`**: Returns the next `key, value` pair after `key` (or the first pair if omitted). `next(t) == nil` checks if any table is empty.
- **`table.maxn(t)`**: Returns the largest positive numeric key in `t` (`0` if none).

#### Return values at a glance
Many table functions modify the table **in place**, which makes it easy to forget which ones return a table and which ones return nothing.

##### Returns a table
- **`table.create(count, value?)`**: Returns a **new** array table.
- **`table.clone(t)`**: Returns a **new** shallow copy of `t`.
- **`table.extend(t, other)`**: Modifies `t` in place **and** returns `t`.
- **`table.move(src, from, to, destIndex, dest?)`**: Modifies `dest` (default `src`) in place **and** returns `dest`.
- **`table.pack(...)`**: Returns a **new** array table (with `.n`).
- **`table.freeze(t)`**: Freezes `t` in place **and** returns `t`.
- **`table.shrink(t, shrink_sparse?)`**: Shrinks `t` in place **and** returns `t`.

##### Returns something else
- **`table.remove(t, index?)`**: Modifies `t` in place and returns the **removed value** (or `nil`).
- **`table.find(t, value, init?)`**: Returns the matching **index** (`number`) or `nil`.
- **`table.concat(t, sep?, i?, j?)`**: Returns a **`string`**.
- **`table.unpack(t, i?, j?)`**: Returns **multiple values** (the elements from `t`).
- **`table.maxn(t)`**: Returns a **`number`**.
- **`table.isfrozen(t)`**: Returns a **`boolean`**.
- **`next(t, key?)`**: Returns the next **`key, value`** pair (or `nil`).
- **`pairs(t)`** / **`ipairs(t)`**: Return the **iterator values** used by `for ... in` loops.

##### Returns nothing (modifies in place; never assign `t = ...`)
- **`table.insert(t, ...)`**
- **`table.append(t, ...)`**
- **`table.sort(t, comp?)`**
- **`table.clear(t)`**

#### Deprecated functions
- **`table.getn(t)`**, **`table.foreach(t, fn)`**, and **`table.foreachi(t, fn)`** exist in SLua for legacy compatibility, but are deprecated—use `#t` and `for` loops (`pairs`, `ipairs`, or numeric `for`) instead.

#### Key rules to remember
- **1-based indexing:** Array indices start at `1`, not `0`.
- **`nil` deletes:** Assigning `t[key] = nil` removes an entry; using `nil` as a key raises an error. Use `table.remove()` rather than `= nil` to delete from the middle of an array.
- **Dictionaries are unordered:** Don't rely on `pairs()` order or add new keys while iterating; extract and sort keys in an array when order matters.
- **Variables hold references:** `t2 = t1` and `t1 == t2` work on table references, not copies or contents; use `table.clone()` (or a recursive helper) when you need an independent copy.
