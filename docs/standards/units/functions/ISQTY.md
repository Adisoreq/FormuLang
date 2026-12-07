# ISQTY

[**Units**](../README.md) standard [check function](README.md#checks). Checks if a value is a quantity.

Since `units-1.0`.

## Overloads

### Overload 1

Signature: `ISQTY(value <Any>)`

Collection template:

| # | Name |   | Base type | Extended type | Any type | Multiple | Optional |
| - | :--: | - | :-------: | :-----------: | :------: | :------: | :------: |
| 1 | value | | - | - | true | false | false |

Algorithm:

- Returns `true` if `value` is of the extended type [`Units.Quantity`](../types/Quantity.md); otherwise returns `false`.

Examples:

| Formula | Result |
| :------ | :----- |
| `ISQTY(5m)` | `true` |
| `ISQTY(QTY(20, "N*m"))` | `true` |
| `ISQTY(5)` | `false` |
| `ISQTY(2m / 50cm)` | `false` (the result is the **Number** `4`) |
| `ISQTY({ value: 5, unit: "m" })` | `false` (an ordinary **Object**) |
| `ISQTY(null)` | `false` |

## Errors

- If the argument is an **Error**, that **Error** is returned instead (see [Evaluation](../../../semantics/evaluation.md#3-function-call)).

## Reference

- [Units functions](README.md)
- [`Units.Quantity`](../types/Quantity.md)
- [`ISOBJ`](../../core/functions/ISOBJ.md)
