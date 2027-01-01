---
layout: default
title: Buffers
---

## Buffers

In SLua, a `buffer` is a fixed-size block of raw memory used to store binary data.
- Unlike a table, a buffer doesn't store keys and values, it is simply a continuous row of bytes.
- Unlike a string, a buffer is mutable: we can change bytes inside it directly in place instead of creating a new copy every time.
- The `buffer` library gives us functions to create buffers and to read and write strings, numbers, and vectors inside them.

Why use a buffer instead of a regular string or table?
- **Saving script memory:** In SLua, every value stored in a table takes 16 bytes (plus table overhead), no matter how small the number is. Storing 1,000 small numbers in a table takes well over 16 KB of script memory. Storing 1,000 small numbers in a buffer can take just 1,000 or 2,000 bytes—a huge advantage in Second Life scripts.
- **Building strings without copying:** Strings in SLua are immutable. Every time we concatenate (`..`) something to a string in a loop, SLua has to allocate a brand-new string and copy all the previous text into it. Writing into a buffer modifies the existing memory directly, which is much faster for large or repeated text building.
- **Compact data & binary formats:** Buffers let us pack multiple values tightly together for custom serialization, Linkset Data, or binary protocols.

One important rule to remember right from the start:
- **Buffer offsets start at `0`, not `1`.**
  - Just like tables start at index `1`, buffers start at byte `0`. A 4-byte buffer has offsets `0`, `1`, `2`, and `3`.

### Creating, writing, and reading strings

Let's start with a simple example using strings.

<pre class="language-slua line-numbers"><code class="language-slua">-- buffers with strings
local b = buffer.create(11)
print(buffer.len(b))  --> 11

buffer.writestring(b, 0, "Hello World")
print(buffer.readstring(b, 0, 11))  --> Hello World
print(buffer.readstring(b, 6, 5))   --> World

buffer.writestring(b, 6, "SLua!")
print(buffer.tostring(b))           --> Hello SLua!</code></pre>

Here is what each function does:
- **`buffer.create(size)`** : Creates a new buffer with the given `size` in bytes.
  - Every byte starts initialized to `0`.
- **`buffer.len(b)`** : Returns the total size of the buffer in bytes.
  - Notice that the `#` operator does not work on buffers, we have to use `buffer.len()`.
- **`buffer.writestring(b, offset, str)`** : Writes the characters of `str` into `b`, starting at `offset` (`0` is the very beginning).
  - You can also pass an optional fourth parameter, `count`, if you only want to write the first `count` bytes of the string.
- **`buffer.readstring(b, offset, count)`** : Reads `count` bytes starting at `offset` and returns them as a string.
  - In line 7, reading `5` bytes starting at offset `6` skips `"Hello "` (offsets `0` to `5`) and reads `"World"`.
- In line 9, we overwrite part of the buffer in place:
  - writing `"SLua!"` at offset `6` replaces `"World"` without touching `"Hello "` and without creating a new buffer.
- **`buffer.tostring(b)`** : Converts the entire buffer into a string.
  - Be careful with `buffer.tostring()` if your buffer has unused space at the end: it includes all bytes up to `buffer.len(b)`, including any `0` bytes.
  - When you only want the part you actually wrote, use `buffer.readstring(b, 0, usedLength)` instead.

We can also create a buffer directly from an existing string with `buffer.fromstring(str)`:
- <code class="language-slua">local b = buffer.fromstring("Hello World")</code>
  - This creates an 11-byte buffer already filled with `"Hello World"`.

### Packing numbers

Buffers aren't just for text, their main strength is storing numbers compactly using exact binary types.

The `buffer` library has pairs of `write*` and `read*` functions for numbers, and their names follow a simple pattern:
- **`i`** = **signed integer** (whole numbers, positive or negative)
- **`u`** = **unsigned integer** (whole numbers, `0` and positive only)
- **`f`** = **floating-point** (numbers with decimals)
- Followed by the size in **bits**: `8`, `16`, `32`, or `64` (divide by `8` to get the number of bytes).

| -- Prefix + Bits -- | -- Bytes -- | -- Range / Precision -- | -- Functions -- |
| :--- | :--- | :--- | :--- |
| `i8` / `u8` | 1 byte | `-128` to `127` / `0` to `255` | `writei8`, `readi8`, `writeu8`, `readu8` |
| `i16` / `u16` | 2 bytes | `-32768` to `32767` / `0` to `65535` | `writei16`, `readi16`, `writeu16`, `readu16` |
| `i32` / `u32` | 4 bytes | ~`-2.14B` to `2.14B` / `0` to ~`4.29B` | `writei32`, `readi32`, `writeu32`, `readu32` |
| `f32` | 4 bytes | Single-precision decimal (~7 digits) | `writef32`, `readf32` |
| `f64` | 8 bytes | Double-precision decimal (standard SLua number) | `writef64`, `readf64` |

Let's pack three different values, an ID, a score, and a speed, into a single 10-byte buffer:

<pre class="language-slua line-numbers"><code class="language-slua">-- packing numbers into a buffer
local record = buffer.create(10)

buffer.writeu16(record, 0, 1024)   -- 2 bytes (offsets 0..1)
buffer.writei32(record, 2, -250)   -- 4 bytes (offsets 2..5)
buffer.writef32(record, 6, 3.5)    -- 4 bytes (offsets 6..9)

local id = buffer.readu16(record, 0)
local score = buffer.readi32(record, 2)
local speed = buffer.readf32(record, 6)

print(id, score, speed)  --> 1024    -250    3.5</code></pre>

Notice how the offsets line up like puzzle pieces:
- `id` uses `u16` (2 bytes), so it goes at offset `0` and occupies bytes `0` and `1`.
- `score` can be negative and larger than `32767`, so we use `i32` (4 bytes) starting right after `id` at offset `2`, occupying bytes `2` to `5`.
- `speed` has decimals, so we use `f32` (4 bytes) starting at offset `6`, occupying bytes `6` to `9`.
- `2 + 4 + 4 = 10` bytes total—fitting our 10-byte buffer with zero wasted space.
- In lines 8–10, we read each value back using the same type and offset we wrote it with.

Keep two details in mind when working with numbers in buffers:
- **Bounds checking:** Trying to read or write past the end of a buffer (for example, calling `buffer.readi32(record, 8)` on a 10-byte buffer) throws a runtime error.
- **Byte order:** Buffers store multi-byte numbers in **little-endian** order (least significant byte first). As long as you read and write with SLua's `buffer` functions, you don't need to worry about it, it only matters if you exchange raw binary bytes with external servers or file formats.

### Copying, filling, and SLua helpers

Besides reading and writing individual values, the `buffer` library gives us two bulk operations that work directly on memory without creating intermediate strings:
- **`buffer.fill(b, offset, value, count?)`** : Sets `count` bytes starting at `offset` to the byte `value` (`0` to `255`).
  - If `count` is omitted, it fills from `offset` to the end of the buffer.
- **`buffer.copy(target, targetOffset, source, sourceOffset?, count?)`** : Copies bytes from `source` into `target`.
  - If `sourceOffset` is omitted, it starts at `0`.
  - If `count` is omitted, it copies the rest of `source`.
  - It even works safely when `target` and `source` are the same buffer.

<pre class="language-slua line-numbers"><code class="language-slua">-- copy and fill
local bufA = buffer.fromstring("ABCDEF")
local bufB = buffer.create(6)

buffer.fill(bufB, 0, string.byte("-"))   -- fill all 6 bytes with '-'
buffer.copy(bufB, 2, bufA, 1, 3)         -- copy 3 bytes ("BCD") into bufB at offset 2

print(buffer.tostring(bufB))  --> --BCD-</code></pre>

- In line 5, `buffer.fill()` fills all 6 bytes of `bufB` with `"-"` (`string.byte("-")` gives the numeric byte code `45`), turning it into `"------"`.
  - Calling `buffer.fill(b, 0, 0)` is also a fast way to reset an entire buffer back to zeros so we can reuse it.
- In line 6, `buffer.copy()` takes `3` bytes from `bufA` starting at offset `1` (`"BCD"`) and writes them into `bufB` starting at offset `2`, giving `"--BCD-"`.

### Vectors and `llbase64`

The `buffer` library also includes functions to read and write `vector` values directly as 32-bit floats, instead of packing `.x`, `.y`, and `.z` one by one:
- **`buffer.writevectorf32x3(b, offset, vec)`** / **`buffer.readvectorf32x3(b, offset)`** : Writes or reads all 3 components (`x`, `y`, `z`) of a `vector` as 32-bit floats (**12 bytes** total).
- **`buffer.writevectorf32x2(b, offset, vec)`** / **`buffer.readvectorf32x2(b, offset)`** : Writes or reads only `x` and `y` (**8 bytes** total; when reading back, `z` is `0`).

And on the Second Life side, functions like `ll.LinksetDataWrite()`, `ll.LinkMessage()`, and HTTP requests expect strings rather than raw buffers. We can bridge them using **`llbase64`**:
- **`llbase64.encode(b)`** and **`llbase64.decode(str, true)`** : LL functions like `ll.LinksetDataWrite()`, `ll.LinkMessage()`, and HTTP requests expect strings, not raw buffers.
  - `llbase64.encode()` turns a buffer into a safe Base64 string, and passing `true` as the second parameter to `llbase64.decode()` turns that string back into a `buffer` (without `true`, it returns a string).

<pre class="language-slua line-numbers"><code class="language-slua">-- vectors and base64 in SLua
local packet = buffer.create(12)
local pos = vector(128.5, 64.25, 22.0)

buffer.writevectorf32x3(packet, 0, pos)

local encoded = llbase64.encode(packet)
print(type(encoded), #encoded)  --> string    16

local restored = llbase64.decode(encoded, true)
print(buffer.readvectorf32x3(restored, 0))  --> &lt;128.5, 64.25, 22&gt;</code></pre>

- In line 5, a single `writevectorf32x3()` packs all three coordinates of `pos` into our 12-byte buffer.
- In line 7, `llbase64.encode()` turns those 12 binary bytes into a 16-character Base64 string ready to save in Linkset Data or send over a link message or HTTP.
- In line 10, `llbase64.decode(encoded, true)` reconstructs the exact 12-byte buffer, and line 11 reads our `vector` back out.

### A compact array of 16-bit integers

Now let's combine buffers with metatables to build a custom `Int16Array` type that looks and behaves just like a normal SLua array (`arr[1]`, `#arr`, `for i, v in arr do`), while storing every number in 2 bytes instead of 16.

<pre class="language-slua line-numbers"><code class="language-slua">-- compact array of signed 16-bit integers
local function createInt16Array(elements)
    local I16_MIN = -32768
    local I16_MAX = 32767
    local BYTES_PER_I16 = 2

    local buf

    local function isWrong(value, min, max)
        return type(value) ~= "number" or value < min or value > max or math.floor(value) ~= value
    end

    local function iterNext(_self, index)
        local nextIndex = index + 1
        if nextIndex <= elements then
            return nextIndex, buffer.readi16(buf, (nextIndex - 1) * BYTES_PER_I16)
        end
        return nil
    end

    local metatable = {
        __index = function(_self, index)
            if isWrong(index, 1, elements) then
                error(`Index out of range: {index} (expected integer 1 to {elements})`, 2)
            end
            return buffer.readi16(buf, (index - 1) * BYTES_PER_I16)
        end,

        __newindex = function(_self, index, value)
            if isWrong(index, 1, elements) then
                error(`Index out of range: {index} (expected integer 1 to {elements})`, 2)
            end
            if isWrong(value, I16_MIN, I16_MAX) then
                error(`Value out of range: {value} (expected integer {I16_MIN} to {I16_MAX})`, 2)
            end
            buffer.writei16(buf, (index - 1) * BYTES_PER_I16, value)
        end,

        __len = function(_self)
            return elements
        end,

        __iter = function(self)
            return iterNext, self, 0
        end,

        __tostring = function(_self)
            return `Int16Array({elements})`
        end,

        __metatable = "locked",
    }

    if isWrong(elements, 1, 60000) then
        error("elements must be a positive integer", 2)
    end

    buf = buffer.create(elements * BYTES_PER_I16)

    return setmetatable({}, metatable)
end

-- Example usage
local arr = createInt16Array(5)

-- Empty (unwritten) slots return 0
print(`Initial arr[3] = {arr[3]}`)  --> Initial arr[3] = 0

-- Write valid signed 16-bit integers
arr[1] = -32768
arr[2] = 42
arr[5] = 32767

print(`Array length = {#arr}`)  --> Array length = 5

-- Iterate with generalized iteration (`for i, v in arr do`)
for i, v in arr do
    print(`arr[{i}] = {v}`)
end
--> arr[1] = -32768
--> arr[2] = 42
--> arr[3] = 0
--> arr[4] = 0
--> arr[5] = 32767

-- Demonstrate error checking with pcall
local ok1, err1 = pcall(function()
    return arr[6]  -- Out-of-bounds index
end)
print(`Read index 6 -> ok={ok1}, err={err1}`)

local ok2, err2 = pcall(function()
    arr[0] = 10  -- Out-of-bounds index (1-based)
end)
print(`Write index 0 -> ok={ok2}, err={err2}`)

local ok3, err3 = pcall(function()
    arr[1] = 32768  -- Exceeds signed 16-bit max (32767)
end)
print(`Write 32768 -> ok={ok3}, err={err3}`)

local ok4, err4 = pcall(function()
    arr[1] = 1.5  -- Not an integer
end)
print(`Write 1.5 -> ok={ok4}, err={err4}`)</code></pre>

Let's look at how the buffer and metatable work together:

**Empty proxy table** (line 60)
- `createInt16Array()` returns an empty table `{}` with `metatable` attached.
- Because the table itself stays empty, every read triggers `__index` and every write triggers `__newindex`.
- The actual numbers live privately inside `buf` (line 58), allocated with `elements * 2` bytes (`BYTES_PER_I16`).

**Translating 1-based indexes to 0-based byte offsets** (lines 26 and 36)
- SLua arrays start at `1`, while buffers start at `0`, and each `i16` takes `2` bytes.
- The formula `(index - 1) * BYTES_PER_I16` maps index `1` to byte `0`, index `2` to byte `2`, index `3` to byte `4`, and so on.

- **Validation via `isWrong()`** (lines 9–11)
  - Checks that a value is a whole number within `[min, max]`.
  - Line 54 uses it to ensure `elements` is a valid integer (with a safety cap of `60000`, about 120 KB).
  - `__index` (lines 22–27) and `__newindex` (lines 29–37) use it to catch out-of-range indexes, non-integers like `1.5`, or values outside `-32768` to `32767`.
  - Passing `2` as the second argument to `error(..., 2)` reports the error at the caller's line (lines 88, 93, 98, 103) rather than inside the metatable function.

- **Length, iteration, formatting, and locking**
  - `__len` (lines 39–41) makes `#arr` return `elements`.
  - `__iter` (lines 43–45) returns our `iterNext` function (lines 13–19), `self`, and starting index `0`, so `for i, v in arr do` steps from `1` to `elements`.
  - `__tostring` (lines 47–49) gives a readable label (`Int16Array(5)`).
  - `__metatable = "locked"` (line 51) protects the metatable from tampering.

Notice in line 67 that unwritten slots return `0` (not `nil`), because `buffer.create()` initializes every byte to `0`.

### Resizable buffers: a `StringBuilder` class

Buffers have a fixed size once created, you can't directly make an existing buffer larger. When you don't know the final size up front (for example, building a large string in a loop), the standard pattern is to:
- Keep track of both the buffer's current capacity and how many bytes are used so far.
- When the buffer fills up, create a larger buffer, copy the existing bytes into it with `buffer.copy()`, and replace the old buffer.

Let's build a `StringBuilder` class that uses this pattern:

<pre class="language-slua line-numbers"><code class="language-slua">-- StringBuilder using a resizable buffer
local StringBuilder = {}
StringBuilder.__index = StringBuilder

setmetatable(StringBuilder, {
    __call = function(_, ...)
        return StringBuilder:new(...)
    end
})

function StringBuilder:new(initialCapacity)
    initialCapacity = initialCapacity or 256
    local self = {
        _buf = buffer.create(initialCapacity),
        _capacity = initialCapacity,
        _length = 0
    }
    setmetatable(self, StringBuilder)
    return self
end

function StringBuilder:_grow(minSize)
    local newCapacity = self._capacity
    while newCapacity < minSize do
        newCapacity *= 2
    end
    local newBuf = buffer.create(newCapacity)
    buffer.copy(newBuf, 0, self._buf, 0, self._length)
    self._buf = newBuf
    self._capacity = newCapacity
end

function StringBuilder:append(value)
    local str = tostring(value)
    local newLength = self._length + #str
    if newLength > self._capacity then
        self:_grow(newLength)
    end
    buffer.writestring(self._buf, self._length, str)
    self._length = newLength
    return self
end

function StringBuilder:tostring()
    return buffer.readstring(self._buf, 0, self._length)
end

function StringBuilder:len()
    return self._length
end

function StringBuilder:clear()
    self._buf = buffer.create(self._capacity)
    self._length = 0
end

function StringBuilder:__tostring()
    return self:tostring()
end

function StringBuilder:__len()
    return self:len()
end

-- Example usage
local strbuf = StringBuilder(1000)

for i = 1, 5000 do
    strbuf:append(i)
end

local str = strbuf:tostring()
print(#str)  --> 18893</code></pre>

Let's break down how `StringBuilder` works:

**Creating instances** (lines 2–20)
- `StringBuilder:new(initialCapacity)` (lines 11–20) creates a table holding the buffer (`_buf`), its allocated size (`_capacity`, defaulting to `256` bytes), and how many bytes have actually been written (`_length`, starting at `0`).
- Attaching `__call` on `StringBuilder` (lines 5–9) lets us write `StringBuilder(1000)` (line 66) as a shorthand for `StringBuilder:new(1000)`.

**Growing when full** (`_grow`, lines 22–31)
- Instead of growing by just a few bytes every time, lines 24–26 double `_capacity` until it is at least `minSize`. Doubling keeps reallocations rare even if we append thousands of times.
- Line 27 creates `newBuf`, and line 28 copies the `_length` used bytes from `_buf` into `newBuf` starting at offset `0`.
- Lines 29–30 swap in the new buffer and capacity; the old buffer has no remaining references and is automatically garbage collected.

**Appending text** (`append`, lines 33–42)
- Converts `value` with `tostring()` and checks if `self._length + #str` exceeds `_capacity`. If it does, lines 36–38 call `self:_grow(newLength)` first.
-  Line 39 writes `str` directly at offset `self._length`, line 40 updates `_length`, and line 41 returns `self` so calls can be chained (for example, `strbuf:append("Hello "):append("SLua")`).

**Reading and clearing** (lines 44–63)
- `tostring()` (lines 44–46) uses `buffer.readstring(self._buf, 0, self._length)` instead of `buffer.tostring(self._buf)`, so we only get the `self._length` bytes we actually wrote, ignoring any unused space at the end of `_buf`.
- `clear()` (lines 52–55) resets the builder with a fresh empty buffer and sets `_length` back to `0`. *(If you want to avoid allocating a new buffer when clearing, you can simply set `self._length = 0`, and optionally call `buffer.fill(self._buf, 0, 0)`.)*
- `__tostring` and `__len` (lines 57–63) let us use `print(strbuf)` and `#strbuf` directly.

In lines 66–73, we start with 1,000 bytes and append all numbers from `1` to `5000` (18,893 characters total). Even though the buffer had to grow a few times along the way (`1000` → `2000` → `4000` → `8000` → `16000` → `32000`), it only copied the data 5 times instead of 5,000 times.

### Summary

All buffer offsets are **0-based** (`0` to `buffer.len(b) - 1`), and multi-byte numbers use **little-endian** byte order. Reading or writing out of bounds throws a runtime error.

##### Creating, sizing, and converting
- **`buffer.create(size)`** : Creates a new zero-filled buffer of `size` bytes.
- **`buffer.len(b)`** : Returns the size of `b` in bytes (`#b` does not work on raw buffers).
- **`buffer.fromstring(str)`** : Creates a new buffer initialized with the bytes of `str`.
- **`buffer.tostring(b)`** : Returns the entire buffer `b` as a string.

##### Strings and bulk memory operations
- **`buffer.writestring(b, offset, str, count?)`** : Writes `str` (or its first `count` bytes) into `b` at `offset`.
- **`buffer.readstring(b, offset, count)`** : Reads `count` bytes from `b` starting at `offset` and returns them as a string.
- **`buffer.copy(target, targetOffset, source, sourceOffset?, count?)`** : Copies bytes from `source` to `target` (safe even when `target` and `source` are the same buffer).
- **`buffer.fill(b, offset, value, count?)`** : Fills `count` bytes (or until the end of `b` if omitted) starting at `offset` with the byte `value` (`0`–`255`).

##### Reading and writing numbers
- **Signed integers** : `readi8`/`writei8` (1 byte), `readi16`/`writei16` (2 bytes), `readi32`/`writei32` (4 bytes).
- **Unsigned integers** : `readu8`/`writeu8` (1 byte), `readu16`/`writeu16` (2 bytes), `readu32`/`writeu32` (4 bytes).
- **Floating-point** : `readf32`/`writef32` (4 bytes), `readf64`/`writef64` (8 bytes).

##### Vectors
- **`buffer.readvectorf32x3(b, offset)`** / **`buffer.writevectorf32x3(b, offset, vec)`** : Reads or writes a 3D `vector` (`x`, `y`, `z`) using 12 bytes.
- **`buffer.readvectorf32x2(b, offset)`** / **`buffer.writevectorf32x2(b, offset, vec)`** : Reads or writes `x` and `y` of a `vector` using 8 bytes (`z` reads back as `0`).

##### Bit-level access
- **`buffer.readbits(b, bitOffset, bitCount)`** : Reads `bitCount` bits (`0`–`32`) as an unsigned integer starting at bit offset `bitOffset`.
- **`buffer.writebits(b, bitOffset, bitCount, value)`** : Writes the lowest `bitCount` bits (`0`–`32`) of `value` starting at bit offset `bitOffset`.

##### `llbase64`
- **`llbase64.encode(b)`** / **`llbase64.decode(str, true)`**: Converts a buffer to a Base64 string and back into a `buffer` for storage or messaging (Linkset Data, link messages, HTTP).
