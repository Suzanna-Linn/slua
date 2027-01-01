---
layout: default
title: Dates and Times
---

## Dates and Times

SLua's built-in functions for working with dates and times are much more flexible and convenient than the LL ones.

With LL functions, `ll.GetDate()` gives us only a basic UTC date string (`"YYYY-MM-DD"`).
- Since UTC does not use Daylight Saving Time, it is 7 hours ahead of Second Life Time (SLT) in summer and 8 hours ahead in winter.
- There is no direct way to format dates, calculate future dates, or extract parts like the day of the week.

SLua gives us the `os` library (`os.time()`, `os.date()`, `os.difftime()`, and `os.clock()`) to work with timestamps, format dates and times, and measure elapsed time.
- Note that SLua only includes this safe subset of standard Lua's `os` library.
- Functions that access the host operating system or files are not available.

We will also see how a few `ll.*` functions still complement `os` when we need SLT or sub-second precision.

### `os.time()`

- `os.time()` returns a **Unix timestamp**: the number of seconds elapsed since January 1, 1970, at 00:00:00 UTC.
- Called with no arguments, it returns the current UTC time as a number.
- Called with a table describing a date and time, it returns the Unix timestamp for that specific moment.

The format is:  
<code class="language-slua">local now = os.time()</code>  
or with a date table:  
<code class="language-slua">local timestamp = os.time({ year = 2026, month = 2, day = 1, hour = 10, min = 30, sec = 0 })</code>

When passing a table to `os.time()`:
- `year`, `month`, and `day` are required.
- `hour`, `min`, and `sec` are optional.
- Watch out for the defaults: `min` and `sec` default to `0`, **but `hour` defaults to `12` (noon)**, not `0` (midnight). Always set `hour = 0` explicitly if you want the start of the day.
- `os.time()` treats the table values as UTC and automatically normalizes out-of-range numbers (for example, `day = 32` in January rolls over to February 1).

<pre class="language-slua line-numbers"><code class="language-slua">-- os.time()
local now = os.time()
print("Current timestamp:", now)

local meeting = os.time({ year = 2026, month = 2, day = 1, hour = 10, min = 30, sec = 0 })
print("Meeting:", meeting)      --> Meeting: 1769941800

local startOfDay = os.time({ year = 2026, month = 2, day = 15, hour = 0 })
print("Start of day:", startOfDay)  --> Start of day: 1771113600

local noonDefault = os.time({ year = 2026, month = 2, day = 15 })
print("Default hour:", noonDefault) --> Default hour: 1771156800</code></pre>

In line 2, `os.time()` gives us the current timestamp, which is great for storing when something happened or comparing two points in time.
- In line 5, we pass all six fields to get the exact timestamp for February 1, 2026, at 10:30:00 UTC.
- In line 8, we set `hour = 0` (letting `min` and `sec` default to `0`) to get midnight at the start of February 15, 2026.
- In line 11, we omit `hour`, so `os.time()` defaults to `12:00:00` (43,200 seconds later than line 8).

### `os.date()`

- `os.date()` converts a Unix timestamp back into a human-readable string or a table of separate date and time components.

The format is:  
`os.date([format [, time]])`

Both parameters are optional:
- `format`: A string telling `os.date()` what to return. If omitted, it defaults to `"%c"` (a standard date and time string).
- `time`: A Unix timestamp (like one from `os.time()`). If omitted, it defaults to the current time.

Starting the `format` string with `"!"` forces `os.date()` to use UTC. Without `"!"`, `os.date()` uses the local timezone of the server running the script.
- In Second Life, simulators run in UTC, so `os.date()` currently returns UTC even without `"!"`.
- However, we should always include `"!"` anyway, so our scripts keep working reliably if that ever changes in the future (or when testing code outside Second Life).

#### Getting a table of components (`"!*t"`)

If we pass `"!*t"` as the format, `os.date()` returns a table with 9 keys:
- `year` : full 4-digit year (e.g., `2026`)
- `month` : month (`1`–`12`)
- `day` : day of the month (`1`–`31`)
- `hour` : hour in 24-hour format (`0`–`23`)
- `min` : minute (`0`–`59`)
- `sec` : second (`0`–`59`)
- `wday` : day of the week (`1` = Sunday, `7` = Saturday)
- `yday` : day of the year (`1`–`366`)
- `isdst` : boolean (`true` if Daylight Saving Time is active; always `false` in UTC)

<pre class="language-slua line-numbers"><code class="language-slua">-- os.date() with "!*t"
local dtTab = os.date("!*t")
print(`UTC now: {dtTab.year}-{dtTab.month}-{dtTab.day} {dtTab.hour}:{dtTab.min}:{dtTab.sec}`)

local pastTimestamp = os.time({ year = 2026, month = 2, day = 1, hour = 10, min = 30, sec = 0 })
local pastTab = os.date("!*t", pastTimestamp)
print("Day of week (1=Sun):", pastTab.wday)  --> Day of week (1=Sun): 1
print("Day of year:", pastTab.yday)          --> Day of year: 32</code></pre>

In line 2, we get a table with the current UTC date and time.
- Notice in line 3 that numeric fields like `month`, `day`, or `sec` are plain numbers without leading zeros (for example, `2` instead of `"02"`).
- In lines 5–6, we combine `os.time()` and `os.date()` to inspect a specific past or future date, for instance, finding out that February 1, 2026 was a Sunday (`wday == 1`) and the 32nd day of the year (`yday == 32`).

#### Getting a formatted string

Instead of building strings manually from a table, we can pass a format string containing `%` specifiers directly to `os.date()`.

<pre class="language-slua line-numbers"><code class="language-slua">-- os.date() with format strings
local ts = os.time({ year = 2026, month = 2, day = 1, hour = 10, min = 30, sec = 0 })

print(os.date("!%Y-%m-%d", ts))           --> 2026-02-01
print(os.date("!%H:%M:%S", ts))           --> 10:30:00
print(os.date("!%A, %B %d, %Y", ts))      --> Sunday, February 01, 2026
print(os.date("!%I:%M %p", ts))           --> 10:30 AM</code></pre>

Notice that we still put `!` at the very start of the format string (before the first `%`), and `os.date()` automatically pads values like `%m`, `%d`, `%H`, `%M`, and `%S` with leading zeros.

Here are all the format specifiers supported by `os.date()` in SLua (based on the C `strftime` standard). The example column shows the output for `2026-02-01 10:30:00 UTC`:

| Specifier | Meaning | Example |
| :--- | :--- | :--- |
| `%a` | Abbreviated weekday name | `Sun` |
| `%A` | Full weekday name | `Sunday` |
| `%b` | Abbreviated month name | `Feb` |
| `%B` | Full month name | `February` |
| `%c` | Standard date and time representation | `Sun Feb  1 10:30:00 2026` |
| `%d` | Day of the month (`01`–`31`) | `01` |
| `%H` | Hour, 24-hour clock (`00`–`23`) | `10` |
| `%I` | Hour, 12-hour clock (`01`–`12`) | `10` |
| `%j` | Day of the year (`001`–`366`) | `032` |
| `%m` | Month (`01`–`12`) | `02` |
| `%M` | Minute (`00`–`59`) | `30` |
| `%p` | `"AM"` or `"PM"` | `AM` |
| `%S` | Second (`00`–`60`) | `00` |
| `%U` | Week number of the year, Sunday as first day (`00`–`53`) | `05` |
| `%w` | Weekday as a number (`0` = Sunday, `6` = Saturday) | `0` |
| `%W` | Week number of the year, Monday as first day (`00`–`53`) | `04` |
| `%x` | Standard date representation | `02/01/26` |
| `%X` | Standard time representation | `10:30:00` |
| `%y` | Two-digit year (`00`–`99`) | `26` |
| `%Y` | Full four-digit year | `2026` |
| `%z` | Offset from UTC (`+hhmm` / `-hhmm`) | `+0000` |
| `%Z` | Timezone name or abbreviation | `UTC` |
| `%%` | Literal `%` character | `%` |

Be careful with `%w` vs `wday`:
- In `"!*t"` tables, `wday` uses `1` for Sunday through `7` for Saturday.
- In format strings, `%w` uses `0` for Sunday through `6` for Saturday.

Note that SLua only supports the specifiers listed in the table above; extra platform-specific specifiers from C99 (like `%F` or `%T`) are not supported and will raise an error.

