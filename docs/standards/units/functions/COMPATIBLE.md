# COMPATIBLE

[**Units**](../README.md) standard [check function](README.md#checks). Checks if two quantities, numbers or unit expressions have the same [dimension](../README.md#dimensions), i.e. if they can be converted into each other, added and compared.

Since `units-1.0`. Use it before [`CONVERT`](CONVERT.md) when the unit comes from the user or the host application: `IF(COMPATIBLE($q, $unit), CONVERT($q, $unit), $q)`.

## Overloads

### Overload 1

Signature: `COMPATIBLE(a <Units.Quantity | Number | Text | Null>, b <Units.Quantity | Number | Text | Null>)`

Collection template:

| # | Name |   | Base type | Extended type | Any type | Multiple | Optional |
| - | :--: | - | :-------: | :-----------: | :------: | :------: | :------: |
| 1 | a | | Object, Number, Text, Null | Units.Quantity | false | false | false |
| 2 | b | | Object, Number, Text, Null | Units.Quantity | false | false | false |

An **Object** argument must be a `Units.Quantity`.

Algorithm:

1. Every **Text** argument is parsed as a [unit expression](../README.md#unit-expressions), like in [`QTY`](QTY.md) (with its errors).
2. If `a` or `b` is `null`, returns `false`.
3. The dimension of a quantity is the dimension of its unit, the dimension of a **Text** is the dimension of the unit expression, and a **Number** has no dimension (like the unit `""`).
4. Returns `true` if the two dimensions are equal; otherwise returns `false`.

Examples:

| Formula | Result |
| :------ | :----- |
| `COMPATIBLE(5m, 3ft)` | `true` |
| `COMPATIBLE(1kWh, "J")` | `true` |
| `COMPATIBLE(100km/h, "mph")` | `true` |
| `COMPATIBLE("N", "kg*m/s^2")` | `true` |
| `COMPATIBLE("C", "K")` | `true` |
| `COMPATIBLE(5m, "s")` | `false` |
| `COMPATIBLE(5m, 5)` | `false` |
| `COMPATIBLE(4, "")` | `true` |
| `COMPATIBLE(null, "m")` | `false` |
| `COMPATIBLE(5m, "xyz")` | `[UNKNOWN_SYMBOL_ERROR (5)] ...` |
| `COMPATIBLE(5m, true)` | `[ARGUMENT_ERROR (6)] ...` |

## Errors

- [`OPERATION_ERROR`](../../core/errors/OPERATION_ERROR.md) - a **Text** argument is not a valid unit expression.
- [`UNKNOWN_SYMBOL_ERROR`](../../core/errors/UNKNOWN_SYMBOL_ERROR.md) - a symbol of a **Text** argument is not a built-in or custom unit.
- [`ARGUMENT_ERROR`](../../core/errors/ARGUMENT_ERROR.md) - the arguments match no overload (e.g. an **Object** that is not a quantity). If one of the arguments is an **Error**, that **Error** is returned instead (see [Evaluation](../../../semantics/evaluation.md#3-function-call)).

## Reference

- [Units functions](README.md)
- [Dimensions](../README.md#dimensions)
- [`CONVERT`](CONVERT.md)
