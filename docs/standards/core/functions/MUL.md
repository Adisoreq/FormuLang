# MUL

Arithmetical [**Core**](../README.md) standard function. Returns the product of 2 elements.

## Overloads

### Overload 1

Signature: `MUL(a <Number>, b <Number>)`

Collection template:

| # | Name |   | Base type | Extended type | Any type | Multiple | Optional |
| - | :--: | - | :-------: | :-----------: | :------: | :------: | :------: |
| 1 | a | | Number | - | false | false | false |
| 2 | b | | Number | - | false | false | false |

Algorithm:

- Returns the product `a * b`

Examples:

|  a  |  b  | MUL(a, b) |
| :-: | :-: | :-------: |
| 3 | 4 | 12 |
| -2 | 5 | -10 |
| 0.5 | 4 | 2 |

---

### Overload 2: Missing values

Since `core-1.3`. Signature: `MUL(a <Number | Null>, b <Number | Null>)`, with at least one argument `null`. Operator form: `a * b`.

Collection template:

| # | Name |   | Base type | Extended type | Any type | Multiple | Optional |
| - | :--: | - | :-------: | :-----------: | :------: | :------: | :------: |
| 1 | a | | Number, Null | - | false | false | false |
| 2 | b | | Number, Null | - | false | false | false |

Algorithm:

- Returns `null` (see [Missing values](../README.md#missing-values))

Examples:

|  a  |  b  | MUL(a, b) |
| :-: | :-: | :-------: |
| null | 1 | null |
| 1 | null | null |
| null | null | null |

---

### Algebra overloads

With the [**Algebra**](../../algebra/README.md) standard, `MUL` also accepts two arrays of the same shape (the element-wise product, not the matrix product), or an array and a **Number** (or `null`), computed element by element. See [Element-wise arithmetic](../../algebra/README.md#element-wise-arithmetic). The overloads above do not change ([Overloads added by extension standards](../../README.md#overloads-added-by-extension-standards)).

---

### Units overloads

With the [**Units**](../../units/README.md) standard, `MUL` also accepts a quantity and a **Number**, or two quantities, whose units are multiplied (`2m * 3m` is `6m^2`). See [Multiplication and division](../../units/README.md#multiplication-and-division). The overloads above do not change ([Overloads added by extension standards](../../README.md#overloads-added-by-extension-standards)).

## Errors

- [`OPERATION_ERROR`](../errors/OPERATION_ERROR.md) - the result is not a finite number (for example, it is too large).
- [`ARGUMENT_ERROR`](../errors/ARGUMENT_ERROR.md) - the arguments match no overload. If one of the arguments is an **Error**, that **Error** is returned instead (see [Evaluation](../../../semantics/evaluation.md#3-function-call)).


## Reference

- [Core standard](../README.md)
