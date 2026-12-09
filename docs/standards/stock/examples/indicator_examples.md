# Indicator examples

Indicator definitions for the [indicator registry](../README.md#2-formula-registry). Every formula is executed in an [Indicator Context](../README.md#indicator-context), once for every candle.

The examples assume `@array_indexing` = `0` in the environment: they compare `I` with fixed numbers (e.g. `I < $period - 1`). With another value, these numbers move by `@array_indexing`.

> [!NOTE]
> [`IF`](../../core/functions/IF.md) computes both branches, but discards the branch that is not selected, even if it is an **Error**. The examples use it to skip calculations on `null` values. Expressions that may result in an **Error** are never stored in a variable, because a variable cannot hold an **Error** (see [`SET`](../../core/procedures/SET.md)).

## Example 1: Simple Moving Average (SMA)

**Identifier**: `SMA`

**Parameters**: `period` = `20`

**Result**: **Number**, or `null` until `period` values of `SOURCE` are available.

#### Formula:

- Simplified formula:

   ```php
   $period = PARAMETERS.period
   $skip = I < $period - 1

   IF($skip, null, AVG(RANGE(SOURCE, MAX(I - $period + 1, 0), I)))
   ```

- Decorated formula:

   ```
   <#    FormuLang Stock    ##
   ---------------------------
   Simple Moving Average (SMA)
   ---------------------------
   Description:
   Average of the last
   `period` values (close by
   default). Empty until
   there are enough candles.
   ---------------------------
   Parameters:
   - period - number of
      candles in the window
   ------------------------ #>

   <@ {
      id: "SMA",
      name: "Simple Moving Average",
      description: "Arithmetic average of the last `period` values.",
      context: "Stock.Indicator",
      parameters: {
         period: { type: "Number", default: 20, integer: true, min: 1, max: 2000, name: "Period" }
      }
   } @>

   $period = PARAMETERS.period
   $skip = I < $period - 1

   IF($skip, null, AVG(RANGE(SOURCE, MAX(I - $period + 1, 0), I)))
   ```

#### Result:

`LOAD_INDICATOR("SMA", { period: 3 })` with `CLOSE` = `[1, 2, 3, 4, 5]`:

```js
[null, null, 2, 3, 4]
```

## Example 2: Exponential Moving Average (EMA)

**Identifier**: `EMA`

**Parameters**: `period` = `20`

**Result**: **Number**, or `null` until `period` values of `SOURCE` are available.

The first value is the SMA of the first `period` values. Every next value uses the previous one, available as `PREV`.

#### Formula:

- Simplified formula:

   ```php
   $period = PARAMETERS.period
   $k = 2 / ($period + 1)
   $value = SOURCE[I]
   $seed = WINDOW(SOURCE, $period, (w) => IF(ANY(w, ISNULL), null, AVG(w)))

   IF(ISNULL($value), null,
      IF(ISNULL(PREV), $seed, PREV + $k * ($value - PREV)))
   ```

- Decorated formula:

   ```
   <#      FormuLang Stock       ##
   --------------------------------
   Exponential Moving Average (EMA)
   --------------------------------
   Description:
      SMA-based indicator that 
      tracks price trends while 
      giving more weight to recent 
      prices than older ones.
   --------------------------------
   Parameters:
      - period - number of candles
         in the window
   ----------------------------- #>

   <@{
      id: "EMA",
      name: "Exponential Moving Average",
      description: "Exponential average: seeded with an SMA, then PREV + k·(x − PREV).",
      context: "Stock.Indicator",
      parameters: {
         period: { type: "Number", default: 20, integer: true, min: 1, max: 2000, name: "Period" }
      }
   }@>

   $period = PARAMETERS.period
   $k = 2 / ($period + 1)
   $value = SOURCE[I]
   $seed = WINDOW(SOURCE, $period, (w) => IF(ANY(w, ISNULL), null, AVG(w)))

   IF(ISNULL($value), null,
      IF(ISNULL(PREV), $seed, PREV + $k * ($value - PREV)))
   ```


#### Result:

`LOAD_INDICATOR("EMA", { period: 3 })` with `CLOSE` = `[1, 2, 3, 4, 5]` (`$k` = `0.5`):

```js
[null, null, 2, 3, 4]
```

| `I` | `SOURCE[I]` | `PREV` | Result |
| :-: | :---------: | :----: | :----- |
| 0 | 1 | `null` | `null` (window `[1]` is not complete) |
| 1 | 2 | `null` | `null` (window `[1, 2]` is not complete) |
| 2 | 3 | `null` | `2` (SMA of `[1, 2, 3]`) |
| 3 | 4 | `2` | `0.5 * 4 + 0.5 * 2` = `3` |
| 4 | 5 | `3` | `0.5 * 5 + 0.5 * 3` = `4` |

## Example 3: MACD

MACD has three series. The MACD line is the difference of two `EMA`s. Its signal line is an EMA of the MACD line, computed in the formula itself: the first value is the average of the first `signal` values of the line, and every next value uses the previous one, `PREV.signal`.

**Identifier**: `MACD`

**Parameters**: `fast` = `12`, `slow` = `26`, `signal` = `9`

**Result**: **Object** `{ macd, signal, histogram }`, or `null` until the signal line has a value.

#### Formula:

- Simplified formula:

   ```php
   $fast = LOAD_INDICATOR("EMA", { period: PARAMETERS.fast })
   $slow = LOAD_INDICATOR("EMA", { period: PARAMETERS.slow })
   $length = PARAMETERS.signal
   $skip = I < PARAMETERS.slow - 1 + $length - 1

   $line = IF(ISNULL($fast[I]) || ISNULL($slow[I]), null, $fast[I] - $slow[I])

   # Signal: seeded with the average of the first `signal` line values, then EMA through PREV.signal.
   $signal = IF($skip, null,
      IF(ISNULL(PREV),
         AVG(MAP(SEQ($length, 1, I - $length + 1), (k) => $fast[k] - $slow[k])),
         PREV.signal + 2 / ($length + 1) * ($line - PREV.signal)))

   IF($skip, null, { macd: $line, signal: $signal, histogram: $line - $signal })
   ```

- Decorated formula:

   ```
   <#    FormuLang Stock    ##
   ---------------------------
   Moving Average Convergence
   / Divergence (MACD)
   ---------------------------
   Description:
      Technical-analysis 
      indicator that measures 
      trend direction and 
      momentum using 
      exponential moving 
      averages. 
   ---------------------------
   Parameters:
   - fast - fast EMA period
   - slow - slow EMA period
   - signal - signal line
      EMA period
   ---------------------------
   Outputs:
   - macd - MACD line
   - signal - signal line
   - histogram - difference
      of the two lines
   ------------------------ #>

   <@ {
   id: "MACD",
   name: "MACD",
   description: "Line = EMA(fast) − EMA(slow), signal = EMA(line), histogram = the difference.",
   context: "Stock.Indicator",
   parameters: {
      fast: { type: "Number", default: 12, integer: true, min: 1, max: 500, name: "Fast" },
      slow: { type: "Number", default: 26, integer: true, min: 2, max: 1000, name: "Slow" },
      signal: { type: "Number", default: 9, integer: true, min: 1, max: 500, name: "Signal" }
   },
   stock: {
      outputs: {
         macd: { name: "MACD line" },
         signal: { name: "Signal line" },
         histogram: { name: "Histogram" }
      }
   }
   } @>

   $fast = LOAD_INDICATOR("EMA", { period: PARAMETERS.fast })
   $slow = LOAD_INDICATOR("EMA", { period: PARAMETERS.slow })

   $length = PARAMETERS.signal
   $skip = I < PARAMETERS.slow - 1 + $length - 1

   $line = IF(ISNULL($fast[I]) || ISNULL($slow[I]), null, $fast[I] - $slow[I])

   # Signal: seeded with the average of the first `signal` line values, then EMA through PREV.signal.
   $signal = IF($skip, null,
      IF(ISNULL(PREV),
         AVG(MAP(SEQ($length, 1, I - $length + 1), (k) => $fast[k] - $slow[k])),
         PREV.signal + 2 / ($length + 1) * ($line - PREV.signal)))

   IF($skip, null, { macd: $line, signal: $signal, histogram: $line - $signal })
   ```

#### Usage:

```php
$macd = LOAD_INDICATOR("MACD")[I]   # default parameters: 12, 26, 9
IF(ISNULL($macd), null, $macd.histogram)
```

The MACD line has its first value at the candle `slow - 1`, when the slow EMA has one. The signal line needs `signal` values of the line, so `$skip` keeps the result `null` until the candle `slow - 1 + signal - 1`.

## Example 4: Relative Strength Index (RSI)

Wilder's RSI keeps two averages between the candles: the average gain and the average loss. They are not outputs of the indicator, so they are kept in the [memory](../../../core/context.md#memory) of the context (since `stock-1.2`), and the result is only the value of the RSI. The formula starts with its [metadata](../../../core/metadata.md), from which the host application can read the [registry definition](../README.md#2-formula-registry).

**Identifier**: `RSI`

**Parameters**: `period` = `14`

**Result**: **Number** from `0` to `100`, or `null` until `period` changes of `SOURCE` are available.

#### Formula:

- Simplified formula:

   ```php
   $n = PARAMETERS.period

   # Change against the previous candle (0 on the first candle).
   $change = SOURCE[I] - IFNULL(LAG(SOURCE), SOURCE[I])
   $gain = MAX($change, 0)
   $loss = MAX(-$change, 0)

   # Candles 1..n: sums for the first average. After that: Wilder's smoothing of the remembered averages.
   $gainSum = RECALL("gainSum", 0) + $gain
   $lossSum = RECALL("lossSum", 0) + $loss
   $avgGain = IF(I <= $n, $gainSum / $n, (RECALL("avgGain", 0) * ($n - 1) + $gain) / $n)
   $avgLoss = IF(I <= $n, $lossSum / $n, (RECALL("avgLoss", 0) * ($n - 1) + $loss) / $n)

   STORE("gainSum", $gainSum)
   STORE("lossSum", $lossSum)
   STORE("avgGain", $avgGain)
   STORE("avgLoss", $avgLoss)

   IF(I < $n, null,
      IF($avgLoss == 0, IF($avgGain == 0, 50, 100), 100 - 100 / (1 + $avgGain / $avgLoss)))
   ```

- Decorated formula:

   ```
   <#     FormuLang Stock     ##
   -----------------------------
   Relative Strength Index (RSI)
   -----------------------------
   Description:
   Wilder's RSI, 0-100.
   The average gain and loss
   are kept in the memory
   (STORE / RECALL): the first
   `period` changes are a plain
   average, then
   (average * (n - 1) + new) / n.
   -----------------------------
   Parameters:
   - period - number of
      candles in the window
   -------------------------- #>

   <@ {
      id: "RSI",
      name: "Relative Strength Index",
      description: "Wilder's RSI 0–100: smoothed averages of gains and losses.",
      context: "Stock.Indicator",
      parameters: {
         period: { type: "Number", default: 14, integer: true, min: 2, max: 500, name: "Period" }
      }
   } @>

   $n = PARAMETERS.period

   # Change against the previous candle (0 on the first candle).
   $change = SOURCE[I] - IFNULL(LAG(SOURCE), SOURCE[I])
   $gain = MAX($change, 0)
   $loss = MAX(-$change, 0)

   # Candles 1..n: sums for the first average. After that: Wilder's smoothing of the remembered averages.
   $gainSum = RECALL("gainSum", 0) + $gain
   $lossSum = RECALL("lossSum", 0) + $loss
   $avgGain = IF(I <= $n, $gainSum / $n, (RECALL("avgGain", 0) * ($n - 1) + $gain) / $n)
   $avgLoss = IF(I <= $n, $lossSum / $n, (RECALL("avgLoss", 0) * ($n - 1) + $loss) / $n)

   STORE("gainSum", $gainSum)
   STORE("lossSum", $lossSum)
   STORE("avgGain", $avgGain)
   STORE("avgLoss", $avgLoss)

   IF(I < $n, null,
      IF($avgLoss == 0, IF($avgGain == 0, 50, 100), 100 - 100 / (1 + $avgGain / $avgLoss)))
   ```

`RECALL` gives the values stored in the previous iteration, so `RECALL("avgGain")` is the previous average gain. On the first candle, `LAG(SOURCE)` is `null` and `IFNULL` makes the change `0`.

#### Result:

`LOAD_INDICATOR("RSI", { period: 2 })` with `CLOSE` = `[1, 2, 1, 3]`:

```js
[null, null, 50, 83.33333333333333]
```

| `I` | change | `$avgGain` | `$avgLoss` | Result |
| :-: | :----: | :--------: | :--------: | :----- |
| 0 | - | `null` | `null` | `null` |
| 1 | `+1` | `null` | `null` | `null` |
| 2 | `-1` | `(1 + 0) / 2` = `0.5` | `(0 + 1) / 2` = `0.5` | `50` |
| 3 | `+2` | `(0.5 * 1 + 2) / 2` = `1.25` | `(0.5 * 1 + 0) / 2` = `0.25` | `100 - 100 / 6` |

#### Usage:

```php
$rsi = LOAD_INDICATOR("RSI", { period: 14 })
IF(CROSSOVER($rsi, 30), BUY, NEUTRAL)   # RSI leaves the oversold zone
```

## Reference

- [Stock standard](../README.md)
- [Memory](../../../core/context.md#memory)
- [Metadata](../../../core/metadata.md)
- [Iteration Context](../../../core/context.md#2-iteration-context)
- [Pattern examples](pattern_examples.md)
- [Strategy examples](strategy_examples.md)
