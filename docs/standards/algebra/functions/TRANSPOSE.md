# TRANSPOSE

[**Algebra**](../README.md) standard [matrix function](README.md#matrix-functions). Returns the transpose of a matrix: the rows become the columns.

Since `algebra-1.0`.

## Overloads

### Overload 1

Signature: `TRANSPOSE(matrix <Array>)`

Collection template:

| # | Name |   | Base type | Extended type | Any type | Multiple | Optional |
| - | :--: | - | :-------: | :-----------: | :------: | :------: | :------: |
| 1 | matrix | | Array | - | false | false | false |

Algorithm:

1. If `matrix` is not a [matrix](../README.md#vectors-and-matrices), returns an `OPERATION_ERROR`. A vector is not a matrix: write `[$v]` for a row matrix.
2. With `m` rows and `n` columns, returns the matrix of `n` rows and `m` columns in which the element in the row `j` and the column `i` is the element of `matrix` in the row `i` and the column `j`. `null` elements are kept.

Examples:

| Formula | Result |
| :------ | :----- |
| `TRANSPOSE([[1, 2, 3], [4, 5, 6]])` | `[[1, 4], [2, 5], [3, 6]]` |
| `TRANSPOSE([[1, 2], [3, 4]])` | `[[1, 3], [2, 4]]` |
| `TRANSPOSE([[1, 2, 3]])` | `[[1], [2], [3]]` (a row matrix becomes a column matrix) |
| `TRANSPOSE([[1, null]])` | `[[1], [null]]` |
| `TRANSPOSE([1, 2, 3])` | `[OPERATION_ERROR (3)] ...` (a vector) |

## Errors

- [`OPERATION_ERROR`](../../core/errors/OPERATION_ERROR.md) - `matrix` is not a matrix.
- [`ARGUMENT_ERROR`](../../core/errors/ARGUMENT_ERROR.md) - the arguments match no overload. If one of the arguments is an **Error**, that **Error** is returned instead (see [Evaluation](../../../semantics/evaluation.md#3-function-call)).

## Reference

- [Algebra functions](README.md)
- [`COLUMN`](COLUMN.md)
- [`MATMUL`](MATMUL.md)
