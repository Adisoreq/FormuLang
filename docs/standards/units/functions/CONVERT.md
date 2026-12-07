# CONVERT

[**Units**](../README.md) standard [function](README.md#creation-and-conversion). Converts a quantity, or a number, to another unit with the same dimension.

Since `units-1.0`. The number overload `CONVERT(number, from, to)` has the arguments of the `CONVERT` function of spreadsheets. The units are the symbols of the [catalog](../catalog.md), which are not always the names of spreadsheet programs (e.g. `lb`, not `lbm`).

## Overloads

### Overload 1: Quantity

Signature: `CONVERT(quantity <Units.Quantity | Null>, unit <Text>)`

Collection template:

| # | Name |   | Base type | Extended type | Any type | Multiple | Optional |
| - | :--: | - | :-------: | :-----------: | :------: | :------: | :------: |
| 1 | quantity | | Object, Null | Units.Quantity | false | false | false |
| 2 | unit | | Text | - | false | false | false |

Algorithm:

1. Parses `unit` like [`QTY`](QTY.md) (with its errors).
2. If `quantity` is `null`, returns `null`.
3. If the dimension of `unit` is not the dimension of `quantity`, returns an `OPERATION_ERROR`.
4. Converts `quantity.value` from `quantity.unit` to `unit` with the full [conversion](../README.md#conversion) (with the offsets of temperatures).
5. Returns the quantity with the converted value and the [canonical form](../README.md#canonical-form) of `unit`.

Examples:

| Formula | Result |
| :------ | :----- |
| `CONVERT(250cm, "m")` | `2.5m` |
| `CONVERT(1mi, "km")` | `1.609344km` |
| `CONVERT(100km/h, "m/s")` | `27.777777777777775m/s` |
| `CONVERT(20C, "F")` | `68F` |
| `CONVERT(300K, "C")` | `26.85C` |
| `CONVERT(1kWh, "J")` | `3600000J` |
| `CONVERT(5kg * 9.81m/s^2, "N")` | `49.05N` |
| `CONVERT(1GiB, "MB")` | `1073.741824MB` |
| `CONVERT(2ha, "m^2")` | `20000m^2` |
| `CONVERT(null, "m")` | `null` |
| `CONVERT(1m, "s")` | `[OPERATION_ERROR (3)] ...` (different dimensions) |
| `CONVERT(2m / 50cm, "m")` | `[ARGUMENT_ERROR (6)] ...` (`2m / 50cm` is the **Number** `4`) |

---

### Overload 2: Number

Signature: `CONVERT(number <Number | Null>, from <Text>, to <Text>)`

Collection template:

| # | Name |   | Base type | Extended type | Any type | Multiple | Optional |
| - | :--: | - | :-------: | :-----------: | :------: | :------: | :------: |
| 1 | number | | Number, Null | - | false | false | false |
| 2 | from | | Text | - | false | false | false |
| 3 | to | | Text | - | false | false | false |

Algorithm:

1. Parses `from` and `to` like [`QTY`](QTY.md) (with its errors).
2. If `number` is `null`, returns `null`.
3. If the dimensions of `from` and `to` are different, returns an `OPERATION_ERROR`.
4. Returns the **Number** converted from `from` to `to` with the full [conversion](../README.md#conversion).

Examples:

| Formula | Result |
| :------ | :----- |
| `CONVERT(1, "lb", "kg")` | `0.45359237` |
| `CONVERT(100, "C", "F")` | `212` |
| `CONVERT(3, "ft", "cm")` | `91.44` |
| `CONVERT(65, "mph", "km/h")` | `104.60736` |
| `CONVERT(1, "m", "kg")` | `[OPERATION_ERROR (3)] ...` |

## Errors

- [`OPERATION_ERROR`](../../core/errors/OPERATION_ERROR.md) - a unit is not a valid unit expression, the dimensions are different, or the result is not finite.
- [`UNKNOWN_SYMBOL_ERROR`](../../core/errors/UNKNOWN_SYMBOL_ERROR.md) - a symbol of a unit is not a built-in or custom unit.
- [`ARGUMENT_ERROR`](../../core/errors/ARGUMENT_ERROR.md) - the arguments match no overload. If one of the arguments is an **Error**, that **Error** is returned instead (see [Evaluation](../../../semantics/evaluation.md#3-function-call)).

## Reference

- [Units functions](README.md)
- [Conversion](../README.md#conversion)
- [Unit catalog](../catalog.md)
- [`QTY`](QTY.md)
- [`COMPATIBLE`](COMPATIBLE.md)
