---
layout: default
title: Iterators and Closures
---

## Iterators and Closures

### Iterators

Iterators are a way to go through, to iterate over, items in a group, one at a time, usually using a `for` loop.

We have already used iterators with tables:
- `ipairs()`: to iterate over an array
- `pairs()`: to iterate over a dictionary

And there is also the generalized iteration:
- <code class="language-slua">for key, value in myTab do</code>

Those are the built-in ways to iterate over tables in SLua. We can write our own iterators.

Before diving in, we need to see how it works. For instance, this example:
- <code class="language-slua">for index, value in ipairs(myArray) do</code>

It might seem that `ipairs()` is called on each iteration and returns different values each time, but it doesn't work that way.
- The `for` loop calls `ipairs()` only once at the start, before the first iteration.
- `ipairs()` returns another function, and it is this returned function that is called on each iteration to return the values.

The function in the `for` loop is not the iterator, it's the function that generates the iterator.
- `ipairs()` is the "generator" and the returned function is the "iterator".
- Calling `pairs()` and `ipairs()` iterators is a bit of a misnomer. They are actually generators that return an iterator function.

The generator, `ipairs()` in this case, returns a function that will be called continually by the `for` loop until the first value returned by this function is `nil`.
- Such functions are often anonymous. We use them without naming them. In the case of `ipairs()`, `pairs()` and the generalized `for` loop, they are almost entirely transparent to us because we don't see the code that makes them and we don't directly see them called.

The conceptually challenging thing about iterators is keeping in mind the distinction between the iterator generator and the actual iterator function.

`ipairs()` and `pairs()` take one parameter, a table. In our own generators, we can use any number of parameters (or none) to generate our iterators.

Let's look at a simple toy example, that returns random numbers from 1 to the number we pass as a parameter (from 1 to 10 in this example), and finishes the loop when (randomly) a 0 appears:

<pre class="language-slua line-numbers"><code class="language-slua">-- nonsense random iterator

local function iterRandom(mag)
    return function()
        local num = math.random(0, mag)
        return if num == 0 then nil else num
    end
end

for random in iterRandom(10) do
    print(random)  --> 8, 6, 4, 2, 9, 4, 1, 3, 2, 5
end</code></pre>

Of course, each time it returns a different sequence of numbers.

When the `for` loop is about to start, it calls our function `iterRandom()`. Our function must return another function that the `for` loop will use to get the values in each iteration. The loop will go on until our iterator function returns nil.

This is how our function works:
- `iterRandom()` returns a function, an anonymous function, and this function will be called on each iteration, until it returns `nil`.
- The anonymous iterator function gets a random number and returns `nil` if it is 0, finishing the loop. Until it gets a 0 the `for` loop will keep generating random numbers from 1 to 10.
- `iterRandom()` is called once, before starting to loop.
- The returned anonymous function is called in each iteration of the loop, until it returns `nil`.
- The anonymous function returns a single random number each time that it is called.

Iterators are useful for iterating over anything that a single `for` loop could not do.
- They allow us to iterate through structures that are not indexed by numbers.
- They also help us organize our code by keeping iterators together with the tables that they iterate over.
- An iterator can generate results from any data structure; with `ipairs()` / `pairs()` we are limited to the basic structures.

### Iterators example 1

Now let's look at a more interesting example:

<pre class="language-slua line-numbers"><code class="language-slua">-- fibonacci iterator

local function iterFibonacci(limit)
    local a, b = 0, 1
    local count = 0

    return function()
        local res = a
        a, b = b, a + b 
        count += 1
        return if count > limit then nil else res
    end
end

for fibo in iterFibonacci(10) do
    print(fibo)  --> 0, 1, 1, 2, 3, 5, 8, 13, 21, 34
end</code></pre>

The `for` loop, lines 15-17, iterates over Fibonacci numbers, a sequence where each number is the sum of the two before it, starting with 0 and 1. So it goes: 0, 1, 1, 2, 3, 5, 8, 13, and so on.
- The parameter 10 in the function `iterFibonacci`, line 15, is the quantity of Fibonacci numbers that we want. In this example, we get the first 10 numbers.

Let's look at `iterFibonacci()`, lines 3-13.
- The first part, lines 4-5, is only executed once, when the `for` loop calls our function to get the iterator.
- We set the first two values of the series in `a, b`.
- In `count` we will count the numbers and return `nil` when we reach the limit.

The `for` loop calls the function after `in` and it expects a function in return (plus optional state values, which we'll look at later). It calls this returned function at the start of each iteration and exits when the function returns `nil`.

Lines 7-13 are the function returned to the `for` loop, which will be executed in each iteration.
- The return statement in line 7 is executed once; it's the returned anonymous function that is executed in each iteration.
- It's like having this code inside the `for` loop, but this way is better because we can write the iterator together with our data structures.
- The returned value will be `a`, the first value.
- In line 9, we move the next value in `b` to `a`, for the next loop, and `b` is the sum of the two previous values.
- The right side of the `=` is executed completely before starting to assign values. The `a` in `a + b` is still the previous `a`, before assigning `a = b`. No temporary variable needed.
- We increment `count` and return the Fibonacci number, or `nil` if we have reached the limit.

It works, though you might notice something strange here.
- The iterator function is using the variables `limit`, `a`, `b` and `count`.
- They are not declared in the returned function; they are declared in `iterFibonacci()`.
- But `iterFibonacci()` has finished its execution, and its variables have disappeared.

If the variables are neither in the returned function nor in `iterFibonacci()`, where are they? We will see how this works next.

### Closures example 1

<pre class="language-slua line-numbers"><code class="language-slua">-- closure counter (one counter)

local function createCounter()
    local count = 0

    return function()
        count += 1
        return count
    end
end

local counter = createCounter()

print( counter() ) --> 1
print( counter() ) --> 2
print( counter() ) --> 3</code></pre>

We will study closures with this easier example:
- `createCounter()`, lines 3-10, returns a function that counts. This is not an iterator, because it never returns `nil` to finish the loop, it's just counting.

The question is the same: the variable `count` is in `createCounter()`, and `createCounter()` has finished. But the counting function is using the variable.
- In lines 14-16, we see that the variable `count` keeps its value and is increased each time that we call the function.

And there is more:

### Closures example 2

<pre class="language-slua line-numbers"><code class="language-slua">-- closure counter (two counters)

local function createCounter()
    local count = 0

    return function()
        count += 1
        return count
    end
end

local counter1 = createCounter()
local counter2 = createCounter()

print( counter1() ) --> 1
print( counter1() ) --> 2
print( counter2() ) --> 1
print( counter1() ) --> 3
print( counter2() ) --> 2</code></pre>

Let's see another example with the same counting function:
- Now, in lines 12-13, we are making two counters, calling `createCounter()` twice, with each call returning a new counting function.
- In lines 15-19, we see that each counter is counting on its own.

So, the counting function has access to the variable `count` that is somewhere, and each counting function has access to its own variable `count`.

### Closures

Functions that remember the variables from the place where they were created, even after that place is gone, are called "closures".
- A closure is a function that keeps access to variables from its original surroundings, even if those surroundings don’t exist anymore.
- A closure is a function that has code and data. The variables that the closure uses from the external function returning it (including the external function parameters) are added to the data of the closure.
- From outside the closure, these variables are not accessible, they are local to the closure.
- From inside the closure, these variables are like global variables (but private to that closure). They keep their values from the previous call to the function.

`createCounter()`, each time that it is called, creates a new function and returns it. This new closure function has its own data space with the external variables.

These "enclosed", "closed over" or "external" variables, are called "upvalues" in SLua, because they come from the function that is "up" (above) the closure.
- The closure's variables are not visible outside of the generator function and the closure.
- Closures are functions like any other, the only difference is that they capture upvalues, and we use them just like regular functions.

Let's look again at the Fibonacci iterator:

<pre class="language-slua line-numbers"><code class="language-slua">-- fibonacci iterator

local function iterFibonacci(limit)
    local a, b = 0, 1
    local count = 0

    return function()
        local res = a
        a, b = b, a + b 
        count += 1
        return if count > limit then nil else res
    end
end

for fibo in iterFibonacci(10) do
    print(fibo)  --> 0, 1, 1, 2, 3, 5, 8, 13, 21, 34
end</code></pre>

Which variables are the upvalues?
- The upvalues are `limit`, `a`, `b` and `count`.
- `iterFibonacci()` sets their starting values.
- The iterator closure gets these variables in its data space, keeping their values between calls and remaining accessible only to the closure itself.

Internally, the process is this:
- Local variables are initially created on the fast memory stack when a function runs.
- When an inner function (a closure) references a local variable from its containing function, an "upvalue" is created that points to that variable on the stack.
- Just before the outer function finishes, if a closure still needs a variable, the variable's value is moved from the stack to a more permanent location on the heap. This is called "closing" the upvalue.
- The closure then updates its reference to point to this new location on the heap, ensuring the variable persists after the stack is cleared.
- If multiple closures capture the same local variable, they all share a reference to the single upvalue on the heap. Any modification by one closure is visible to the others.
- The upvalue on the heap will be automatically removed by the garbage collector once no closures are left that can access it.

### Iterator example 2

Now let's look at a more useful iterator.

`pairs()` and the generalized iteration return entries in an arbitrary order. Let's write an iterator that returns the entries in a dictionary sorted by key.

<pre class="language-slua line-numbers"><code class="language-slua">-- iterator sorted table

local dictionary = {
    ["bug"] = "An undocumented feature that only appears during demos.",
    ["function"] = "A magical incantation that sometimes returns what you expect.",
    ["nil"] = "Where your data goes when you forget to save.",
    ["loop"] = "The reason your computer fan sounds like a jet engine.",
    ["true"] = "What your code becomes five minutes before a deadline.",
    ["false"] = "What your tests return after deploying to production.",
    ["local"] = "A variable that feels safe... until you forget it's shadowed.",
    ["require"] = "The gateway to spaghetti if not used wisely.",
    ["table"] = "A versatile container of hope, chaos, and off-by-one errors.",
    ["print"] = "Your last desperate cry for help.",
    ["assert"] = "The optimistic whisper that says, 'This will *definitely* work.'",
    ["thread"] = "What holds your sanity together — until it doesn't.",
    ["coroutine"] = "Like a thread, but sneakier.",
    ["metatable"] = "The reason your object suddenly speaks fluent wizard.",
    ["comment"] = "Ancient runes, written by a developer who’s long since vanished.",
}

local function sortedPairs(tab, fn)
    local keys = {}
    local i = 0
    for key in pairs(tab) do
        table.insert(keys, key)
    end
    table.sort(keys, fn)

    return function()
        i += 1
        local key = keys[i]
        return key, tab[key]
    end
end

for word, definition in sortedPairs(dictionary) do
    print(word .. ": " .. definition)
end

for word, definition in sortedPairs(dictionary, function(a, b)
        return a > b
    end) do
    print(word .. ": " .. definition)
end</code></pre>

The example dictionary is in lines 3-19. We are explaining some concepts in a relaxed way.

The basic way to use it is in the lines 36-38.
- It will be sorted alphabetically ascending.

`sortedPairs()` has a second, optional, parameter that is the function to be used with `table.sort()`.
- In lines 40-44 we are sorting in descending alphabetical order.

Let's look at `sortedPairs()`, lines 21-34.
- The parameters are the table to sort and iterate over, and the optional sorting function.
- `keys` is the array with the keys to be sorted. We create it in lines 24-26.
- In line 27, with `table.sort()` there is no problem if the function `fn` is `nil`, we pass `nil` and `table.sort()` sorts by default without a sorting function.

`tab`, `keys` and `i` (as the counter) are the upvalues for the returned closure.
- In the closure, `key` is a local variable created new each time the closure is called in each iteration.

We don't need to explicitly check for the end of the table. When `i` goes past the end of `keys`, `key` becomes `nil`, so `tab[key]` also evaluates to `nil`.
- Because a `for` loop stops as soon as the first returned value is `nil`, returning `nil` for `key` automatically ends the loop, even though this iterator returns two values (`key` and `value`).

### Stateful and Stateless Iterators

Finally, let's see a demonstration that `pairs()` is a generator that returns an iterator function:

<pre class="language-slua line-numbers"><code class="language-slua">-- pairs() without for

local dictionary = {
    ["bug"] = "An undocumented feature that only appears during demos.",
    ["function"] = "A magical incantation that sometimes returns what you expect.",
    ["nil"] = "Where your data goes when you forget to save.",
    ["loop"] = "The reason your computer fan sounds like a jet engine.",
    ["true"] = "What your code becomes five minutes before a deadline.",
    ["false"] = "What your tests return after deploying to production.",
    ["local"] = "A variable that feels safe... until you forget it's shadowed.",
    ["require"] = "The gateway to spaghetti if not used wisely.",
    ["table"] = "A versatile container of hope, chaos, and off-by-one errors.",
    ["print"] = "Your last desperate cry for help.",
    ["assert"] = "The optimistic whisper that says, 'This will *definitely* work.'",
    ["thread"] = "What holds your sanity together — until it doesn't.",
    ["coroutine"] = "Like a thread, but sneakier.",
    ["metatable"] = "The reason your object suddenly speaks fluent wizard.",
    ["comment"] = "Ancient runes, written by a developer who’s long since vanished.",
}

local iter = pairs(dictionary)
local word, definition

repeat
    word, definition = iter(dictionary, word)
    if word ~= nil then
        print(word .. ": " .. definition)
    end
until word == nil</code></pre>

We use `pairs()` without a `for` loop:
- We call `pairs()` with our dictionary in line 21.
- Now `iter` is the function returned by `pairs()`.
- In lines 24-29, we call this function in each iteration to get the next entry in the dictionary until it returns `nil`.
- In line 25, the function `iter()`, returned by `pairs()`, returns two values: the key and the value in the table.
- On the first iteration of the loop the variable `word` in `iter(dictionary, word)` is `nil`, so `iter()` returns the first entry in the table.
- `iter()` returns `nil` after the last value, and we check for this `nil`.

Of course, this is not how we would normally use it; it's just to show how it works.

There is something different here compared to `iterFibonacci()` and `sortedPairs()`.
- Our custom iterators use closures with upvalues to remember where they are.
- That's called a stateful iterator, and the returned function doesn't need any arguments.

But `pairs()` and `ipairs()` are stateless iterators.

Instead of creating a closure, `pairs()` returns three things to the `for` loop:
- a stateless iterator function (`next`).
- the table itself.
- the starting key (`nil`).
  
The `for` loop then passes `(table, previousKey)` back into that function on every step.

In line 21 we only grab the first return value (`iter`), and we pass `dictionary` and `word` into `iter(dictionary, word)` manually in the `repeat` loop.

### Enclosing script-wide variables

In Second Life scripts, it is common to keep variables at the top level of the script so that functions and event handlers can remember values between events.

Let's look at a simple door script written without a closure:

<pre class="language-slua line-numbers"><code class="language-slua">-- no closure

local isOpen = false

local function door()
    if isOpen then
        print("Closing the door...")
        -- something to close the door
        isOpen = false
    else
        print("Opening the door...")
        -- something to open the door
        isOpen = true
    end
end

function LLEvents.touch_start(events)
    door()
end</code></pre>

This works, and for a small script it is perfectly fine.
- In line 3, `isOpen` is a script-wide local variable.
- Every time the object is touched (lines 17-19), `door()` reads and updates `isOpen` to remember whether the door is open or closed.
- The downside is that `isOpen` is exposed to the entire script. As a script grows larger, having many script-wide variables makes it easier for another function to read or modify them by mistake.

We can use a closure to keep `isOpen` private to the function that actually needs it:

<pre class="language-slua line-numbers"><code class="language-slua">-- with closure

local function doorClosure()
    local isOpen = false
    return function()
        if isOpen then
            print("Closing the door...")
            -- something to close the door
            isOpen = false
        else
            print("Opening the door...")
            -- something to open the door
            isOpen = true
        end
    end
end

local door = doorClosure()

function LLEvents.touch_start(events)
    door()
end</code></pre>

Let's see how this version works:
- In line 4, `isOpen` is now declared inside `doorClosure()`, not at the top level of the script.
- Lines 5-15 return an anonymous closure that captures `isOpen` as an upvalue.
- In line 18, we call `doorClosure()` once and store the returned function in `door`.
- When `LLEvents.touch_start` calls `door()` (lines 20-22), it toggles `isOpen` just like before.
- The difference is that `isOpen` is completely hidden from the rest of the script. Nothing outside `door` can access or change it accidentally.
- As an extra benefit, if we ever wanted two independent doors in the same script, we could simply call `doorClosure()` twice to get two separate closures, each with its own `isOpen` upvalue.

### Grouping data and functions

So far, our generator functions (`createCounter()`, `doorClosure()`) have returned a single closure.

We can also return a table containing multiple closures created inside the same function. As we saw earlier, when multiple closures capture the same local variable, they all share a reference to that same upvalue.

This lets us bundle data and the functions that work on that data together:

<pre class="language-slua line-numbers"><code class="language-slua">-- to do list

local function todoList()
    local items = {}
    return {
        add = function(item)  -- add
            table.insert(items, item)
        end,
        done = function(item)  -- done
            local index = table.find(items, item)
            if index then
                table.remove(items, index)
            end
        end,
        list = function()  -- list
            print(table.concat(items, ", "))
        end
    }
end

local tasksList = todoList()
tasksList.add("task1")
tasksList.add("task2")
tasksList.list()  -- > task1, task2
tasksList.done("task1")
tasksList.list()  -- > task2

local issuesList = todoList()
issuesList.add("issue1")
issuesList.list()  -- > issue1</code></pre>

Let's look at `todoList()`, lines 3-19:
- In line 4, we create a local table `items` that will hold the entries of the list.
- In lines 5-18, instead of returning a single function, `todoList()` returns a dictionary containing three closures: `add` (lines 6-8), `done` (lines 9-14), and `list` (lines 15-17).
- All three closures share the same `items` table as an upvalue. When `add()` inserts an entry, `list()` can display it and `done()` can find and remove it.
- Just like before, `items` is private to those closures. Code outside `todoList()` cannot reach `items` directly, it can only interact with the list through `add`, `done`, and `list`.

Now look at how we use it:
- In line 21, we call `todoList()` to create `tasksList`, then add two tasks, print them, mark `"task1"` as done, and print the list again (lines 22-26).
- In line 28, we call `todoList()` a second time to create `issuesList`.
- Each call to `todoList()` creates a brand-new `items` table and a new set of closures pointing to it, so `tasksList` and `issuesList` stay completely separate.

Bundling private data together with the functions that operate on it works very much like an object in object-oriented programming. We will look at objects in detail on another page, though closures like this are already a clean way to keep data and functions grouped together with true privacy.

### Iterator example 3

Now let's look at a practical Second Life example.

Iterating over every face of every prim in an object usually takes two nested loops, plus extra logic to check whether the object is a single unlinked prim or a linkset and how many faces each prim has.

With a custom iterator, we can wrap all of that inside a generator and iterate over everything with a single `for` loop:

<pre class="language-slua line-numbers"><code class="language-slua">-- prims and faces iterator

local function iterPrimsFaces()
    local prim = 1
    local lastPrim = ll.GetNumberOfPrims()
    if lastPrim == 1 then
        prim = 0
        lastPrim = 0
    end
    local faces = ll.GetLinkNumberOfSides(prim)
    local face = -1

    return function()
        face += 1
        while face >= faces do
            prim += 1
            if prim > lastPrim then
                return nil
            end
            faces = ll.GetLinkNumberOfSides(prim)
            face = 0
        end
        return prim, face
    end
end

print("\n----- all prims and faces -----\n")
for prim, face in iterPrimsFaces() do
    print(`Prim: {prim}, Face: {face}`)
end</code></pre>

Let's look at `iterPrimsFaces()`, lines 3-25:

The first part, lines 4-11, runs once when the `for` loop calls `iterPrimsFaces()`, setting up the four upvalues for our closure: `prim`, `lastPrim`, `faces`, and `face`.
- In lines 5-9, we handle a Second Life quirk: an unlinked single prim has `ll.GetNumberOfPrims()` equal to `1` and uses link number `0`, while a linkset numbers its prims from `1` to `lastPrim`. When `lastPrim == 1`, we set both `prim` and `lastPrim` to `0`.
- In line 10, `ll.GetLinkNumberOfSides(prim)` gets the number of faces on the first prim.
- In line 11, we initialize `face` to `-1`. Because faces are numbered starting at `0` and the closure increments `face` at the start of every step, the first iteration moves `face` from `-1` to `0`.

Lines 13-24 are the returned closure, called on each iteration of the `for` loop:
- In line 14, we move to the next face.
- In lines 15-22, if `face` has reached or passed `faces` for the current prim, we advance to the next `prim` (line 16).
- If `prim > lastPrim` (lines 17-19), there are no more prims left, so we return `nil` to finish the `for` loop.
- Otherwise, we look up how many faces the new prim has (line 20) and reset `face` to `0` (line 21). Using `while` instead of `if` in line 15 also ensures we safely skip any link that has `0` faces (for example, a seated avatar).
- In line 23, we return both `prim` and `face` to the `for` loop.

In lines 28-30, our `for` loop stays clean and readable, and we can easily inspect or filter specific faces right inside the loop body—for instance, finding all transparent faces:

<pre class="language-slua line-numbers"><code class="language-slua">for prim, face in iterPrimsFaces() do
    local alpha = ll.GetLinkPrimitiveParams(prim, { PRIM_COLOR, face })[2]
    if alpha < 1 then
        print(`Prim: {prim}, Face: {face}, Alpha: {alpha}`)
    end
end</code></pre>
