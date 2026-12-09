# Strategy examples

Formulas executed in a [Strategy Context](../README.md#strategy-context), once for every candle. The indicators come from the [indicator examples](indicator_examples.md), and the patterns from the [pattern examples](pattern_examples.md).

> [!NOTE]
> The examples use `stock-1.3` (and `core-1.3`), so they need no checks of the warm-up:
> - a comparison with `null` is `false` (see [Missing values](../../core/README.md#missing-values)): a condition is not met while an indicator has no value yet;
> - the [series functions](../functions/README.md#series-functions) (`LAG`, `CROSSOVER`, ...) give `null` or `false` until there are enough candles.
>
> The opposite of a condition is written directly (`CLOSE[I] < $ema[I]`), not as a negation: `!(CLOSE[I] > $ema[I])` would be `true` while `$ema[I]` is `null`.

## Example 1: Moving average crossover

**Context**: Strategy Context

**Parameters**: `fast` = `10`, `slow` = `40`

**Result**: `BUY` when the fast SMA crosses above the slow SMA, `SELL` when it crosses below, `NEUTRAL` otherwise.

#### Formula:

```php
<@ {
  id: "sma-cross",
  context: "Stock.Strategy",
  parameters: {
    fast: { type: "Number", default: 10, min: 1 },
    slow: { type: "Number", default: 40, min: 1 }
  }
} @>

$fast = LOAD_INDICATOR("SMA", { period: PARAMETERS.fast })
$slow = LOAD_INDICATOR("SMA", { period: PARAMETERS.slow })

IF(CROSSOVER($fast, $slow), BUY,
   IF(CROSSUNDER($fast, $slow), SELL, NEUTRAL))
```

The host application completes `PARAMETERS` with the `default` values of the metadata. [`CROSSOVER`](../functions/CROSSOVER.md) and [`CROSSUNDER`](../functions/CROSSUNDER.md) compare the previous and the current candle, and are `false` while one of the values is `null`.

## Example 2: Signal strength from MACD

**Context**: Strategy Context

**Result**: A **Number** from `SELL` to `BUY`: the MACD histogram as a percent of the closing price.

#### Formula:

```php
$histogram = LOAD_INDICATOR("MACD", { }, { output: "histogram" })[I]

# NEUTRAL during the warm-up of the MACD
$strength = IFNULL($histogram / CLOSE[I] * 100, NEUTRAL)

CLAMP($strength, SELL, BUY)
```

`output` takes one series out of the MACD objects. While the histogram is `null`, the division is `null` too, and [`IFNULL`](../../core/functions/IFNULL.md) replaces it with `NEUTRAL`.

## Example 3: Pattern confirmed by a trend

**Context**: Strategy Context

**Result**: `BUY` when a bullish engulfing pattern appears above the 20-candle SMA, `NEUTRAL` otherwise.

#### Formula:

```php
$engulfing = LOAD_PATTERN("ENGULFING")
$sma = LOAD_INDICATOR("SMA", { period: 20 })

IF($engulfing[I] && CLOSE[I] > $sma[I], BUY, NEUTRAL)
```

## Example 4: MACD + EMA200

**Context**: Strategy Context

**Parameters**: `emaPeriod` = `200`

**Result**: A [signal object](../README.md#signal-object). The signal is [`SIGNAL_SCORE($buy, $sell)`](../functions/SIGNAL_SCORE.md), from `-1` to `1`: `1` when the price is above the EMA and the MACD line crosses its signal line upwards below zero, `-1` in the opposite case. The `checks` show why there is or is not a signal.

#### Formula:

```php
<@ {
  id: "macd-ema200",
  name: "MACD + EMA200",
  context: "Stock.Strategy",
  parameters: {
    emaPeriod: { type: "Number", default: 200, min: 1, description: "Period of the trend EMA" }
  },
  stock: {
    checks: {
      aboveEma: "Price above the EMA", macdCrossUp: "MACD crosses the signal upwards", macdBelowZero: "MACD below 0",
      belowEma: "Price below the EMA", macdCrossDown: "MACD crosses the signal downwards", macdAboveZero: "MACD above 0"
    }
  }
} @>

$ema = LOAD_INDICATOR("EMA", { period: PARAMETERS.emaPeriod })
$macd = LOAD_INDICATOR("MACD", { }, { output: "macd" })
$signal = LOAD_INDICATOR("MACD", { }, { output: "signal" })

$buy = {
  aboveEma: CLOSE[I] > $ema[I],
  macdCrossUp: CROSSOVER($macd, $signal),
  macdBelowZero: $macd[I] < 0
}
$sell = {
  belowEma: CLOSE[I] < $ema[I],
  macdCrossDown: CROSSUNDER($macd, $signal),
  macdAboveZero: $macd[I] > 0
}

{ signal: SIGNAL_SCORE($buy, $sell), checks: MERGE($buy, $sell) }
```

- Both `LOAD_INDICATOR("MACD", ...)` calls compute the indicator once (see [Performance](../functions/LOAD_INDICATOR.md#performance)).
- With 2 of 3 buy conditions and no sell condition, the signal is `0.67`. The host application decides from which strength it trades; a host application that trades only on all the conditions uses the threshold `1`.

## Example 5: Stop loss behind the swing

**Context**: Strategy Context

**Parameters**: `emaPeriod` = `200`, `swingBars` = `10`

**Result**: The signal object of [example 4](#example-4-macd--ema200) with the key `stop`: the lowest low of the last `swingBars` candles for a buy signal, the highest high for a sell signal. `stop` is a key of the host application, passed unchanged.

#### Formula:

The formula of example 4 with one more parameter in the metadata:

```php
swingBars: { type: "Number", default: 10, min: 1, description: "Stop loss behind the low / high of N candles" }
```

and with this end instead of its last line:

```php
$score = SIGNAL_SCORE($buy, $sell)
$stop = IF($score > 0, LOWEST(LOW, PARAMETERS.swingBars),
        IF($score < 0, HIGHEST(HIGH, PARAMETERS.swingBars), null))

{ signal: $score, checks: MERGE($buy, $sell), stop: $stop }
```

[`LOWEST`](../functions/LOWEST.md) and [`HIGHEST`](../functions/HIGHEST.md) find the swing low and high of the last `swingBars` candles.

## Example 6: Trend of another timeframe

**Context**: Strategy Context, main chart `15m`; the host application provides the timeframe `1h`.

**Result**: `BUY` when the RSI of the 15-minute candles crosses above 30 while the close of the last closed 1-hour candle is above its 50-period EMA.

#### Formula:

```php
$trend = LOAD_INDICATOR("EMA", { period: 50 }, { timeframe: "1h" })
$hourly = LOAD_CANDLES("1h")
$rsi = LOAD_INDICATOR("RSI", { period: 14 })

$uptrend = $hourly[I].close > $trend[I]

IF($uptrend && CROSSOVER($rsi, 30), BUY, NEUTRAL)
```

`$trend` and `$hourly` are [aligned](../README.md#aligned-and-native-series) with the 15-minute candles: `$trend[I]` and `$hourly[I]` belong to the last 1-hour candle that is closed at the current 15-minute candle, so a backtest never sees an hour that has not ended yet. Before the first closed hour, `$hourly[I]` is `null` and `$uptrend` is `false`.

## Example 7: Buy and sell conditions on other timeframes

**Context**: Strategy Context, main chart `15m`; the host application provides the timeframes `1h` and `4h`.

**Result**: A **Number** from `-1` to `1`: [`SIGNAL_SCORE`](../functions/SIGNAL_SCORE.md) of four buy and four sell conditions.

#### Formula:

```php
$ema4h = LOAD_INDICATOR("EMA", { period: 50 }, { timeframe: "4h" })
$fastEma1h = LOAD_INDICATOR("EMA", { period: 20 }, { timeframe: "1h" })
$slowEma1h = LOAD_INDICATOR("EMA", { period: 50 }, { timeframe: "1h" })
$macd = LOAD_INDICATOR("MACD", { }, { output: "macd" })
$macdSignal = LOAD_INDICATOR("MACD", { }, { output: "signal" })
$rsi = LOAD_INDICATOR("RSI", { period: 14 })

$buy = {
  aboveEma4h: CLOSE[I] > $ema4h[I],
  uptrend1h: $fastEma1h[I] > $slowEma1h[I],
  macdAboveSignal: $macd[I] > $macdSignal[I],
  rsiAbove50: $rsi[I] > 50
}
$sell = {
  belowEma4h: CLOSE[I] < $ema4h[I],
  downtrend1h: $fastEma1h[I] < $slowEma1h[I],
  macdBelowSignal: $macd[I] < $macdSignal[I],
  rsiBelow50: $rsi[I] < 50
}

SIGNAL_SCORE($buy, $sell)
```

Every pair of conditions describes one indicator, so every indicator moves the signal by `0.25`:

| Buy conditions met | Sell conditions met | Signal |
| :----------------: | :-----------------: | :----: |
| 4 | 0 | `1` |
| 3 | 1 | `0.5` |
| 1 | 3 | `-0.5` |
| 0 (warm-up) | 0 (warm-up) | `0` |

To make the higher timeframes count more, `SIGNAL_SCORE` takes one Object of weights for both sides:

```php
SIGNAL_SCORE($buy, $sell, { aboveEma4h: 2, belowEma4h: 2 })
```

A filter that applies to both sides (e.g. "the volatility is high enough") is not a condition of `$buy` or `$sell`, because it would count for both. It is applied to the result (with an `ATR` indicator in the registry):

```php
$atr = LOAD_INDICATOR("ATR", { period: 14 })
$isVolatile = $atr[I] > WINDOW($atr, 50, AVG)

IF($isVolatile, SIGNAL_SCORE($buy, $sell), NEUTRAL)
```

`WINDOW($atr, 50, AVG)` is `null` while the window has a `null` element (see [`AVG`](../../core/functions/AVG.md)), so `$isVolatile` is `false` during the warm-up.

## Reference

- [Stock standard](../README.md)
- [Indicator examples](indicator_examples.md)
- [Pattern examples](pattern_examples.md)
- [Series functions](../functions/README.md#series-functions)
- [Other timeframes](../README.md#other-timeframes)
- [Missing values](../../core/README.md#missing-values)
