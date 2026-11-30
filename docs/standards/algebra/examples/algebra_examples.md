# Algebra examples

Formulas that use the [**Algebra**](../README.md) standard. Vectors and matrices are plain **Array** values ([Vectors and matrices](../README.md#vectors-and-matrices)), so the examples mix Algebra functions with Core array functions freely.

The examples assume `@array_indexing` = `0`. Results of the [elimination](../README.md#elimination) are shown without rounding errors.

## Example 1: Rotating and moving a point

A 2-D transformation is a matrix product followed by a vector addition. The point `[2, 1]` is rotated by 90° counterclockwise around `[0, 0]`, then moved by `[10, 0]`.

#### Formula:

```php
REQUIRE "algebra-1.0+"

$angle = RAD(90)
$rotation = [[COS($angle), -SIN($angle)],
             [SIN($angle),  COS($angle)]]

$point = [2, 1]
MATMUL($rotation, $point) + [10, 0]
```

#### Result:

```js
[9, 2]
```

`COS(RAD(90))` is not exactly `0` (it is `6.123233995736766e-17`), so other angles may give results like `2.0000000000000004`; use [`ROUND`](../../core/functions/ROUND.md) to show them.

The rotation is a matrix, so several transformations are combined into one matrix with `MATMUL` and applied to many points with `MAP`:

```php
$scale = [[2, 0], [0, 2]]
$transform = MATMUL($scale, $rotation)   # rotate first, then scale
MAP([[1, 0], [0, 1], [1, 1]], (p) => MATMUL($transform, p))   # [[0, 2], [-2, 0], [-2, 2]]
```

## Example 2: Distance, angle and area

Points are vectors: the distance is the length of their difference, the angle comes from the dot product, and the area of a triangle from the cross product (in 3-D) or the determinant (in 2-D).

#### Formula:

```php
$a = [0, 0]
$b = [4, 0]
$c = [0, 3]

$ab = $b - $a
$ac = $c - $a

{
  distance: NORM($c - $b),
  angle: DEG(ACOS(DOT($ab, $ac) / (NORM($ab) * NORM($ac)))),
  area: ABS(DET([$ab, $ac])) / 2
}
```

#### Result:

```js
{ distance: 5, angle: 90, area: 6 }
```

`[$ab, $ac]` is a matrix whose rows are the two edge vectors. In 3-D, the area is `NORM(CROSS($ab, $ac)) / 2`.

## Example 3: A system of linear equations

Every equation is a row of the matrix `a` (its coefficients) and an element of the vector `b` (its right-hand side):

```
 x +  y +  z =  6
     2y + 5z = -4
2x + 5y -  z = 27
```

#### Formula:

```php
$a = [[1, 1, 1],
      [0, 2, 5],
      [2, 5, -1]]
$b = [6, -4, 27]

$x = SOLVE($a, $b)
{ x: $x[0], y: $x[1], z: $x[2], check: MATMUL($a, $x) }
```

#### Result:

```js
{ x: 5, y: 3, z: -2, check: [6, -4, 27] }
```

If the equations are not independent (e.g. one row is a multiple of another), `SOLVE` returns an `OPERATION_ERROR`; [`DET`](../functions/DET.md) is `0` for such a matrix and can be checked first.

## Example 4: Fitting a line (least squares)

The line `y = a + b * x` that is the closest to the points `(1, 1)`, `(2, 2)`, `(3, 2)` solves the normal equations `MATMUL(Xᵀ, X) * [a, b] = MATMUL(Xᵀ, y)`.

#### Formula:

```php
$xs = [1, 2, 3]
$ys = [1, 2, 2]

# One row [1, x] for every point
$x = MAP($xs, (v) => [1, v])
$xt = TRANSPOSE($x)

$coefficients = SOLVE(MATMUL($xt, $x), MATMUL($xt, $ys))
{ a: $coefficients[0], b: $coefficients[1] }
```

#### Result:

```js
{ a: 0.6666666666666666, b: 0.5 }
```

## Example 5: MACD line from two series (Stock and Algebra)

Series of the **Stock** standard are **Arrays** of `N` numbers, so the element-wise arithmetic joins whole series at once, and a `null` in the warm-up of an indicator stays `null` ([missing values](../README.md#missing-values)). This is the [MACD](../../stock/examples/indicator_examples.md#example-3-macd) indicator of the Stock examples, executed in an Indicator Context with both standards:

#### Formula:

```php
REQUIRE(["stock-1.3+", "algebra-1.0+"])

$short = LOAD_INDICATOR("EMA", { period: PARAMETERS.short_period }, SOURCE)
$long = LOAD_INDICATOR("EMA", { period: PARAMETERS.long_period }, SOURCE)

# MACD line for every candle: one subtraction of two series
$line = $short - $long

$macd = $line[I]
$signal = LOAD_INDICATOR("EMA", { period: PARAMETERS.signal_period }, $line)[I]

IF(OR(ISNULL($macd), ISNULL($signal)),
   null,
   { macd: $macd, signal: $signal, histogram: $macd - $signal })
```

Without Algebra, the line is built with `MAP($short, (s, i) => IF(OR(ISNULL(s), ISNULL($long[i])), null, s - $long[i]))`. The results are the same.

## Example 6: Motion in a Time Context

In a [Time Context](../../../core/context.md#3-time-context), the result of the previous frame (`PREV`) can be a vector. A point starts at `[0, 0]` and moves with the velocity `[3, 4]` units per second; after it covers the distance `10`, it stops.

#### Formula:

```php
$position = IF(ISNULL(PREV), [0, 0], PREV)
$velocity = [3, 4]

$next = $position + $velocity * DTIME_S
IF(NORM($next) > 10, NORMALIZE($velocity) * 10, $next)
```

#### Result

With frames every `0.5` s:

| Frame | `TIME_S` | Result |
| :---: | :------: | :----- |
| 0 | 0 | `[0, 0]` |
| 1 | 0.5 | `[1.5, 2]` |
| 2 | 1 | `[3, 4]` |
| 3 | 1.5 | `[4.5, 6]` |
| 4 | 2 | `[6, 8]` |
| 5 | 2.5 | `[6, 8]` (stopped at the distance `10`) |

## Reference

- [Algebra standard](../README.md)
- [Algebra functions](../functions/README.md)
- [Stock indicator examples](../../stock/examples/indicator_examples.md)
