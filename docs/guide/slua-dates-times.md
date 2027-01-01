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
print("Meeting:", meeting)          --> Meeting: 1769941800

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

**Getting a table of components (`"!*t"`)**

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

**Getting a formatted string**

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

### Formatting and Parsing Date Strings

When working with dates and times in scripts, like displaying them in hover text or reading them from a notecard, we often need to convert between 3 separate variables (year, month, day or hour, minute, second) and a single formatted string.

**Formatting variables into a string with `string.format()`**

`string.format()` builds a formatted string by replacing `%` placeholders with the values of variables passed after the format string.
- `%d` formats a value as a whole number (integer).
- `%02d` formats it as at least 2 digits, padding with `0` on the left if needed (so `5` becomes `"05"`).
- `%04d` pads with `0` on the left to 4 digits (useful for years).

<pre class="language-slua line-numbers"><code class="language-slua">-- string.format() with 3 variables
local year, month, day = 2027, 1, 5
local hour, min, sec = 9, 4, 30

local dateStr = string.format("%04d-%02d-%02d", year, month, day)
local timeStr = string.format("%02d:%02d:%02d", hour, min, sec)

print(dateStr)  --> 2027-01-05
print(timeStr)  --> 09:04:30</code></pre>

Without zero-padding, `1` and `5` would print as `2027-1-5`, which looks inconsistent and sorts poorly as text.
- Using `"%04d-%02d-%02d"` in line 5 ensures single-digit months and days always appear as two digits.

We can also use `string.format()` together with `os.date("!*t")` to attach ready-to-use formatted strings directly onto a date/time table:

<pre class="language-slua line-numbers"><code class="language-slua">-- Building a reusable UTC date/time table
local function getDateTimeUTC()
    local dtTab = os.date("!*t")
    dtTab.date = string.format("%02d/%02d/%04d", dtTab.month, dtTab.day, dtTab.year)
    dtTab.time = string.format("%02d:%02d:%02d", dtTab.hour, dtTab.min, dtTab.sec)
    dtTab.date8 = string.format("%04d%02d%02d", dtTab.year, dtTab.month, dtTab.day)
    return dtTab
end

local utc = getDateTimeUTC()
print(`UTC: {utc.date} {utc.time} (sortable: {utc.date8})`)</code></pre>

In `getDateTimeUTC()` (lines 2–8), we get the raw numbers from `os.date("!*t")` in line 3, then add three pre-formatted fields in lines 4–6:
- `dtTab.date` in `MM/DD/YYYY` format (line 4).
- `dtTab.time` in `HH:MM:SS` format (line 5).
- `dtTab.date8` in `YYYYMMDD` format (line 6), which is great for filenames or sorting dates alphabetically.

**Extracting 3 variables from a string with `string.match()`**

To go the other way, taking a date or time string and splitting it into 3 separate variables, we can use `string.match()` with captures `(...)`.
- In a string pattern, `%d+` means "one or more digits", and wrapping it in parentheses `(%d+)` captures that match and returns it as a value.
- If a pattern has 3 capture groups, `string.match()` returns all 3 values at once.

<pre class="language-slua line-numbers"><code class="language-slua">-- string.match() to extract 3 variables
local dateStr = "2027-01-05"
local timeStr = "09:04:30"

local yearStr, monthStr, dayStr = string.match(dateStr, "(%d+)-(%d+)-(%d+)")
local hourStr, minStr, secStr = string.match(timeStr, "(%d+):(%d+):(%d+)")

print(yearStr, monthStr, dayStr)  --> 2027    01    05
print(hourStr, minStr, secStr)    --> 09      04    30

-- Convert to numbers if we want to use os.time() or do math
if yearStr and monthStr and dayStr then
    local ts = os.time({
        year = tonumber(yearStr),
        month = tonumber(monthStr),
        day = tonumber(dayStr),
        hour = 0,
    })
    print("Weekday (1=Sun):", os.date("!*t", ts).wday)  --> Weekday (1=Sun): 3
end</code></pre>

Notice two important details in this example:
- `string.match()` returns **strings** (for instance `"01"`, not `1`), or `nil` if the input string did not match the pattern.
- If we want to pass those values to `os.time()` or use them in calculations, we first check that they are not `nil` (line 12) and convert them with `tonumber()` (lines 14–16).
- Using `(%d+)` instead of `(%d%d)` also works if the input string omits leading zeros (such as `"2027-1-5"`).

### Measuring Time: Timestamp Differences and `os.clock()`

**Subtracting timestamps (and `os.difftime()`)**

Because `os.time()` in SLua always returns a plain number in seconds, we can find how much time has passed between two timestamps, or how long until a future event, simply by subtracting them:

<code class="language-slua">local seconds = endTime - startTime</code>

You may also see `os.difftime(t2, t1)` in standard Lua examples. In Luau, `os.difftime()` simply returns `t2 - t1`; the official Luau documentation notes that it is provided for compatibility only and recommends using `t2 - t1` directly instead.

<pre class="language-slua line-numbers"><code class="language-slua">-- Measuring time between two timestamps
local now = os.time({ year = 2027, month = 1, day = 1, hour = 9, min = 30, sec = 0 })
local eventTime = os.time({ year = 2027, month = 2, day = 1, hour = 0 })

local diff = eventTime - now

local days = math.floor(diff / 86400)
local hours = math.floor((diff % 86400) / 3600)
local mins = math.floor((diff % 3600) / 60)
local secs = diff % 60

print(`Time remaining: {days}d {hours}h {mins}m {secs}s`)
--> Time remaining: 30d 14h 30m 0s</code></pre>

- In line 5, subtracting `now` from `eventTime` gives us the total difference in seconds (`2644200`).
- In lines 7–10, we break that total down into days, hours, minutes, and seconds using `86400` (seconds in a day), `3600` (seconds in an hour), and `60` (seconds in a minute).
- Note that if `eventTime` is earlier than `now`, `diff` will be negative.

**`os.clock()`**

- `os.clock()` returns a high-precision number of seconds (with decimals) measuring CPU/execution time from an arbitrary starting point.
- Do not use `os.clock()` to get the current time of day or Unix time, the number itself has no meaning on its own.
- Instead, use `os.clock()` for benchmarking: comparing two readings (`endTime - startTime`) to see how fast a piece of code runs.

<pre class="language-slua line-numbers"><code class="language-slua">-- os.clock() for benchmarking
local start = os.clock()

local total = 0
for i = 1, 100000 do
    total += math.sqrt(i)
end

local elapsed = os.clock() - start
print(string.format("Loop took %.4f seconds", elapsed))</code></pre>

We record `os.clock()` before the loop in line 2, and subtract it from a second `os.clock()` call in line 9 after the loop finishes.
- `"%.4f"` formats the floating-point result to 4 decimal places.

### Shifting and Calculating Dates

Because `os.time()` works in seconds and UTC never has Daylight Saving Time shifts, every UTC day is always `86400` seconds (`24 * 60 * 60`). That makes adding or subtracting days straightforward:

<pre class="language-slua line-numbers"><code class="language-slua">-- Shifting dates by a number of days
local function shiftCurrentDate(days: number)
    local now = os.time()
    local shiftedTimestamp = now + (days * 86400)
    local t = os.date("!*t", shiftedTimestamp)
    return {
        year = t.year,
        month = t.month,
        day = t.day,
    }
end

-- Example output assuming current date is 2027-01-01:
local nextWeek = shiftCurrentDate(7)
print("Next week:", nextWeek.year, nextWeek.month, nextWeek.day)       --> Next week: 2027    1    8
local lastMonth = shiftCurrentDate(-30)
print("30 days ago:", lastMonth.year, lastMonth.month, lastMonth.day)  --> 30 days ago: 2026    12    2</code></pre>

In `shiftCurrentDate()` (lines 2–11), we take the current timestamp in line 3, add `days * 86400` seconds in line 4 (or subtract when `days` is negative), and convert the shifted timestamp back into a table with `os.date("!*t", shiftedTimestamp)` in line 5.
- Note that `print()` displays the table fields as plain numbers (`1`, `8`, `2`) without leading zeros; if you want `"2027-01-08"`, you can format them with `string.format()` or use `os.date("!%Y-%m-%d", shiftedTimestamp)`.

We can also shift any specific date directly by modifying a date table and letting `os.time()` normalize the overflow:

<pre class="language-slua line-numbers"><code class="language-slua">-- Shifting a specific date via table normalization
local dateTab = { year = 2027, month = 1, day = 31, hour = 0 }
dateTab.day += 5

local shifted = os.time(dateTab)
print(os.date("!%Y-%m-%d", shifted))  --> 2027-02-05</code></pre>

Even though January has only 31 days and `dateTab.day` becomes `36`, `os.time()` automatically rolls the extra 5 days into February 5.

**Calculating days between two dates**

Because every UTC day in `os.time()` is always `86400` seconds, we can also find the exact number of days between two `"YYYY-MM-DD"` dates by converting both to timestamps at midnight (`hour = 0`), subtracting them, and dividing by `86400`.

<pre class="language-slua line-numbers"><code class="language-slua">-- Days between two dates and days until rezday
local function dateToTimestamp(dateStr)
    local yearStr, monthStr, dayStr = string.match(dateStr, "(%d+)-(%d+)-(%d+)")
    local year, month, day = tonumber(yearStr), tonumber(monthStr), tonumber(dayStr)
    if not year or not month or not day then
        return nil
    end
    return os.time({ year = year, month = month, day = day, hour = 0 })
end

local function daysBetween(date1, date2)
    local t1 = dateToTimestamp(date1)
    local t2 = dateToTimestamp(date2)
    if not t1 or not t2 then
        return nil
    end
    return (t2 - t1) / 86400
end

local function daysUntilRezday(bornDate)
    local _, monthStr, dayStr = string.match(bornDate, "(%d+)-(%d+)-(%d+)")
    local month, day = tonumber(monthStr), tonumber(dayStr)
    if not month or not day then
        return nil
    end
    local now = os.date("!*t")
    local todayStr = string.format("%04d-%02d-%02d", now.year, now.month, now.day)
    local nextRezday = string.format("%04d-%02d-%02d", now.year, month, day)
    local days = daysBetween(todayStr, nextRezday)
    if days and days < 0 then
        nextRezday = string.format("%04d-%02d-%02d", now.year + 1, month, day)
        days = daysBetween(todayStr, nextRezday)
    end
    return days
end

print("Days between:", daysBetween("2026-02-01", "2027-01-01"))  --> Days between: 334

-- Example assuming today is 2027-01-01:
local bornDate = "2021-03-15"  -- e.g. from ll.RequestAgentData(avatarId, DATA_BORN)
local remaining = daysUntilRezday(bornDate)
print(`Days until rezday: {remaining}`)  --> Days until rezday: 73</code></pre>

Let's walk through the three functions:
- `dateToTimestamp()` (lines 2–9) parses a `"YYYY-MM-DD"` string with `string.match()` (line 3), converts the three parts to numbers (line 4), and returns the UTC timestamp at `00:00:00` (`hour = 0` in line 8), or `nil` if the string was invalid.
- `daysBetween()` (lines 11–18) converts both date strings to timestamps and divides the difference by `86400` (line 17).
  - Because both timestamps are at `00:00:00` UTC, the division always produces an exact whole number of days (positive if `date2` is later, `0` if they are the same day, or negative if `date2` is earlier).
- `daysUntilRezday()` (lines 20–35) puts these general helpers to work with a rezday string such as the one returned by `ll.RequestAgentData(..., DATA_BORN)`:
  - In lines 21–25, it extracts only the month and day from `bornDate` (using `_` to ignore the birth year).
  - In lines 26–29, it builds today's date string and this year's rezday date string, then calculates the days between them.
  - In lines 30–33, if `days` is negative, this year's rezday has already passed, so it switches to `now.year + 1` and recalculates.
  - If today is the avatar's rezday, `days` is `0`.

### Second Life Time (SLT) and `ll.*` Date/Time Functions

**Getting Second Life Time (SLT)**

`os.time()` and `os.date("!...")` always work in UTC, which does not change for Daylight Saving Time. Second Life Time (SLT), on the other hand, follows US Pacific Time: **UTC-8** in winter (PST) and **UTC-7** in summer (PDT).

Because the `os` library has no built-in knowledge of SLT or Pacific Daylight Saving rules, we use two `ll.*` functions to measure the current difference between UTC and SLT:
- `ll.GetGMTclock()` returns the seconds elapsed since midnight in **UTC**.
- `ll.GetWallclock()` returns the seconds elapsed since midnight in **SLT** (automatically adjusting for Daylight Saving Time).

<pre class="language-slua line-numbers"><code class="language-slua">-- Getting Second Life Time (SLT)
local function getDateTimeSL()
    local diff = ll.GetGMTclock() - ll.GetWallclock()
    if diff < 0 then
        diff += 86400
    end
    diff = math.round(diff / 3600) * 3600
    local dtTab = os.date("!*t", os.time() - diff)
    dtTab.date = string.format("%02d/%02d/%04d", dtTab.month, dtTab.day, dtTab.year)
    dtTab.time = string.format("%02d:%02d:%02d", dtTab.hour, dtTab.min, dtTab.sec)
    dtTab.date8 = string.format("%04d%02d%02d", dtTab.year, dtTab.month, dtTab.day)
    return dtTab
end

function LLEvents.touch_start(events)
    local sl = getDateTimeSL()
    print(`SL: {sl.date} {sl.time}`)
end</code></pre>

Here is how `getDateTimeSL()` works step by step:
- In line 3, we subtract SLT seconds-since-midnight from UTC seconds-since-midnight to get `diff` (7 hours = `25200` seconds in summer, 8 hours = `28800` seconds in winter).
- In lines 4–6, if `diff` is negative, it means UTC has already crossed midnight into the next day while SLT is still in the previous day (for example, `02:00` UTC vs `18:00` SLT gives `7200 - 64800 = -57600`). Adding `86400` (24 hours) brings us back to the true positive difference (`28800`).
- In line 7, we round `diff` to the nearest whole hour (`3600` seconds). Because `ll.GetGMTclock()` and `ll.GetWallclock()` return floating-point numbers, rounding prevents tiny sub-second differences from nudging `os.time() - diff` across a second boundary.
- In line 8, we subtract `diff` from `os.time()` and pass the result to `os.date("!*t", ...)` to get a full table in SLT.
- In lines 9–11, we attach the same convenience fields (`date`, `time`, `date8`) as in `getDateTimeUTC()`.

You can copy `getDateTimeSL()` into your scripts whenever you need the SL date or time—or use the exact same `os.time() - diff` offset with any `os.date()` format string, such as `os.date("!%Y-%m-%d", os.time() - diff)`.

#### When to use `ll.*` date and time functions

Even with SLua's `os` library available, several `ll.*` functions remain relevant:

**Replaced or improved by `os`:**
- `ll.GetDate()`: Returns the current UTC date as `"YYYY-MM-DD"`. In SLua, `os.date("!%Y-%m-%d")` gives the same result while letting you choose any format or shift to SLT.
- `ll.GetUnixTime()`: Returns the current UTC Unix timestamp as an integer. `os.time()` gives the same timestamp and can also convert date tables back into timestamps.

**Still essential in SLua:**
- `ll.GetWallclock()` and `ll.GetGMTclock()`: Needed to find the current offset between UTC and SLT (including Daylight Saving Time).
- `ll.GetTimestamp()`: Returns the current UTC date and time as an ISO-8601 string with fractional seconds (`"YYYY-MM-DDThh:mm:ss.ffffffZ"`).
  - Since `os.time()` and `os.date()` only work down to whole seconds, `ll.GetTimestamp()` is our best option if we need fractions of a second (its format displays microseconds, though real accuracy is closer to milliseconds).
- `ll.GetTime()`: Measures elapsed simulator script time since the script started or was reset.
  - Note that LSL's `llResetTime()` and `llGetAndResetTime()` were removed in SLua because resetting the script's internal clock is incompatible with `LLTimers`; to measure an interval instead, store `local start = ll.GetTime()` and subtract it later.
- **Not real-world time**: `ll.GetTimeOfDay()` and `ll.GetRegionTimeOfDay()` return seconds into the **in-world Second Life sun/day cycle** (where a full SL day is normally 4 real-world hours), not real-world SLT or UTC clock time.

<pre class="language-slua line-numbers"><code class="language-slua">-- ll.GetTimestamp() for sub-second precision
local ts = ll.GetTimestamp()
print(ts)  --> 2027-01-01T08:28:15.423910Z

local datePart, timePart, fracPart = string.match(ts, "(%d+-%d+-%d+)T(%d+:%d+:%d+)%.(%d+)Z")
print(datePart, timePart, fracPart)  --> 2027-01-01    08:28:15    423910</code></pre>

In line 5, we use `string.match()` (noting `%.` to match a literal dot `.`) to split `ll.GetTimestamp()` into the date, whole-second time, and fractional-second digits.

### Summary

##### Date and time functions (`os` library):

**`os.time([dateTable])`**
- Returns the current UTC Unix timestamp (seconds since January 1, 1970) if called with no arguments, or converts a date table (`year`, `month`, `day`, optional `hour`, `min`, `sec`) into a timestamp. Remember that `hour` defaults to `12` (noon) if omitted, and out-of-range fields are normalized automatically.

**`os.date([format [, time]])`**
- Converts a Unix timestamp (defaults to `os.time()`) into a table (`"!*t"`) or a formatted string (using `strftime` `%` specifiers, defaulting to `"%c"`). Always prefix `format` with `"!"` to guarantee UTC behavior. In `"!*t"` tables, `wday` uses `1` = Sunday; in format strings, `%w` uses `0` = Sunday.

**`os.difftime(t2, t1)`**
- Returns the difference in seconds between two `os.time()` timestamps (`t2 - t1`). We can use `t2 - t1` directly instead.

**`os.clock()`**
- Returns high-precision elapsed CPU/execution time in seconds from an arbitrary baseline. Useful for benchmarking code, not for telling the time of day.

##### String formatting and parsing helpers:

**`string.format(formatString, ...)`**
- Formats separate variables into a string (for example, `string.format("%04d-%02d-%02d", year, month, day)` for zero-padded dates).

**`string.match(str, pattern)`**
- Extracts parts of a date or time string into separate variables using `(...)` captures (for example, `"(%d+)-(%d+)-(%d+)"`). Returns strings (or `nil`), so wrap them in `tonumber()` before passing them to `os.time()` or doing math.

##### Second Life (`ll.*`) date and time functions:

**`ll.GetWallclock()` / `ll.GetGMTclock()`**
- Return seconds since midnight in SLT and UTC respectively. Together, they let us calculate the current SLT offset (including Daylight Saving Time) to shift `os.time()` into Second Life Time.

**`ll.GetTimestamp()`**
- Returns an ISO-8601 UTC string with sub-second precision (`"YYYY-MM-DDThh:mm:ss.ffffffZ"`), useful when whole-second `os` functions are not granular enough.

**`ll.GetDate()` / `ll.GetUnixTime()`**
- LSL equivalents of `os.date("!%Y-%m-%d")` and `os.time()` for UTC.

**`ll.GetTime()`**
- Returns elapsed simulator script seconds since the script started. LSL's `llResetTime()` and `llGetAndResetTime()` were removed in SLua due to `LLTimers`.

**`ll.GetTimeOfDay()` / `ll.GetRegionTimeOfDay()`**
- Track the in-world Second Life sun/day cycle, not real-world clock time.
