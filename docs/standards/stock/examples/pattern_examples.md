# Pattern examples

Pattern definitions for the [pattern registry](../README.md#2-formula-registry). Every formula is executed in a [Pattern Context](../README.md#pattern-context), once for every candle, and returns `true` if the pattern is found at the current candle.

> [!NOTE]
> The examples use `stock-1.3` (and `core-1.3`), so they need no checks of the first candles:
> - the previous candles are read with [`LAG(CANDLES, offset)`](../functions/LAG.md), which is `null` before the first candle;
> - a key of `null` is `null` (`$prev.close`), and a comparison with `null` is `false` (see [Missing values](../../core/README.md#missing-values)), so a pattern is `false` until there are enough candles.
>
> `IS_BULLISH(null)` is an `ARGUMENT_ERROR`, so a previous candle is checked with a comparison (`$prev.close < $prev.open`), and `IS_BULLISH` is used only for the current candle.

## Example 1: Bullish engulfing pattern

**Identifier**: `ENGULFING`

**Parameters**: none

**Result**: `true` if the current candle is bullish and its body covers the body of the previous, bearish candle.

#### Formula:

- Simplified formula:

   ```php
   $prev = LAG(CANDLES)
   $curr = CANDLES[I]

   $bearishPrev = $prev.close < $prev.open
   $covers = $curr.open <= $prev.close && $curr.close >= $prev.open

   $bearishPrev && IS_BULLISH($curr) && $covers
   ```

- Decorated formula:

   ```
   <#    FormuLang Stock    ##
   ---------------------------
   Bullish engulfing
   ---------------------------
   Description:
   A bullish candle whose
   body covers the body of
   the previous, bearish
   candle.
   ------------------------ #>

   <@ {
      id: "ENGULFING",
      name: "Bullish engulfing",
      description: "A bullish candle that covers the body of the previous, bearish candle.",
      context: "Stock.Pattern"
   } @>

   $prev = LAG(CANDLES)
   $curr = CANDLES[I]

   $bearishPrev = $prev.close < $prev.open
   $covers = $curr.open <= $prev.close && $curr.close >= $prev.open

   $bearishPrev && IS_BULLISH($curr) && $covers
   ```

#### Result:

`LOAD_PATTERN("ENGULFING")` with 4 candles (`open` → `close`): `10 → 12`, `12 → 11`, `10.5 → 13`, `13 → 14`:

```js
[false, false, true, false]
```

The third candle (`10.5 → 13`) is bullish and covers the bearish second candle (`12 → 11`). On the first candle `$prev.close` is `null`, so `$bearishPrev` is `false`.

#### Usage:

See the strategy [Pattern confirmed by a trend](strategy_examples.md#example-3-pattern-confirmed-by-a-trend).

## Example 2: Doji

**Identifier**: `DOJI`

**Parameters**: `max_body` = `0.1`

**Result**: `true` if the body of the current candle is at most `max_body` of its range (`high - low`).

#### Formula:

- Simplified formula:

   ```php
   $c = CANDLES[I]
   $body = ABS($c.close - $c.open)
   $range = $c.high - $c.low

   $range > 0 && $body <= PARAMETERS.max_body * $range
   ```

- Decorated formula:

   ```
   <#    FormuLang Stock    ##
   ---------------------------
   Doji
   ---------------------------
   Description:
   A candle that opens and
   closes at almost the same
   price: indecision.
   ---------------------------
   Parameters:
   - max_body - the largest
      body, as a share of
      the range of the candle
   ------------------------ #>

   <@ {
      id: "DOJI",
      name: "Doji",
      description: "The body is at most `max_body` of the range of the candle.",
      context: "Stock.Pattern",
      parameters: {
         max_body: { type: "Number", default: 0.1, min: 0, max: 1, name: "Max body" }
      }
   } @>

   $c = CANDLES[I]
   $body = ABS($c.close - $c.open)
   $range = $c.high - $c.low

   $range > 0 && $body <= PARAMETERS.max_body * $range
   ```

#### Result:

`LOAD_PATTERN("DOJI")` with 3 candles (`open`, `high`, `low`, `close`): `10, 12, 9, 10.1`, `10, 12, 9, 11.5`, `10, 10, 10, 10`:

```js
[true, false, false]
```

| Candle | `$body` | `$range` | Result |
| :----: | :-----: | :------: | :----- |
| 1 | `0.1` | `3` | `true` (`0.1 <= 0.3`) |
| 2 | `1.5` | `3` | `false` |
| 3 | `0` | `0` | `false` (a candle without a range is not a doji) |

## Example 3: Hammer

**Identifier**: `HAMMER`

**Parameters**: `shadow_ratio` = `2`

**Result**: `true` if the lower shadow of the current candle is at least `shadow_ratio` times its body, and the upper shadow is not longer than the body.

#### Formula:

- Simplified formula:

   ```php
   $c = CANDLES[I]
   $body = ABS($c.close - $c.open)
   $lowerShadow = MIN($c.open, $c.close) - $c.low
   $upperShadow = $c.high - MAX($c.open, $c.close)

   $body > 0 && $lowerShadow >= PARAMETERS.shadow_ratio * $body && $upperShadow <= $body
   ```

- Decorated formula:

   ```
   <#    FormuLang Stock    ##
   ---------------------------
   Hammer
   ---------------------------
   Description:
   A small body at the top
   of the candle, with a long
   lower shadow: the price
   fell, but buyers pushed
   it back up.
   ---------------------------
   Parameters:
   - shadow_ratio - the
      shortest lower shadow,
      in bodies
   ------------------------ #>

   <@ {
      id: "HAMMER",
      name: "Hammer",
      description: "A lower shadow of at least `shadow_ratio` bodies and a short upper shadow.",
      context: "Stock.Pattern",
      parameters: {
         shadow_ratio: { type: "Number", default: 2, min: 1, max: 10, name: "Shadow ratio" }
      }
   } @>

   $c = CANDLES[I]
   $body = ABS($c.close - $c.open)
   $lowerShadow = MIN($c.open, $c.close) - $c.low
   $upperShadow = $c.high - MAX($c.open, $c.close)

   $body > 0 && $lowerShadow >= PARAMETERS.shadow_ratio * $body && $upperShadow <= $body
   ```

#### Result:

`LOAD_PATTERN("HAMMER")` with 2 candles (`open`, `high`, `low`, `close`): `10, 10.6, 7, 10.5`, `10, 13, 9.5, 10.5`:

```js
[true, false]
```

| Candle | `$body` | `$lowerShadow` | `$upperShadow` | Result |
| :----: | :-----: | :------------: | :------------: | :----- |
| 1 | `0.5` | `3` | `0.1` | `true` |
| 2 | `0.5` | `0.5` | `2.5` | `false` |

#### Usage:

The pattern checks only the shape of the candle. A hammer is a buy signal after a fall, so the strategy checks the trend:

```php
$hammer = LOAD_PATTERN("HAMMER")
$sma = LOAD_INDICATOR("SMA", { period: 20 })

IF($hammer[I] && CLOSE[I] < $sma[I], BUY, NEUTRAL)
```

## Example 4: Inside bar

**Identifier**: `INSIDE_BAR`

**Parameters**: none

**Result**: `true` if the whole range of the current candle is inside the range of the previous candle.

#### Formula:

- Simplified formula:

   ```php
   $prev = LAG(CANDLES)
   $curr = CANDLES[I]

   $curr.high < $prev.high && $curr.low > $prev.low
   ```

- Decorated formula:

   ```
   <#    FormuLang Stock    ##
   ---------------------------
   Inside bar
   ---------------------------
   Description:
   The high and the low of
   the candle are inside the
   range of the previous
   candle: a pause before
   the next move.
   ------------------------ #>

   <@ {
      id: "INSIDE_BAR",
      name: "Inside bar",
      description: "The range of the candle is inside the range of the previous candle.",
      context: "Stock.Pattern"
   } @>

   $prev = LAG(CANDLES)
   $curr = CANDLES[I]

   $curr.high < $prev.high && $curr.low > $prev.low
   ```

#### Result:

`LOAD_PATTERN("INSIDE_BAR")` with 3 candles (`high`, `low`): `12, 8`, `11, 9`, `13, 9.5`:

```js
[false, true, false]
```

## Example 5: Three white soldiers

**Identifier**: `THREE_WHITE_SOLDIERS`

**Parameters**: none

**Result**: `true` if the current candle and the two candles before it are bullish, and every one closes higher than the previous one.

#### Formula:

- Simplified formula:

   ```php
   $c1 = LAG(CANDLES, 2)
   $c2 = LAG(CANDLES)
   $c3 = CANDLES[I]

   $bullish = $c1.close > $c1.open && $c2.close > $c2.open && $c3.close > $c3.open
   $higher = $c2.close > $c1.close && $c3.close > $c2.close

   $bullish && $higher
   ```

- Decorated formula:

   ```
   <#    FormuLang Stock    ##
   ---------------------------
   Three white soldiers
   ---------------------------
   Description:
   Three bullish candles in
   a row, every one closing
   higher than the previous
   one.
   ------------------------ #>

   <@ {
      id: "THREE_WHITE_SOLDIERS",
      name: "Three white soldiers",
      description: "Three bullish candles, every one closing higher than the previous one.",
      context: "Stock.Pattern"
   } @>

   $c1 = LAG(CANDLES, 2)
   $c2 = LAG(CANDLES)
   $c3 = CANDLES[I]

   $bullish = $c1.close > $c1.open && $c2.close > $c2.open && $c3.close > $c3.open
   $higher = $c2.close > $c1.close && $c3.close > $c2.close

   $bullish && $higher
   ```

#### Result:

`LOAD_PATTERN("THREE_WHITE_SOLDIERS")` with 4 candles (`open` → `close`): `10 → 11`, `10.8 → 12`, `11.5 → 13`, `13 → 12.5`:

```js
[false, false, true, false]
```

On the first two candles `$c1` is `null`, so the pattern is `false`. The fourth candle is bearish.

## Example 6: Breakout

**Identifier**: `BREAKOUT`

**Parameters**: `period` = `20`

**Result**: `true` if the current candle closes above the highest high of the `period` candles before it.

#### Formula:

- Simplified formula:

   ```php
   # The highest high of the `period` candles before the current one (offset 1)
   $resistance = HIGHEST(HIGH, PARAMETERS.period, 1)

   CLOSE[I] > $resistance
   ```

- Decorated formula:

   ```
   <#    FormuLang Stock    ##
   ---------------------------
   Breakout
   ---------------------------
   Description:
   The candle closes above
   the highest high of the
   previous `period` candles.
   ---------------------------
   Parameters:
   - period - number of
      previous candles
   ------------------------ #>

   <@ {
      id: "BREAKOUT",
      name: "Breakout",
      description: "Close above the highest high of the previous `period` candles.",
      context: "Stock.Pattern",
      parameters: {
         period: { type: "Number", default: 20, integer: true, min: 1, max: 500, name: "Period" }
      }
   } @>

   # The highest high of the `period` candles before the current one (offset 1)
   $resistance = HIGHEST(HIGH, PARAMETERS.period, 1)

   CLOSE[I] > $resistance
   ```

[`HIGHEST`](../functions/HIGHEST.md) with the offset `1` leaves out the current candle, whose high is never below its close. Until there are `period` previous candles, `$resistance` is `null` and the pattern is `false`.

#### Result:

`LOAD_PATTERN("BREAKOUT", { period: 3 })` with `HIGH` = `[5, 7, 6, 9, 10]` and `CLOSE` = `[4, 6, 5, 8, 8.5]`:

```js
[false, false, false, true, false]
```

| `I` | `$resistance` | `CLOSE[I]` | Result |
| :-: | :-----------: | :--------: | :----- |
| 0 - 2 | `null` | | `false` |
| 3 | `7` (highs `5, 7, 6`) | `8` | `true` |
| 4 | `9` (highs `7, 6, 9`) | `8.5` | `false` |

## Reference

- [Stock standard](../README.md)
- [`LOAD_PATTERN`](../functions/LOAD_PATTERN.md)
- [`LAG`](../functions/LAG.md), [`HIGHEST`](../functions/HIGHEST.md)
- [`IS_BULLISH`](../functions/IS_BULLISH.md), [`IS_BEARISH`](../functions/IS_BEARISH.md)
- [Missing values](../../core/README.md#missing-values)
- [Strategy examples](strategy_examples.md)
