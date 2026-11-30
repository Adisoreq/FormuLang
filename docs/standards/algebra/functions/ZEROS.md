# ZEROS

[**Algebra**](../README.md) standard [construction function](README.md#construction-and-shape-functions). Returns a vector or a matrix of zeros.

Since `algebra-1.0`. A start for a vector or a matrix that is filled later, e.g. with [`PUT`](../../core/functions/PUT.md) or [`MAP`](../../core/functions/MAP.md).

## Overloads

### Overload 1: Vector

Signature: `ZEROS(length <Number>)`

Collection template:

| # | Name |   | Base type | Extended type | Any type | Multiple | Optional |
| - | :--: | - | :-------: | :-----------: | :------: | :------: | :------: |
| 1 | length | | Number | - | false | false | false |

Algorithm:

1. If `length` is not a whole number or is less than `1`, returns an `OPERATION_ERROR`.
2. Returns a vector of `length` elements `0`.

---

### Overload 2: Matrix

Signature: `ZEROS(rows <Number>, columns <Number>)`

Collection template:

| # | Name |   | Base type | Extended type | Any type | Multiple | Optional |
| - | :--: | - | :-------: | :-----------: | :------: | :------: | :------: |
| 1 | rows | | Number | - | false | false | false |
| 2 | columns | | Number | - | false | false | false |

Algorithm:

1. If `rows` or `columns` is not a whole number or is less than `1`, returns an `OPERATION_ERROR`.
2. Returns a matrix of `rows` rows, each of `columns` elements `0`.

Examples:

| Formula | Result |
| :------ | :----- |
| `ZEROS(3)` | `[0, 0, 0]` |
| `ZEROS(2, 3)` | `[[0, 0, 0], [0, 0, 0]]` |
| `ZEROS(1, 1)` | `[[0]]` |
| `ZEROS(0)` | `[OPERATION_ERROR (3)] ...` |
| `ZEROS(2.5)` | `[OPERATION_ERROR (3)] ...` |

## Errors

- [`OPERATION_ERROR`](../../core/errors/OPERATION_ERROR.md) - a size is not a whole number or is less than `1`.
- [`ARGUMENT_ERROR`](../../core/errors/ARGUMENT_ERROR.md) - the arguments match no overload. If one of the arguments is an **Error**, that **Error** is returned instead (see [Evaluation](../../../semantics/evaluation.md#3-function-call)).

## Reference

- [Algebra functions](README.md)
- [`IDENTITY`](IDENTITY.md)
