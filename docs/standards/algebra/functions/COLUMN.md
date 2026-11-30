# COLUMN

[**Algebra**](../README.md) standard [shape function](README.md#construction-and-shape-functions). Returns one column of a matrix as a vector.

Since `algebra-1.0`. A row is read with the index operator (`$m[i]`), a column with `COLUMN($m, j)`.

## Overloads

### Overload 1

Signature: `COLUMN(matrix <Array>, index <Number>)`

Collection template:

| # | Name |   | Base type | Extended type | Any type | Multiple | Optional |
| - | :--: | - | :-------: | :-----------: | :------: | :------: | :------: |
| 1 | matrix | | Array | - | false | false | false |
| 2 | index | | Number | - | false | false | false |

Algorithm:

1. If `matrix` is not a [matrix](../README.md#vectors-and-matrices), returns an `OPERATION_ERROR`.
2. If `index` is not a whole number, or there is no column at `index`, returns an `INVALID_INDEX_ERROR`. Columns are counted from `@array_indexing`, like the elements of a row: the first column has the index `@array_indexing`.
3. Returns the vector of the elements at `index` of every row, from the first row. `null` elements are kept.

Examples (`@array_indexing` = `0`):

| Formula | Result |
| :------ | :----- |
| `COLUMN([[1, 2, 3], [4, 5, 6]], 0)` | `[1, 4]` |
| `COLUMN([[1, 2, 3], [4, 5, 6]], 2)` | `[3, 6]` |
| `COLUMN([[1, null], [3, 4]], 1)` | `[null, 4]` |
| `COLUMN([[1, 2], [3, 4]], 2)` | `[INVALID_INDEX_ERROR (7)] ...` |
| `COLUMN([1, 2], 0)` | `[OPERATION_ERROR (3)] ...` (a vector) |

With `@array_indexing` = `1`, `COLUMN([[1, 2, 3], [4, 5, 6]], 1)` is `[1, 4]`.

## Errors

- [`OPERATION_ERROR`](../../core/errors/OPERATION_ERROR.md) - `matrix` is not a matrix.
- [`INVALID_INDEX_ERROR`](../../core/errors/INVALID_INDEX_ERROR.md) - `index` is not a whole number, or there is no column at `index`.
- [`ARGUMENT_ERROR`](../../core/errors/ARGUMENT_ERROR.md) - the arguments match no overload. If one of the arguments is an **Error**, that **Error** is returned instead (see [Evaluation](../../../semantics/evaluation.md#3-function-call)).

## Reference

- [Algebra functions](README.md)
- [`TRANSPOSE`](TRANSPOSE.md)
- [`GET`](../../core/functions/GET.md)
