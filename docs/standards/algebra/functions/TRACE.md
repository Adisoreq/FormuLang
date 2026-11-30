# TRACE

[**Algebra**](../README.md) standard [matrix function](README.md#matrix-functions). Returns the trace of a square matrix: the sum of the elements on its main diagonal.

Since `algebra-1.0`.

## Overloads

### Overload 1

Signature: `TRACE(matrix <Array>)`

Collection template:

| # | Name |   | Base type | Extended type | Any type | Multiple | Optional |
| - | :--: | - | :-------: | :-----------: | :------: | :------: | :------: |
| 1 | matrix | | Array | - | false | false | false |

Algorithm:

1. If `matrix` is not a [square matrix](../README.md#vectors-and-matrices), returns an `OPERATION_ERROR`.
2. If an element of `matrix` is `null`, returns `null`, like every Algebra function that computes a value ([missing values](../README.md#missing-values)), also when the `null` is not on the diagonal.
3. Returns the sum of the elements in the row `i` and the column `i`, for every `i` from the first row, starting from `0`.
4. If the result is not a finite number, returns an `OPERATION_ERROR`.

Examples:

| Formula | Result |
| :------ | :----- |
| `TRACE([[1, 2], [3, 4]])` | `5` |
| `TRACE(IDENTITY(3))` | `3` |
| `TRACE([[7]])` | `7` |
| `TRACE([[null, 2], [3, 4]])` | `null` |
| `TRACE([[1, 2, 3], [4, 5, 6]])` | `[OPERATION_ERROR (3)] ...` (not square) |

## Errors

- [`OPERATION_ERROR`](../../core/errors/OPERATION_ERROR.md) - `matrix` is not a square matrix, or the result is not finite.
- [`ARGUMENT_ERROR`](../../core/errors/ARGUMENT_ERROR.md) - the arguments match no overload. If one of the arguments is an **Error**, that **Error** is returned instead (see [Evaluation](../../../semantics/evaluation.md#3-function-call)).

## Reference

- [Algebra functions](README.md)
- [`DET`](DET.md)
