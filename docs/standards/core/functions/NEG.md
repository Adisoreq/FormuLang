# NEG

Arithmetical [**Core**](../README.md) standard function. Negates the number.

## Overloads

### Overload 1

Signature: `NEG(num <Number>)`

Collection template:

| # | Name |   | Base type | Extended type | Any type | Multiple | Optional |
| - | :--: | - | :-------: | :-----------: | :------: | :------: | :------: |
| 1 | num | | Number | - | false | false | false |

Algorithm:

- Returns `0 - num`. `NEG(0)` is `0`

Examples:

| num | NEG(num) |
| :-: | :-------: |
| 5 | -5 |
| -5 | 5 |
| 0 | 0 |

---

### Overload 2: Missing values

Since `core-1.3`. Signature: `NEG(num <Null>)`. Operator form: `-num`.

Collection template:

| # | Name |   | Base type | Extended type | Any type | Multiple | Optional |
| - | :--: | - | :-------: | :-----------: | :------: | :------: | :------: |
| 1 | num | | Null | - | false | false | false |

Algorithm:

- Returns `null` (see [Missing values](../README.md#missing-values))

Examples:

| num | NEG(num) |
| :-: | :-------: |
| null | null |

---

### Algebra overloads

With the [**Algebra**](../../algebra/README.md) standard, `NEG` also accepts an array (`-[1, -2]` is `[-1, 2]`), computed element by element. See [Element-wise arithmetic](../../algebra/README.md#element-wise-arithmetic). The overloads above do not change ([Overloads added by extension standards](../../README.md#overloads-added-by-extension-standards)).

---

### Units overloads

With the [**Units**](../../units/README.md) standard, `NEG` also accepts a quantity and keeps its unit (`-5m`). See [Sign and rounding](../../units/README.md#sign-and-rounding). The overloads above do not change ([Overloads added by extension standards](../../README.md#overloads-added-by-extension-standards)).

## Errors

- [`ARGUMENT_ERROR`](../errors/ARGUMENT_ERROR.md) - the arguments match no overload. If one of the arguments is an **Error**, that **Error** is returned instead (see [Evaluation](../../../semantics/evaluation.md#3-function-call)).


## Reference

- [Core standard](../README.md)
