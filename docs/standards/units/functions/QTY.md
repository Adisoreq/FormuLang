# QTY

[**Units**](../README.md) standard [function](README.md#creation-and-conversion). Returns a quantity: a number with a unit.

Since `units-1.0`. A [unit literal](../README.md#unit-literals) is a call of `QTY`: `250cm` is `QTY(250, "cm")`. `QTY` is needed when the value or the unit is not a literal (`QTY($length, "m")`, `QTY(5, $unit)`), and for units with a product (`QTY(20, "N*m")`), which a unit literal cannot contain.

## Overloads

### Overload 1

Signature: `QTY(value <Number | Null>, unit <Text>)`

Collection template:

| # | Name |   | Base type | Extended type | Any type | Multiple | Optional |
| - | :--: | - | :-------: | :-----------: | :------: | :------: | :------: |
| 1 | value | | Number, Null | - | false | false | false |
| 2 | unit | | Text | - | false | false | false |

Algorithm:

1. Parses `unit` as a [unit expression](../README.md#unit-expressions):
   - if it does not match the pattern, or an [offset unit](../README.md#offset-units) is combined with other factors or has an exponent other than `1`, returns an `OPERATION_ERROR`;
   - if a symbol cannot be [resolved](../README.md#symbol-resolution), returns an `UNKNOWN_SYMBOL_ERROR`.
2. If `value` is `null`, returns `null`.
3. Builds the [canonical form](../README.md#canonical-form) of `unit`.
4. If the unit has no dimension, returns the **Number** converted from the unit to `""` ([Dimensionless results](../README.md#dimensionless-results)).
5. Otherwise, returns the quantity `{ value: value, unit: <canonical form> }`.

Examples:

| Formula | Result |
| :------ | :----- |
| `QTY(250, "cm")` | `250cm` |
| `250cm` | `250cm` (the same call) |
| `QTY(9.81, "m / s^2")` | `9.81m/s^2` |
| `QTY(20, "N*m")` | `20N*m` |
| `QTY(50, "s^-1")` | `50 1/s` |
| `QTY(3, "m*m")` | `3m^2` |
| `QTY(1, "m/cm")` | `100` (a **Number**: the unit has no dimension) |
| `QTY(5, "")` | `5` |
| `QTY(null, "m")` | `null` |
| `QTY(-40, "C")` | `-40C` |
| `QTY(5, "xyz")` | `[UNKNOWN_SYMBOL_ERROR (5)] Unit "xyz" is not defined.` |
| `QTY(5, "kkm")` | `[UNKNOWN_SYMBOL_ERROR (5)] ...` (prefixes cannot be combined) |
| `QTY(5, "m^1.5")` | `[OPERATION_ERROR (3)] ...` (the exponent is not a whole number) |
| `QTY(5, "C/s")` | `[OPERATION_ERROR (3)] ...` (an offset unit in a combination) |
| `QTY(null, "xyz")` | `[UNKNOWN_SYMBOL_ERROR (5)] ...` (the unit is checked first) |
| `QTY("5", "m")` | `[ARGUMENT_ERROR (6)] ...` |

## Errors

- [`OPERATION_ERROR`](../../core/errors/OPERATION_ERROR.md) - `unit` is not a valid unit expression, or combines an offset unit with other factors.
- [`UNKNOWN_SYMBOL_ERROR`](../../core/errors/UNKNOWN_SYMBOL_ERROR.md) - a symbol of `unit` is not a built-in or custom unit. The message names the symbol. If the symbol follows a `/` in a unit literal (e.g. `10m/x`), the message also suggests a space: `write "10m / x" to divide by x`.
- [`ARGUMENT_ERROR`](../../core/errors/ARGUMENT_ERROR.md) - the arguments match no overload. If one of the arguments is an **Error**, that **Error** is returned instead (see [Evaluation](../../../semantics/evaluation.md#3-function-call)).

## Reference

- [Units functions](README.md)
- [Unit literals](../README.md#unit-literals)
- [`Units.Quantity`](../types/Quantity.md)
- [`CONVERT`](CONVERT.md)
