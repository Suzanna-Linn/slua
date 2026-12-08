---
layout: default
title: line number storage
slua_beta: true
---

## The Mystery: Why Do Comments Use Memory?

In SLua, adding blank lines or comments shouldn't increase the memory our script uses because comments are ignored by the compiler. However, when a scripter added 300 lines of comments to the top of a script, the memory usage unexpectedly jumped by 5 kilobytes!
To understand why this happens, we have to look at how SLua keeps track of line numbers for error messages.

#### The Basics: Scripts vs. Internal Instructions

When we save a script, it is compiled into VM instructions. These are the internal steps the server actually executes. A single line of our code might be broken down into several of these VM instructions.
When our script hits a runtime error, it tells us exactly what line the error happened on. To do this, SLua must memorize the original source-code line number for every single VM instruction.

This process is calculated and stored independently for each function.
- Function A has its own tables.
- Function B has its own tables.
- The Main Script: Any code, variables, or long strings written outside of a function are treated by the compiler as one big "Main" function.

#### How SLua Stores Line Numbers (The Two Tables)

Because SLua prioritizes speed over memory, it wants to find line numbers instantly. But storing a standard 4-byte integer for every single instruction wastes massive amounts of memory.

To save space, SLua uses a two-table system for every function:
- The Base Lines Table (abslineinfo): This stores a few "Base" line numbers. These use 4 bytes each.
- The Offsets Table (lineinfo): This has an entry for every single VM instruction. It stores a tiny offset number between 0 and 255. This uses only 1 byte per instruction.

#### Long Scripts: What happens in a normal function with over 256 lines?

If we have a large function with 1,000 lines, SLua, to save memory, groups instructions together.  
- It calculates a Group Size. Group sizes are always powers of 2 (1, 2, 4, 8, 16, etc.).  
- If the compiler groups 64 instructions together, it only needs to save one 4-byte Base Line for all 64 instructions. To find the exact line of instruction #3, SLua looks at the group's Base Line and just adds instruction #3's 1-byte offset.

#### The "Worst-Case" Rule: How Group Size is Calculated

Here is the catch: The Group Size must be the exact same for the entire function.  
Because the 1-byte offset can only hold a maximum value of 255, a single Base Line can never stretch across a gap larger than 256 lines of our code. To figure out how big a group can safely be, the compiler looks for the "worst-case scenario."

Here is how it calculates it:
- Instead of scanning by lines of source code, the compiler divides the function's VM instructions into fixed, equal-sized groups (always a power of 2: 1, 2, 4, 8, 16, etc.).
- It tries the largest possible Group Size first and checks every group of instructions.
- For a Group Size to be valid, all instructions inside each group must stay within a 255-line span (from the group's lowest Base Line to its highest line), because the 1-byte offset can only store values from 0 to 255.
- If even one group of instructions stretches across more than 255 lines of source code, the compiler cuts the Group Size in half (e.g., from 16 to 8, or 8 to 4) and checks again, repeating until every group fits.
- If most of our function is tightly packed code, 32 or 64 instructions might easily fit inside 255 lines. But if one sparse section has just a few instructions spread out over 300 lines, the compiler is forced to shrink the Group Size down to 4, 2, or 1 for the entire function.

#### The Edge Case: How the System Breaks

What happens if we have a massive gap in our function where no outer instructions are generated for more than 255 lines? This can be caused by:
- 300 lines of comments or blank lines.
- A massive multi-line string ([[ ... ]]).
- A large inner function (such as a 300-line local function defined inside Main, or nested inside another function).

Why does an inner function act just like 300 lines of comments? Because every function gets its own separate tables! All the code inside that inner function is compiled into the inner function's tables, not the outer function's. From the outer function's point of view, those 300 lines produce only a single instruction to create the inner function, followed by a 300-line gap before the next outer instruction after end.

When the compiler checks its instruction groups on that outer function, it hits two neighboring instructions separated by more than 255 lines (for example, line 10 and line 310). Even with a Group Size of 2, those two instructions cannot share a single Base Line—the offset would overflow past 255!

Following the rule, the compiler's only solution is to shrink the Group Size to its absolute minimum: 1 instruction per group.

The Result: Because the Group Size applies to the whole function, every single VM instruction in that function suddenly gets its own dedicated 4-byte Base Line, plus its 1-byte offset (5 bytes per instruction instead of ~1 byte). (Note: the inner function itself is unaffected and keeps its own normal Group Size—only the outer function pays this penalty!)

#### Best Practices to Save Memory

If the script has less than 256 lines no problem at all.

In longer scripts probably the main code will have a low group size, place as much as possible of this code inside a function and just call it from the main code. The group size will stay the same but will be far fewer instructions wasting memory.

In functions longer than 256 lines that contain nested functions the situation can be the same than in the main scripts, place code of the main function inside another nested function.

#### Example

Sample script using memory as expected:
<pre class="language-slua line-numbers"><code class="language-slua">-- standard HTML/CSS colors
local CSS_COLORS = {
    aliceblue            = vector(0.9412, 0.9725, 1.0000),
    antiquewhite         = vector(0.9804, 0.9216, 0.8431),
    aqua                 = vector(0.0000, 1.0000, 1.0000),
    aquamarine           = vector(0.4980, 1.0000, 0.8314),
    azure                = vector(0.9412, 1.0000, 1.0000),
    beige                = vector(0.9608, 0.9608, 0.8627),
    bisque               = vector(1.0000, 0.8941, 0.7686),
    black                = vector(0.0000, 0.0000, 0.0000),
    blanchedalmond       = vector(1.0000, 0.9216, 0.8039),
    blue                 = vector(0.0000, 0.0000, 1.0000),
    blueviolet           = vector(0.5412, 0.1686, 0.8863),
    brown                = vector(0.6471, 0.1647, 0.1647),
    burlywood            = vector(0.8706, 0.7216, 0.5294),
    cadetblue            = vector(0.3725, 0.6196, 0.6275),
    chartreuse           = vector(0.4980, 1.0000, 0.0000),
    chocolate            = vector(0.8235, 0.4118, 0.1176),
    coral                = vector(1.0000, 0.4980, 0.3137),
    cornflowerblue       = vector(0.3922, 0.5843, 0.9294),
    cornsilk             = vector(1.0000, 0.9725, 0.8627),
    crimson              = vector(0.8627, 0.0784, 0.2353),
    cyan                 = vector(0.0000, 1.0000, 1.0000),
    darkblue             = vector(0.0000, 0.0000, 0.5451),
    darkcyan             = vector(0.0000, 0.5451, 0.5451),
    darkgoldenrod        = vector(0.7216, 0.5255, 0.0431),
    darkgray             = vector(0.6627, 0.6627, 0.6627),
    darkgreen            = vector(0.0000, 0.3922, 0.0000),
    darkgrey             = vector(0.6627, 0.6627, 0.6627),
    darkkhaki            = vector(0.7412, 0.7176, 0.4196),
    darkmagenta          = vector(0.5451, 0.0000, 0.5451),
    darkolivegreen       = vector(0.3333, 0.4196, 0.1843),
    darkorange           = vector(1.0000, 0.5490, 0.0000),
    darkorchid           = vector(0.6000, 0.1961, 0.8000),
    darkred              = vector(0.5451, 0.0000, 0.0000),
    darksalmon           = vector(0.9137, 0.5882, 0.4784),
    darkseagreen         = vector(0.5608, 0.7373, 0.5608),
    darkslateblue        = vector(0.2824, 0.2392, 0.5451),
    darkslategray        = vector(0.1843, 0.3098, 0.3098),
    darkslategrey        = vector(0.1843, 0.3098, 0.3098),
    darkturquoise        = vector(0.0000, 0.8078, 0.8196),
    darkviolet           = vector(0.5804, 0.0000, 0.8275),
    deeppink             = vector(1.0000, 0.0784, 0.5765),
    deepskyblue          = vector(0.0000, 0.7490, 1.0000),
    dimgray              = vector(0.4118, 0.4118, 0.4118),
    dimgrey              = vector(0.4118, 0.4118, 0.4118),
    dodgerblue           = vector(0.1176, 0.5647, 1.0000),
    firebrick            = vector(0.6980, 0.1333, 0.1333),
    floralwhite          = vector(1.0000, 0.9804, 0.9412),
    forestgreen          = vector(0.1333, 0.5451, 0.1333),
    fuchsia              = vector(1.0000, 0.0000, 1.0000),
    gainsboro            = vector(0.8627, 0.8627, 0.8627),
    ghostwhite           = vector(0.9725, 0.9725, 1.0000),
    gold                 = vector(1.0000, 0.8431, 0.0000),
    goldenrod            = vector(0.8549, 0.6471, 0.1255),
    gray                 = vector(0.5020, 0.5020, 0.5020),
    green                = vector(0.0000, 0.5020, 0.0000),
    greenyellow          = vector(0.6784, 1.0000, 0.1843),
    grey                 = vector(0.5020, 0.5020, 0.5020),
    honeydew             = vector(0.9412, 1.0000, 0.9412),
    hotpink              = vector(1.0000, 0.4118, 0.7059),
    indianred            = vector(0.8039, 0.3608, 0.3608),
    indigo               = vector(0.2941, 0.0000, 0.5098),
    ivory                = vector(1.0000, 1.0000, 0.9412),
    khaki                = vector(0.9412, 0.9020, 0.5490),
    lavender             = vector(0.9020, 0.9020, 0.9804),
    lavenderblush        = vector(1.0000, 0.9412, 0.9608),
    lawngreen            = vector(0.4863, 0.9882, 0.0000),
    lemonchiffon         = vector(1.0000, 0.9804, 0.8039),
    lightblue            = vector(0.6784, 0.8471, 0.9020),
    lightcoral           = vector(0.9412, 0.5020, 0.5020),
    lightcyan            = vector(0.8784, 1.0000, 1.0000),
    lightgoldenrodyellow = vector(0.9804, 0.9804, 0.8235),
    lightgray            = vector(0.8275, 0.8275, 0.8275),
    lightgreen           = vector(0.5647, 0.9333, 0.5647),
    lightgrey            = vector(0.8275, 0.8275, 0.8275),
    lightpink            = vector(1.0000, 0.7137, 0.7569),
    lightsalmon          = vector(1.0000, 0.6275, 0.4784),
    lightseagreen        = vector(0.1255, 0.6980, 0.6667),
    lightskyblue         = vector(0.5294, 0.8078, 0.9804),
    lightslategray       = vector(0.4667, 0.5333, 0.6000),
    lightslategrey       = vector(0.4667, 0.5333, 0.6000),
    lightsteelblue       = vector(0.6902, 0.7686, 0.8706),
    lightyellow          = vector(1.0000, 1.0000, 0.8784),
    lime                 = vector(0.0000, 1.0000, 0.0000),
    limegreen            = vector(0.1961, 0.8039, 0.1961),
    linen                = vector(0.9804, 0.9412, 0.9020),
    magenta              = vector(1.0000, 0.0000, 1.0000),
    maroon               = vector(0.5020, 0.0000, 0.0000),
    mediumaquamarine     = vector(0.4000, 0.8039, 0.6667),
    mediumblue           = vector(0.0000, 0.0000, 0.8039),
    mediumorchid         = vector(0.7294, 0.3333, 0.8275),
    mediumpurple         = vector(0.5765, 0.4392, 0.8588),
    mediumseagreen       = vector(0.2353, 0.7020, 0.4431),
    mediumslateblue      = vector(0.4824, 0.4078, 0.9333),
    mediumspringgreen    = vector(0.0000, 0.9804, 0.6039),
    mediumturquoise      = vector(0.2824, 0.8196, 0.8000),
    mediumvioletred      = vector(0.7804, 0.0824, 0.5216),
    midnightblue         = vector(0.0980, 0.0980, 0.4392),
    mintcream            = vector(0.9608, 1.0000, 0.9804),
    mistyrose            = vector(1.0000, 0.8941, 0.8824),
    moccasin             = vector(1.0000, 0.8941, 0.7098),
    navajowhite          = vector(1.0000, 0.8706, 0.6784),
    navy                 = vector(0.0000, 0.0000, 0.5020),
    oldlace              = vector(0.9922, 0.9608, 0.9020),
    olive                = vector(0.5020, 0.5020, 0.0000),
    olivedrab            = vector(0.4196, 0.5569, 0.1373),
    orange               = vector(1.0000, 0.6471, 0.0000),
    orangered            = vector(1.0000, 0.2706, 0.0000),
    orchid               = vector(0.8549, 0.4392, 0.8392),
    palegoldenrod        = vector(0.9333, 0.9098, 0.6667),
    palegreen            = vector(0.5961, 0.9843, 0.5961),
    paleturquoise        = vector(0.6863, 0.9333, 0.9333),
    palevioletred        = vector(0.8588, 0.4392, 0.5765),
    papayawhip           = vector(1.0000, 0.9373, 0.8353),
    peachpuff            = vector(1.0000, 0.8549, 0.7255),
    peru                 = vector(0.8039, 0.5216, 0.2471),
    pink                 = vector(1.0000, 0.7529, 0.7961),
    plum                 = vector(0.8667, 0.6275, 0.8667),
    powderblue           = vector(0.6902, 0.8784, 0.9020),
    purple               = vector(0.5020, 0.0000, 0.5020),
    rebeccapurple        = vector(0.4000, 0.2000, 0.6000),
    red                  = vector(1.0000, 0.0000, 0.0000),
    rosybrown            = vector(0.7373, 0.5608, 0.5608),
    royalblue            = vector(0.2549, 0.4118, 0.8824),
    saddlebrown          = vector(0.5451, 0.2706, 0.0745),
    salmon               = vector(0.9804, 0.5020, 0.4471),
    sandybrown           = vector(0.9569, 0.6431, 0.3765),
    seagreen             = vector(0.1804, 0.5451, 0.3412),
    seashell             = vector(1.0000, 0.9608, 0.9333),
    sienna               = vector(0.6275, 0.3216, 0.1765),
    silver               = vector(0.7529, 0.7529, 0.7529),
    skyblue              = vector(0.5294, 0.8078, 0.9216),
    slateblue            = vector(0.4157, 0.3529, 0.8039),
    slategray            = vector(0.4392, 0.5020, 0.5647),
    slategrey            = vector(0.4392, 0.5020, 0.5647),
    snow                 = vector(1.0000, 0.9804, 0.9804),
    springgreen          = vector(0.0000, 1.0000, 0.4980),
    steelblue            = vector(0.2745, 0.5098, 0.7059),
    tan                  = vector(0.8235, 0.7059, 0.5490),
    teal                 = vector(0.0000, 0.5020, 0.5020),
    thistle              = vector(0.8471, 0.7490, 0.8471),
    tomato               = vector(1.0000, 0.3882, 0.2784),
    turquoise            = vector(0.2510, 0.8784, 0.8157),
    violet               = vector(0.9333, 0.5098, 0.9333),
    wheat                = vector(0.9608, 0.8706, 0.7020),
    white                = vector(1.0000, 1.0000, 1.0000),
    whitesmoke           = vector(0.9608, 0.9608, 0.9608),
    yellow               = vector(1.0000, 1.0000, 0.0000),
    yellowgreen          = vector(0.6039, 0.8039, 0.1961),
}

print(ll.GetFreeMemory())  --> 110371</code></pre>

Same script adding 260 lines of comments and using 5 KB of extra memory:
<pre class="language-slua line-numbers"><code class="language-slua">-- standard HTML/CSS colors
local CSS_COLORS = {
    aliceblue            = vector(0.9412, 0.9725, 1.0000),
    antiquewhite         = vector(0.9804, 0.9216, 0.8431),
    aqua                 = vector(0.0000, 1.0000, 1.0000),
    aquamarine           = vector(0.4980, 1.0000, 0.8314),
    azure                = vector(0.9412, 1.0000, 1.0000),
    beige                = vector(0.9608, 0.9608, 0.8627),
    bisque               = vector(1.0000, 0.8941, 0.7686),
    black                = vector(0.0000, 0.0000, 0.0000),
    blanchedalmond       = vector(1.0000, 0.9216, 0.8039),
    blue                 = vector(0.0000, 0.0000, 1.0000),
    blueviolet           = vector(0.5412, 0.1686, 0.8863),
    brown                = vector(0.6471, 0.1647, 0.1647),
    burlywood            = vector(0.8706, 0.7216, 0.5294),
    cadetblue            = vector(0.3725, 0.6196, 0.6275),
    chartreuse           = vector(0.4980, 1.0000, 0.0000),
    chocolate            = vector(0.8235, 0.4118, 0.1176),
    coral                = vector(1.0000, 0.4980, 0.3137),
    cornflowerblue       = vector(0.3922, 0.5843, 0.9294),
    cornsilk             = vector(1.0000, 0.9725, 0.8627),
    crimson              = vector(0.8627, 0.0784, 0.2353),
    cyan                 = vector(0.0000, 1.0000, 1.0000),
    darkblue             = vector(0.0000, 0.0000, 0.5451),
    darkcyan             = vector(0.0000, 0.5451, 0.5451),
    darkgoldenrod        = vector(0.7216, 0.5255, 0.0431),
    darkgray             = vector(0.6627, 0.6627, 0.6627),
    darkgreen            = vector(0.0000, 0.3922, 0.0000),
    darkgrey             = vector(0.6627, 0.6627, 0.6627),
    darkkhaki            = vector(0.7412, 0.7176, 0.4196),
    darkmagenta          = vector(0.5451, 0.0000, 0.5451),
    darkolivegreen       = vector(0.3333, 0.4196, 0.1843),
    darkorange           = vector(1.0000, 0.5490, 0.0000),
    darkorchid           = vector(0.6000, 0.1961, 0.8000),
    darkred              = vector(0.5451, 0.0000, 0.0000),
    darksalmon           = vector(0.9137, 0.5882, 0.4784),
    darkseagreen         = vector(0.5608, 0.7373, 0.5608),
    darkslateblue        = vector(0.2824, 0.2392, 0.5451),
    darkslategray        = vector(0.1843, 0.3098, 0.3098),
    darkslategrey        = vector(0.1843, 0.3098, 0.3098),
    darkturquoise        = vector(0.0000, 0.8078, 0.8196),
    darkviolet           = vector(0.5804, 0.0000, 0.8275),
    deeppink             = vector(1.0000, 0.0784, 0.5765),
    deepskyblue          = vector(0.0000, 0.7490, 1.0000),
    dimgray              = vector(0.4118, 0.4118, 0.4118),
    dimgrey              = vector(0.4118, 0.4118, 0.4118),
    dodgerblue           = vector(0.1176, 0.5647, 1.0000),
    firebrick            = vector(0.6980, 0.1333, 0.1333),
    floralwhite          = vector(1.0000, 0.9804, 0.9412),
    forestgreen          = vector(0.1333, 0.5451, 0.1333),
    fuchsia              = vector(1.0000, 0.0000, 1.0000),
    gainsboro            = vector(0.8627, 0.8627, 0.8627),
    ghostwhite           = vector(0.9725, 0.9725, 1.0000),
    gold                 = vector(1.0000, 0.8431, 0.0000),
    goldenrod            = vector(0.8549, 0.6471, 0.1255),
    gray                 = vector(0.5020, 0.5020, 0.5020),
    green                = vector(0.0000, 0.5020, 0.0000),
    greenyellow          = vector(0.6784, 1.0000, 0.1843),
    grey                 = vector(0.5020, 0.5020, 0.5020),
    honeydew             = vector(0.9412, 1.0000, 0.9412),
    hotpink              = vector(1.0000, 0.4118, 0.7059),
    indianred            = vector(0.8039, 0.3608, 0.3608),
    indigo               = vector(0.2941, 0.0000, 0.5098),
    ivory                = vector(1.0000, 1.0000, 0.9412),
    khaki                = vector(0.9412, 0.9020, 0.5490),
    lavender             = vector(0.9020, 0.9020, 0.9804),
    lavenderblush        = vector(1.0000, 0.9412, 0.9608),
    lawngreen            = vector(0.4863, 0.9882, 0.0000),
    lemonchiffon         = vector(1.0000, 0.9804, 0.8039),
    lightblue            = vector(0.6784, 0.8471, 0.9020),
    lightcoral           = vector(0.9412, 0.5020, 0.5020),
    lightcyan            = vector(0.8784, 1.0000, 1.0000),
    lightgoldenrodyellow = vector(0.9804, 0.9804, 0.8235),
    lightgray            = vector(0.8275, 0.8275, 0.8275),
    lightgreen           = vector(0.5647, 0.9333, 0.5647),
    lightgrey            = vector(0.8275, 0.8275, 0.8275),
    lightpink            = vector(1.0000, 0.7137, 0.7569),
    lightsalmon          = vector(1.0000, 0.6275, 0.4784),
    lightseagreen        = vector(0.1255, 0.6980, 0.6667),
    lightskyblue         = vector(0.5294, 0.8078, 0.9804),
    lightslategray       = vector(0.4667, 0.5333, 0.6000),
    lightslategrey       = vector(0.4667, 0.5333, 0.6000),
    lightsteelblue       = vector(0.6902, 0.7686, 0.8706),
    lightyellow          = vector(1.0000, 1.0000, 0.8784),
    lime                 = vector(0.0000, 1.0000, 0.0000),
    limegreen            = vector(0.1961, 0.8039, 0.1961),
    linen                = vector(0.9804, 0.9412, 0.9020),
    magenta              = vector(1.0000, 0.0000, 1.0000),
    maroon               = vector(0.5020, 0.0000, 0.0000),
    mediumaquamarine     = vector(0.4000, 0.8039, 0.6667),
    mediumblue           = vector(0.0000, 0.0000, 0.8039),
    mediumorchid         = vector(0.7294, 0.3333, 0.8275),
    mediumpurple         = vector(0.5765, 0.4392, 0.8588),
    mediumseagreen       = vector(0.2353, 0.7020, 0.4431),
    mediumslateblue      = vector(0.4824, 0.4078, 0.9333),
    mediumspringgreen    = vector(0.0000, 0.9804, 0.6039),
    mediumturquoise      = vector(0.2824, 0.8196, 0.8000),
    mediumvioletred      = vector(0.7804, 0.0824, 0.5216),
    midnightblue         = vector(0.0980, 0.0980, 0.4392),
    mintcream            = vector(0.9608, 1.0000, 0.9804),
    mistyrose            = vector(1.0000, 0.8941, 0.8824),
    moccasin             = vector(1.0000, 0.8941, 0.7098),
    navajowhite          = vector(1.0000, 0.8706, 0.6784),
    navy                 = vector(0.0000, 0.0000, 0.5020),
    oldlace              = vector(0.9922, 0.9608, 0.9020),
    olive                = vector(0.5020, 0.5020, 0.0000),
    olivedrab            = vector(0.4196, 0.5569, 0.1373),
    orange               = vector(1.0000, 0.6471, 0.0000),
    orangered            = vector(1.0000, 0.2706, 0.0000),
    orchid               = vector(0.8549, 0.4392, 0.8392),
    palegoldenrod        = vector(0.9333, 0.9098, 0.6667),
    palegreen            = vector(0.5961, 0.9843, 0.5961),
    paleturquoise        = vector(0.6863, 0.9333, 0.9333),
    palevioletred        = vector(0.8588, 0.4392, 0.5765),
    papayawhip           = vector(1.0000, 0.9373, 0.8353),
    peachpuff            = vector(1.0000, 0.8549, 0.7255),
    peru                 = vector(0.8039, 0.5216, 0.2471),
    pink                 = vector(1.0000, 0.7529, 0.7961),
    plum                 = vector(0.8667, 0.6275, 0.8667),
    powderblue           = vector(0.6902, 0.8784, 0.9020),
    purple               = vector(0.5020, 0.0000, 0.5020),
    rebeccapurple        = vector(0.4000, 0.2000, 0.6000),
    red                  = vector(1.0000, 0.0000, 0.0000),
    rosybrown            = vector(0.7373, 0.5608, 0.5608),
    royalblue            = vector(0.2549, 0.4118, 0.8824),
    saddlebrown          = vector(0.5451, 0.2706, 0.0745),
    salmon               = vector(0.9804, 0.5020, 0.4471),
    sandybrown           = vector(0.9569, 0.6431, 0.3765),
    seagreen             = vector(0.1804, 0.5451, 0.3412),
    seashell             = vector(1.0000, 0.9608, 0.9333),
    sienna               = vector(0.6275, 0.3216, 0.1765),
    silver               = vector(0.7529, 0.7529, 0.7529),
    skyblue              = vector(0.5294, 0.8078, 0.9216),
    slateblue            = vector(0.4157, 0.3529, 0.8039),
    slategray            = vector(0.4392, 0.5020, 0.5647),
    slategrey            = vector(0.4392, 0.5020, 0.5647),
    snow                 = vector(1.0000, 0.9804, 0.9804),
    springgreen          = vector(0.0000, 1.0000, 0.4980),
    steelblue            = vector(0.2745, 0.5098, 0.7059),
    tan                  = vector(0.8235, 0.7059, 0.5490),
    teal                 = vector(0.0000, 0.5020, 0.5020),
    thistle              = vector(0.8471, 0.7490, 0.8471),
    tomato               = vector(1.0000, 0.3882, 0.2784),
    turquoise            = vector(0.2510, 0.8784, 0.8157),
    violet               = vector(0.9333, 0.5098, 0.9333),
    wheat                = vector(0.9608, 0.8706, 0.7020),
    white                = vector(1.0000, 1.0000, 1.0000),
    whitesmoke           = vector(0.9608, 0.9608, 0.9608),
    yellow               = vector(1.0000, 1.0000, 0.0000),
    yellowgreen          = vector(0.6039, 0.8039, 0.1961),
}

--[[
===========================================
       A SCRIPTING CHRISTMAS CAROL
       
prompted by Suzanna Linn
written by Gemini AI 4 Hydrogen
based on Charles Dickens' A Christmas Carol
===========================================

Stave I: Malloc’s Ghost

Malloc was offline: to begin with. There is no doubt whatever about that. His
profile had vanished from Second Life Search, his land had long since gone to
auction, and his last login date sat frozen in the dusty archives of Linden Lab
like a tombstone beneath digital moss. Old Malloc was as dead to the Grid as a
deleted prim.

Ebenezer Primm knew he was offline? Of course he did. How could it be otherwise?
Ebenezer and Malloc had been scripting partners for I don’t know how many years.
Ebenezer was his sole inheritor, his sole collaborator, and his sole
friend—though truth be told, Ebenezer hadn’t even been much of that.

Oh! But he was a tight-fisted, bitter hand at the Script Editor, Ebenezer! A
squeezing, wrenching, grasping, gatekeeping old scripter! Hard and sharp as an
unsmoothed low-poly rock, from which no novice had ever struck a generous spark.
He carried his own chill atmosphere around with him; he didn’t lower his
skybox’s temperature one degree at Christmas, and he didn’t warm it either.

In his bleak skybox four thousand meters above a quiet mainland sim, Ebenezer
sat surrounded by floating debug cubes and black terminal windows. Below him,
virtual snow particles drifted over festive cottages where cheerful residents
were rezzing sleighs and exchanging holiday gifts. Up here, all was dark,
silent, and efficient—save for the constant ding of the Scripters Help group
chat.

"Excuse me," typed a humble builder named Bob Cratchit in the chat. "I bought
Mr. Primm’s modifiable vendor script, and I’m trying to add a Christmas
discount. Can anyone tell me what integer q and list z are doing inside the
dataserver event? There aren’t any notes in the script."

Ebenezer scowled at his monitor, his avatar’s brow locked in a permanent sneer,
and hammered out a reply:

"If you cannot decipher a basic strided list unpacked through a bitmask, you
have no business opening the Script Editor. Go read the Wiki before cluttering
chat with beginner nonsense. Humbug!"

He clicked Mute on Bob Cratchit, closed the chat window with a sharp snap, and
went back to packing three separate boolean flags into a single negative integer
just to avoid writing an extra line of readable code.

That night, just as the viewer clock struck midnight SLT, the skybox shuddered.
A pale, flickering hologram materialized beside Ebenezer’s desk, dragging a
colossal chain forged not of iron, but of glowing red script errors: Stack-Heap
Collision, Syntax Error, and endless miles of tangled, uncommented llList2List
calls.

"Jacob Malloc!" gasped Ebenezer, his avatar taking an involuntary step back.

"Look upon the chain I forged in life, Ebenezer!" groaned the phantom, rattling
a heavy link of orphaned listen handles. "I hoarded my knowledge! I wrote
puzzles instead of programs! I mocked every newcomer who dared ask why! And now
I wander the Grid forever, unable to debug a single prim! You still have a
chance to escape my fate. Tonight, you will be visited by Three Spirits!"

With a mournful poof of white particle smoke, Malloc vanished, leaving Ebenezer
staring into the dark skybox.

Stave II: The First of the Three Spirits — LSL Legacy

When the viewer clock chimed One, a soft, warm light washed over the skybox.
Hovering before Ebenezer was a small, modest sprite—quaint and slightly blocky
around the edges, glowing with a gentle amber light bounded neatly inside
sixteen tiny kilobytes. It smelled faintly of Linden trees and old Welcome
Areas.

"Who and what are you?" asked Ebenezer.

"I am the Ghost of Scripting Past," said the spirit in a clear, unhurried voice.
"I am LSL Legacy. Come—take my hand."

Before Ebenezer could protest, his skybox dissolved, and they stood together in
a sunlit, nostalgic sandbox filled with cheerful wooden prims and eager, clumsy
avatars wearing default hair. Ebenezer’s breath caught in his throat.

There, sitting cross-legged on a plywood box, was a young version of himself—an
awkward newbie with mismatched shoes and wide, curious eyes, peering eagerly
into a fresh LSL script window.

"Look at the code," whispered LSL Legacy.

Ebenezer leaned closer. The memory back then had been tiny—a strict sixteen
kilobytes where every byte mattered—and yet, the young Ebenezer had written his
code with painstaking tenderness. Every variable had a clear, honest name:
ownerKey, doorOpenAngle, welcomeMessage. Above every event sat neat green lines
of commentary:

// Listen only to the owner on channel 1 so we don't lag the region!
// Remember to close the listener after 30 seconds if unused.

A passing builder walked up to the young Ebenezer, squinting at a floating sign.
"Hey, I’m brand new—how did you make that sign rotate without spinning off into
the neighbor’s parcel?"

The young Ebenezer beamed, clicked Share, and spent ten happy minutes walking
the stranger through llTargetOmega, explaining every parameter with patience and
warmth.

Old Ebenezer looked away, his virtual hands trembling. "I… I had forgotten how
happy it felt to be understood. Back when sixteen kilobytes was all I had, I
still made room for kindness."

"Remember it well," murmured LSL Legacy, fading gently into amber dust.

Stave III: The Second of the Three Spirits — LSL (Mono)

The clock struck Two, and the skybox erupted in a blinding flash of emerald
light. A booming roar echoed across the sim—the sound of a virtual machine
humming at two hundred times the speed of the old world.

Seated upon a towering throne of compiled bytecode and sixty-four glittering
kilobytes of raw memory was a colossal, restless Spirit draped in shimmering
robes of green console text.

"I am the Ghost of Scripting Present!" thundered the Spirit. "I am LSL Mono!
Look upon the vast room and speed I gave you, Ebenezer Primm—and see what you
have done with my gifts!"

The Spirit swept his arm, and the walls fell away, revealing the bustling Grid
on Christmas Eve. They came to rest inside a cramped, cozy workshop where Bob
Cratchit sat hunched over his keyboard, rubbing his tired eyes. Beside him sat a
young apprentice builder, hoping to learn how Second Life worlds were brought to
life.

On Bob’s screen sat Ebenezer’s latest vendor script.

It was a monstrous wall of impenetrable text. There wasn’t a single comment from
top to bottom. Variables were reduced to cryptic single letters—a, b, i, q, z.
Functions called other functions in dizzying, undocumented loops, passing
crammed lists of magic numbers that meant nothing to anyone save the man who
wrote them.

"I tried asking Mr. Primm in an IM," Bob sighed softly, shaking his head. "I
only asked which number controlled the holiday sale price. He told me if I
couldn’t read his code, I shouldn’t be building at all. I suppose… I’m just not
clever enough."

"No, Bob!" cried Ebenezer, though Bob could not hear him. "It isn’t you! I wrote
it to be clever, not clear!"

The Spirit turned his stern gaze upon Ebenezer and waved a hand again. Suddenly,
the air filled with echoes of Ebenezer’s own chat logs from the past year—dozens
of earnest beginners asking how timers worked, why lists started at zero, or how
to fix a broken rotation, and Ebenezer’s cold voice snapping back at every
single one: "Beginner trash." "Learn to read." "Not my problem."

Ebenezer buried his face in his hands. "Sixty-four kilobytes of space," he
whispered miserably, "and I couldn’t spare a single byte for a helpful comment,
or a single kind word for someone trying to learn."

Stave IV: The Last of the Spirits — SLua

When Three o’clock arrived, there was no blinding flash and no booming voice.
Instead, a tall, silent phantom glided smoothly out of the darkness. It wore a
sleek, minimalist cloak of deep midnight blue, devoid of all clutter and excess.
Along its hem shimmered clean, unfamiliar runes—curly table brackets {} and twin
quiet dashes -- that gleamed like silver needles.

Ebenezer shivered before its silent dignity. "You are the Ghost of Scripting Yet
to Come," he said softly. "You are SLua."

The Spirit spoke no word. It merely extended one sleek, gloved hand, and the
world shifted into the future.

They stood in a vibrant, modern creator’s hub. Scripts ran smoother and lighter
than Ebenezer had ever dreamed possible; regions hummed effortlessly with native
tables, clean coroutines, and graceful modern code. Ebenezer eagerly searched
the People directory for his own name, hoping to see his great monuments still
standing.

Nothing. Only an old, forgotten note from a museum group: Ebenezer Primm left
Second Life years ago.

The silent Spirit pointed toward a bright workshop where two young developers
were unpacking an old, dusty archive of vintage builds—Ebenezer’s prized
creations, the very work he had spent years hoarding and bragging about.

One of the scripters opened Ebenezer’s master SLua script in a sleek modern
editor and groaned aloud.

"Look at this nightmare," she said, scrolling down line after line of cryptic,
uncommented gibberish. "Single-letter variables, undocumented bitmasks, zero
comments anywhere. What does q even store?"

"Don’t waste your evening," replied her partner, shaking his head. "That’s one
of old Primm’s scripts. Nobody on the Grid can read his stuff, and he drove away
anyone who ever asked him how it worked. It’ll take three days to untangle this
mess, and five minutes to rewrite it cleanly."

Ebenezer gasped and lunged forward. "No! Wait! That took me months! Look
closer—you’ll see how clever the bit-shifting is!"

His virtual hand passed straight through the desk.

With a casual click, the young scripter selected every single one of Ebenezer’s
scripts, pressed Delete, and smiled as they disappeared into the Trash.

Then, she opened a blank SLua script. In moments, using clean tables,
descriptive variable names, and thoughtful -- comments explaining every step so
the next creator could follow along with ease, she rebuilt the entire
system—faster, cleaner, and built to last.

Ebenezer fell to his knees before the silent Spirit, weeping. "Will nothing of
my work survive? Will not a single person remember me with gratitude?"

SLua did not speak. It simply pointed a steady finger toward the corner of the
screen, where a small Trash icon blinked softly—awaiting a final Empty Trash.

"Spirit, hear me!" cried Ebenezer, clutching at the midnight-blue hem. "I am not
the scripter I was! Let me go back! I will comment every function! I will write
so clearly that a child on Orientation Island could follow my logic! I will
never mock a beginner again—I will teach everyone who asks!"

Stave V: The End of It

He awoke with a start, gripping the edges of his keyboard, blinking at the
bright morning sunlight streaming through his skybox window.

The viewer clock read 08:00 SLT—Christmas Morning!

Ebenezer laughed—a bright, genuine laugh he hadn’t heard from himself in years!
"They haven’t deleted them yet! I’m still logged in! I still have time!"

He leaped into action. First, he opened his flagship vendor script. He swept
away the cryptic single letters, giving every variable a crystal-clear name. At
the top, and beside every single function, he wrote warm, thorough,
plain-English comments explaining not only what the code did, but why it worked
that way. He even spent an hour carefully studying the new SLua guides, writing
a neat, well-documented SLua companion version for the future.

Then, he did something he hadn’t done in a decade: he unmuted Bob Cratchit,
clicked IM, and sent over the freshly commented, full-permission script—along
with a humble, heartfelt apology.

Five minutes later, Ebenezer rezzed down at the public holiday sandbox, right in
the middle of the swirling Christmas snow. He opened the Scripters Help group
chat, which had just fallen silent after a timid newcomer asked how llListen
worked.

"Come on down to the sandbox, friend!" Ebenezer typed cheerfully. "And bring
anyone else who has a question! There are no silly questions here—let’s open up
a script together, and I’ll walk you through every single line."

Ebenezer Primm was better than his word. He did it all, and infinitely more.
Whether in classic LSL or bright new SLua, his scripts became famous across the
Grid—not for how clever or cryptic they were, but for how welcoming, clear, and
generously documented every line was. Beginners flocked to his sandbox
workshops, builders blessed his name, and whenever a seasoned scripter felt
tempted to snap at a novice in group chat, someone would gently remind them of
old Ebenezer’s Christmas lesson.

And so, as Bob Cratchit’s young apprentice beamed over his very first working,
fully commented script—God bless us, every prim!
]]

print(ll.GetFreeMemory())  --> 105007</code></pre>
