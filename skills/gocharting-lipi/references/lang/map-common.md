# Language map: read this first

The language map gives, for each construct of another chart-script language, the Lipi construct to use and what differs. Read this file, then only the file of the language the source code is written in. If the source language is not in the table, convert from the Lipi reference alone.

| Source language | Read | Documentation checked |
|---|---|---|
| MQL4 | `map-mql4.md` | MQL4 Reference, docs.mql4.com (no build number stated) |
| MQL5 | `map-mql5.md` | MQL5 Reference, www.mql5.com (no build number stated) |
| NinjaScript | `map-ninjascript.md` | NinjaTrader 8 Help Guide, release 8.1.8 |
| Pine Script | `map-pine.md` | Pine Script v6 reference and user manual |
| thinkScript | `map-thinkscript.md` | thinkScript Reference, thinkorswim Learning Center 3.11.0 |

The Lipi side was checked against reference 2.7, compiler build df7b3b14; map release 2026-11-01. The map gives similar expressions, not equivalents: apply every note. A name that is in a map file but not in `index.md` does not exist in Lipi; `index.md` wins.

## Relations

- **Exact**: Exact.
- **Caveat**: Equivalent, with a caveat.
- **Differs**: Looks alike, behaves differently.
- **Composite**: Built from several Lipi constructs.
- **Not in Lipi**: No Lipi equivalent.

## How Lipi differs from every source language

- A script reads at most 500 bars back: `close[500]` works, `close[501]` stops the script when it runs. (How far back a script can read)
- A built-in history function keeps its own history per call and moves it only on bars where that call runs. Call it on every bar, outside `if` and `?:`, and use the result inside. (History functions on every bar)
- An indicator reruns on every tick of the forming bar by default. `static` keeps a value from bar to bar; `intra` keeps it across the reruns of one forming bar. (Recalculate on every update)
- A script reads only the chart's own symbol and timeframe. There is no call for another symbol or timeframe. (Data from another symbol or timeframe)
- A colour's alpha is an opacity from 0 (invisible) to 1 (solid), not a transparency from 0 to 100. (Colour with transparency)
- Dividing two integers gives a float: `7 / 2` is 3.5. (Arithmetic operators)

## Corrections most often needed

- A transparency from 0 to 100 is not Lipi. Use an opacity from 0 to 1: opacity = 1 - transparency / 100. (Colour with transparency)
- A history function called only inside a condition is computed over its own calls, not over bars. Call it on every bar and use the result inside the condition. (History functions on every bar)
- A lookback over 500 bars compiles but stops the script when it runs. Keep every length and offset at 500 or less. (How far back a script can read)
- There is no columns plot style. The nearest is `plotStyle.bar`. (Plot styles)
- Text alignment takes the strings behind the `text.align_*` constants: `"left"`, `"center"`, `"right"`, `"top"`, `"bottom"`. Any other value stops the script. (Text alignment and size)
- A request for another symbol or timeframe does not compile. Build the script on the chart's own data, or leave that part out. (Data from another symbol or timeframe)
- Integer division does not truncate: `int a = 4 / 2` is a compile error. Use `int()`, which truncates toward zero, where the source language truncated; `math.floor` rounds negative values down. (Arithmetic operators)
- `ta.supertrend` takes the multiplier first, then the ATR length, and returns the line and the direction. (Supertrend)

## What Lipi does not have

List each of these the source uses under the converter's not-converted heading, unless the reason names a replacement you used.

- Key-value collection: Lipi has no key-value collection type; use two arrays kept in step, or a user type.
- Two-dimensional collection: Lipi has no matrix type; use an array with computed indexes.
- Reuse code from another file: A Lipi script is one file; copy the functions you need into it.
- Stop with an error: Lipi has no function that raises a runtime error; guard the calculation and skip it instead.
- Data from another symbol or timeframe: Lipi reads only the chart's own symbol and timeframe.
