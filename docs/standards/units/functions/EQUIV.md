# EQUIV

[**Units**](../README.md) standard [check function](README.md#checks). Checks if two quantities are equal after the conversion, optionally within a tolerance.

Since `units-1.0`. `==` compares a quantity with its unit, so `100cm == 1m` is `false` (see [Equality](../README.md#equality)); `EQUIV(100cm, 1m)` is `true`. A conversion often gives a rounding error (`CONVERT(68F, "C")` is `20.000000000000057C`), so comparisons of converted values should use a tolerance.

## Overloads

### Overload 1

Signature: `EQUIV(a <Units.Quantity | Number | Null>, b <Units.Quantity | Number | Null>, tolerance? <Units.Quantity | Number>)`

Collection template:

| # | Name |   | Base type | Extended type | Any type | Multiple | Optional |
| - | :--: | - | :-------: | :-----------: | :------: | :------: | :------: |
| 1 | a | | Object, Number, Null | Units.Quantity | false | false | false |
| 2 | b | | Object, Number, Null | Units.Quantity | false | false | false |
| 3 | tolerance | | Object, Number | Units.Quantity | false | false | true |

An **Object** argument must be a `Units.Quantity`. The default `tolerance` is `0`.

Algorithm:

1. If `a` or `b` is `null`, returns `false` (like `null == 1`).
2. If the dimensions of `a` and `b` are different (a **Number** has no dimension), returns `false`.
3. Let `t` be the tolerance in the unit of `a`:
   - a **Number** `tolerance` is a value in the unit of `a`;
   - a quantity `tolerance` must have the dimension of `a` (otherwise returns an `OPERATION_ERROR`), and is converted to the unit of `a` with the [difference conversion](../README.md#conversion).
   - If `t` is negative, returns an `OPERATION_ERROR`.
4. Converts `b` to the unit of `a` with the full [conversion](../README.md#conversion) (two **Numbers** are not converted).
5. Returns `true` if `|a - b| <= t`, computed with the values in the unit of `a`; otherwise returns `false`.

Examples:

| Formula | Result |
| :------ | :----- |
| `EQUIV(100cm, 1m)` | `true` |
| `EQUIV(1m, 100cm)` | `true` |
| `EQUIV(1kWh, 3.6MJ)` | `true` |
| `EQUIV(0.1m + 0.2m, 30cm)` | `false` (`0.1 + 0.2` is `0.30000000000000004`) |
| `EQUIV(0.1m + 0.2m, 30cm, 1e-9m)` | `true` |
| `EQUIV(20C, 68F)` | `false` (`68F` is `20.000000000000057C`) |
| `EQUIV(20C, 68F, 0.001)` | `true` |
| `EQUIV(1m, 1.01m, 2cm)` | `true` |
| `EQUIV(2m / 50cm, 4)` | `true` (two **Numbers**) |
| `EQUIV(1kg, 1m)` | `false` (different dimensions) |
| `EQUIV(null, 1m)` | `false` |
| `EQUIV(1m, 1m, 1s)` | `[OPERATION_ERROR (3)] ...` (the tolerance has another dimension) |
| `EQUIV(1m, 1m, -1)` | `[OPERATION_ERROR (3)] ...` (a negative tolerance) |

## Errors

- [`OPERATION_ERROR`](../../core/errors/OPERATION_ERROR.md) - the tolerance is negative or has a dimension other than the dimension of `a`.
- [`ARGUMENT_ERROR`](../../core/errors/ARGUMENT_ERROR.md) - the arguments match no overload (e.g. an **Object** that is not a quantity). If one of the arguments is an **Error**, that **Error** is returned instead (see [Evaluation](../../../semantics/evaluation.md#3-function-call)).

## Reference

- [Units functions](README.md)
- [Equality](../README.md#equality)
- [`EQU`](../../core/functions/EQU.md)
- [`COMPATIBLE`](COMPATIBLE.md)
