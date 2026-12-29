---
layout: default
title: Iterators and Closures
---

##ITERATORS AND CLOSURES

### ITERATORS

Iterators are a way to go through, to iterate over, items in a group, one at a time, usually using a for loop.

We have already used iterators with tables:
- `ipairs()`: to iterate on an array
- `pairs()`: to iterate on a dictionary

And the generalized iteration:
- <code class="language-slua">for key, value in myTab do</code>

Those are the built-in ways to iterate over tables in SLua. We can write our own iterators.

But before, we need to see how it works. For instance, this one:
- <code class="language-slua">for index, value in ipairs(myArray)</code>

It could seem that the function `ipairs()` is being called in each loop and it is returning different values each time. But it doesn't work in this way.
- The for loop calls `ipairs()` only once at the start, before the first loop.
- `ipairs()` returns another function, and it is this other function the one that is called in each loop to return the values.

The function that is in the for loop is not the iterator, it's the function that generates the iterator.
- `ipairs()` is the "generator" and the returned function is the "iterator".
- Calling `pairs()` and `ipairs()` iterators is rather a misnomer. They are actually generators that return an iterator function.

The generator, `ipairs()` in this case, returns a function that will be called continually by the `for` loop until the first value returned by this function is `nil`.
- Such functions are often anonymous. We use them without naming them. In the case of `ipairs()` and `pairs()` and the `for` loop, they are almost entirely transparent to us because we don't see the code that makes them and we don't directly see them called.

The conceptually challenging thing about iterators is keeping in mind the distinction between the iterator generator and the actual iterator function.

`ipairs()` and `pairs()` take one parameter, a table. In our own generators we can use any quantity of parameters, or none, to generate our iterators.

Let's see one simple toy example, that returns random numbers from 1 to the number that we use as parameter (from 1 to 10 in this example), and finishes the loop when (randomly) a 0 appears:

<pre class="language-slua line-numbers"><code class="language-slua">-- nonsense random iterator

local function iterRandom(mag)
    return function()
        local num = math.random(0, 10)
        return if num == 0 then nil else num
    end
end

for random in iterRandom(10) do
    print(random)  -- > 8, 6, 4, 2, 9, 4, 1, 3, 2, 5
end</code></pre>

Of course, each time it returns a different sequence of numbers.

When the `for` loop is going to start, it calls our function `iterRandom()`. Our function must return another function that the `for` loop will use to get the values in each loop. The loop will go on until our iterator function returns nil.

This is how our function works:
- `iterRandom()` returns a function, an anonymous function, and this function will be called on each loop, until it returns `nil`.
- The anonymous iterator function gets a random number, and returns `nil` if it is 0, finishing the loop. Until getting a 0 the `for` will be looping with random numbers from 1 to 10.
- `iterRandom()` is called once, before starting to loop.
- The returned anonymous function is called in each iteration of the loop, until it returns `nil`.
- The anonymous function returns a single random number each time that it is called.

Iterators are useful to iterate on anything that a single `for` loop could not do.
- They allow us to iterate through structures that are not indexed by numbers.
- They also helps us organize the code keeping iterators together with the tables that they iterate.
- An iterator can generate results from any data structure, with `ipairs()` / `pairs()` we are limited to the basic structures.

ITERATORS EXAMPLE 1

lines ITERATORS|15|31|15
<pre class="language-slua line-numbers"><code class="language-slua">
</code></pre>

Now let's see another example a bit more interesting.

The for will loop, lines 29-31, on Fibonacci numbers, a sequence where each number is the sum of the two before it, starting with 0 and 1. So it goes: 0, 1, 1, 2, 3, 5, 8, 13, and so on.

The parameter 10 in the function iterFibonacci, line 29, is the quantity of Fibonacci numbers that we want. In this example we get the first 10 numbers.

Let's look at iterFibonacci, lines 17-27.

The first part, lines 18-19, is only executed once, when the "for" loop calls our function to get the iterator.

We set the first two values of the series in a, b.

In count we will count the numbers and return nil when we arrive to the limit.

The "for" loop calls the function after "in" and it expects a function in return. It calls this returned function at the start of each loop and exits when the function returns nil.

Lines 21-26 are the function returned to the "for" loop, that will be executed in each loop.

The return statement in line 21 is executed once, it's the anonymous function returned that is executed in each loop:
	function()
		local res = a
		a, b = b, a + b
		count += 1
		return if count > limit then nil else res
	end

It's like having this code inside the "for" loop, but this way is better because we can write the iterator when we write our data structures.

The returned value will be a, the first value.

In line 23, we move the next value in b to a, for the next loop, and b is the sum of the two previous values.

The right side of the = is executed completely before starting to assign values. The a in a + b is still the previous a, before assigning a = b. No temporary variable needed.

We increment the count, and return the Fibonacci number, or nil if we have arrived to the limit.

It works, but from an LSL point of view we could see something strange there.

The iterator function is using the variables limit, a, b and count.

They are not declared in the returned function, they are in iterFibonacci().

But iterFibonacci() has finished its execution, and its variables have disappeared.

If the variables are not in the returned function nor in iterFibonacci(), where are they? We are going to see it next.


CLOSURES EXAMPLE 1

lines ITERATORS|34|49|34
<pre class="language-slua line-numbers"><code class="language-slua">
</code></pre>

We will study closures with an easier example.

createCounter(), lines 36-43, returns a function that counts. This is not an iterator, because it never returns nil to finish a loop, just counting.

The question is the same, the variable count is in createCounter(), and createCounter() has finished. But the counting function is using the variable.

In lines 47-49, we see that the variable count keeps its value and is increased each time that we call the function.

And there is more.


CLOSURES EXAMPLE 2

lines ITERATORS|52|70|52
<pre class="language-slua line-numbers"><code class="language-slua">
</code></pre>

Let's see another example with the same counting function.

Now, in lines 63-64, we are making two counters, calling createCounter() twice, each time returning a counting function.

In lines 66-70, we see that each counter is counting on its own.

So, the counting function has access to the variable count that is somewhere, and each counting function has access to its own variable count.


CLOSURES

Functions that remember the variables from the place where they were created, even after that place is gone, are called "closures".

A closure is a function that keeps access to variables from its original surroundings, even if those surroundings don’t exist anymore.

A closure is a function that has code and data. The variables that the closure uses from the external function returning it (including the external function parameters) are added to the data of the closure.

From outside the closure, these variables are not accessible, they are local to the closure.

From inside the closure, these variables are like global variables but private to that closure. They keep their values from the previous call to the function.

createCounter(), each time that it is called, creates a new function and returns it. This new closure function has its own data space with the external variables.

These variables "enclosed", "closed over", "external variables", in Luau are called "upvalues", because they come from the function that is "up" the closure.

The closure's variables are not visible outside of the generator function and the closure.

Closures are functions, like other functions, with the difference that they get upvalues, but we use them as any other function.

Let's look again at the fibonacci iterator.

lines ITERATORS|15|31|15
<pre class="language-slua line-numbers"><code class="language-slua">
</code></pre>

Which variables are the upvalues?

The upvalues are limit, a, b and count. iterFibonacci() sets their starting values. The iterator closure gets these variables in its data space, keeping their values from the previous call, and only accessible by the closure itself.

Internally, the process is this:

- Local variables are initially created on the fast memory stack when a function runs.

- When an inner function (a closure) references a local variable from its containing function, an "upvalue" is created that points to that variable on the stack.

- Just before the outer function finishes, if a closure still needs a variable, the variable's value is moved from the stack to a more permanent location on the heap. This is called "closing" the upvalue.

- The closure then updates its reference to point to this new location on the heap, ensuring the variable persists after the stack is cleared.

- If multiple closures capture the same local variable, they all share a reference to the single upvalue on the heap. Any modification by one closure is visible to the others.

- The upvalue on the heap will be automatically removed by the garbage collector once no closures are left that can access it.


ITERATOR EXAMPLE 2

Now let's look at a more useful iterator.

pairs() and the generalized iteration return the value in any order. Let's write an iterator that returns the entries in a dictionary sorted by key.

lines ITERATORS|73|91|73
<pre class="language-slua line-numbers"><code class="language-slua">
</code></pre>

The example dictionary is in lines 75-91. We are explaining some concepts in a relaxed way.

lines ITERATORS|93|116|93
<pre class="language-slua line-numbers"><code class="language-slua">
</code></pre>

The basic way to use it is in the lines 108-110.

It will be sorted alphabetically ascending.

sortedPairs() has a second, optional, parameter that is the function to be used with table.sort().

In lines 112-116 we are sorting alphabetically descending.

Let's look at sortedPairs(), lines 93-106.

The parameters are the table to sort and to loop on it, and the function for sorting.

keys is the array with the keys to be sorted. We create it in lines 96-98.

In line 99, table.sort(), no problem if the function fn is nil, we send nil and table.sort() sorts by default without a sorting function.

tab, keys and i (as the counter) are the upvalues for the returned closure.

In the closure, key is a local variable that is created new each time the closure is called in each loop.

We don't need to explicitly check for the end of the table. When i goes past the end of keys, key becomes nil, so tab[key] also evaluates to nil.

Because a for loop stops as soon as the first returned value is nil, returning nil for key automatically ends the loop—even though this iterator returns two values (key and value).

lines ITERATORS|118|126|118
<pre class="language-slua line-numbers"><code class="language-slua">
</code></pre>

Finally, let's see a demonstration that pairs() is a generator that returns an iterator function.

We call pairs() with our dictionary in line 118.

Now iter is the function returned by pairs().

In lines 121-126, we use this function to call it in each loop to get the next value in the dictionary until it returns nil.

In line 122, the function iter(), returned by pairs(), returns two values, the key and the value in the table.

The first time in the loop the variable word in iter(dictionary, word) is nil and iter() returns the first value in the table.

iter() returns nil after the last value, and we check for this nil.

Of course, this is not how you would normally use it, it's just to show how it works.

There is something different here compared to iterFibonacci() and sortedPairs().

Our custom iterators used closures with upvalues to remember where they were, that's called a stateful iterator, and the returned function didn't need any arguments.

But pairs() and ipairs(), are stateless iterators.

Instead of creating a closure, pairs() returns three things to the for loop:
- a stateless iterator function (next)
- the table itself
- the starting key (nil).
The for loop then passes (table, previousKey) back into that function on every step. 
In line 118 we only grabbed the first return value (iter), which is why we pass dictionary and word into iter(dictionary, word) manually in the repeat loop.
