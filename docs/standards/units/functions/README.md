# Units functions

Functions of the [**Units**](../README.md) standard. Quantities are values of the extended type [`Units.Quantity`](../types/Quantity.md). The overloads of the Core operators and functions (`+`, `-`, `*`, `/`, `^`, comparisons, `ABS`, `ROUND`, `SQRT`, `MIN`, `MAX`, `SUM`, `AVG`) are described in [Arithmetic](../README.md#arithmetic), [Comparisons](../README.md#comparisons) and [Aggregates](../README.md#aggregates).

Common rules:

- A unit is given as a **Text**: a [unit expression](../README.md#unit-expressions), e.g. `"km/h"`. A **Text** that does not match the pattern of a unit expression, or that combines an [offset unit](../README.md#offset-units) with other factors, is an `OPERATION_ERROR`. A symbol that cannot be [resolved](../README.md#symbol-resolution) is an `UNKNOWN_SYMBOL_ERROR`. The unit is checked before the other arguments: a `null` value does not hide an error of the unit.
- A quantity whose dimension does not match the required one is an `OPERATION_ERROR`.
- A `null` quantity gives `null` ([missing values](../README.md#missing-values)); the check functions give `false`.
- A result that is not a finite number is an `OPERATION_ERROR`, like in the Core arithmetic.

## Creation and conversion

| Function | Description | Return Type |
| :------- | :---------- | :---------: |
| [`QTY(value, unit)`](QTY.md) | Returns a quantity: the number `value` with the unit expression `unit`. A unit literal `250cm` is `QTY(250, "cm")`. | `Units.Quantity` / `Number` / `Null` |
| [`CONVERT(quantity, unit)`](CONVERT.md) | Converts a quantity to another unit with the same dimension. `CONVERT(number, from, to)` converts a number. | `Units.Quantity` / `Number` / `Null` |

## Checks

| Function | Description | Return Type |
| :------- | :---------- | :---------: |
| [`ISQTY(value)`](ISQTY.md) | Checks if the value is a quantity. | `Boolean` |
| [`COMPATIBLE(a, b)`](COMPATIBLE.md) | Checks if two quantities, numbers or unit expressions have the same dimension (can be converted into each other). | `Boolean` |
| [`EQUIV(a, b, tolerance?)`](EQUIV.md) | Checks if two quantities are equal after the conversion, optionally within a tolerance. | `Boolean` |

## Reference

- [Units standard](../README.md)
- [Unit catalog](../catalog.md)
- [`Units.Quantity`](../types/Quantity.md)
