# ABS

Arithmetical [**Core**](../README.md) standard function. Returns the absolute value of a number.

## Overloads

### Overload 1

Signature: `ABS(num <Number>)`

Collection template:

| # | Name |   | Base type | Extended type | Any type | Multiple | Optional |
| - | :--: | - | :-------: | :-----------: | :------: | :------: | :------: |
| 1 | num | | Number | - | false | false | false |

Algorithm:

- Returns `num` if `num` is `0` or greater
- Otherwise, returns `NEG(num)`

Examples:

| num | ABS(num) |
| :-: | :-------: |
| -5 | 5 |
| 5 | 5 |
| 0 | 0 |

---

### Overload 2: Missing values

Since `core-1.3`. Signature: `ABS(num <Null>)`.

Collection template:

| # | Name |   | Base type | Extended type | Any type | Multiple | Optional |
| - | :--: | - | :-------: | :-----------: | :------: | :------: | :------: |
| 1 | num | | Null | - | false | false | false |

Algorithm:

- Returns `null` (see [Missing values](../README.md#missing-values))

Examples:

| num | ABS(num) |
| :-: | :-------: |
| null | null |

---

### Units overloads

With the [**Units**](../../units/README.md) standard, `ABS` also accepts a quantity and keeps its unit (`ABS(-5m)` is `5m`). See [Sign and rounding](../../units/README.md#sign-and-rounding). The overloads above do not change ([Overloads added by extension standards](../../README.md#overloads-added-by-extension-standards)).

## Errors

- [`ARGUMENT_ERROR`](../errors/ARGUMENT_ERROR.md) - the arguments match no overload. If one of the arguments is an **Error**, that **Error** is returned instead (see [Evaluation](../../../semantics/evaluation.md#3-function-call)).


## Reference

- [Core standard](../README.md)
