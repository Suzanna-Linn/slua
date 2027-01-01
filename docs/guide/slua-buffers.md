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
- **`buffer.create(size)** : Creates a new buffer with the given `size` in bytes.
  - Every byte starts initialized to `0`.
- **buffer.len(b)`** : Returns the total size of the buffer in bytes.
  - Notice that the `#` operator does not work on buffers, we have to use `buffer.len()`.
- **`buffer.writestring(b, offset, str)`** : Writes the characters of `str` into `b`, starting at `offset` (`0` is the very beginning).
  - You can also pass an optional fourth parameter, `count`, if you only want to write the first `count` bytes of the string.
- **`buffer.readstring(b, offset, count)`** : Reads `count` bytes starting at `offset` and returns them as a string.
  - In line 7, reading `5` bytes starting at offset `6` skips `"Hello "` (offsets `0` to `5`) and reads `"World"`.
- In line 9, we overwrite part of the buffer in place: writing `"SLua!"` at offset `6` replaces `"World"` without touching `"Hello "` and without creating a new buffer.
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

| Prefix + Bits | Bytes | Range / Precision | Functions |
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

#### Second Life extras: vectors and Base64

SLua also extends the standard Luau `buffer` library with functions to read and write `vector` values directly, and integrates buffers with `llbase64`:
- **`buffer.writevectorf32x3(b, offset, vec)`** / **`buffer.readvectorf32x3(b, offset)`** : Writes or reads all 3 components (`x`, `y`, `z`) of a `vector` as 32-bit floats (**12 bytes** total).
- **`buffer.writevectorf32x2(b, offset, vec)`** / **`buffer.readvectorf32x2(b, offset)`** : Writes or reads only `x` and `y` (**8 bytes** total; when reading back, `z` is `0`).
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

