# IDENTITY

[**Algebra**](../README.md) standard [construction function](README.md#construction-and-shape-functions). Returns the identity matrix: `1` on the main diagonal and `0` elsewhere.

Since `algebra-1.0`. `MATMUL(IDENTITY(n), m)` is `m` for every matrix `m` with `n` rows.

## Overloads

### Overload 1

Signature: `IDENTITY(n <Number>)`

Collection template:

| # | Name |   | Base type | Extended type | Any type | Multiple | Optional |
| - | :--: | - | :-------: | :-----------: | :------: | :------: | :------: |
| 1 | n | | Number | - | false | false | false |

Algorithm:

1. If `n` is not a whole number or is less than `1`, returns an `OPERATION_ERROR`.
2. Returns a square matrix of `n` rows in which the element in the row `i` and the column `j` is `1` if `i` and `j` are equal, and `0` otherwise.

Examples:

| Formula | Result |
| :------ | :----- |
| `IDENTITY(1)` | `[[1]]` |
| `IDENTITY(3)` | `[[1, 0, 0], [0, 1, 0], [0, 0, 1]]` |
| `IDENTITY(2) * 5` | `[[5, 0], [0, 5]]` |
| `IDENTITY(0)` | `[OPERATION_ERROR (3)] ...` |

## Errors

- [`OPERATION_ERROR`](../../core/errors/OPERATION_ERROR.md) - `n` is not a whole number or is less than `1`.
- [`ARGUMENT_ERROR`](../../core/errors/ARGUMENT_ERROR.md) - the arguments match no overload. If one of the arguments is an **Error**, that **Error** is returned instead (see [Evaluation](../../../semantics/evaluation.md#3-function-call)).

## Reference

- [Algebra functions](README.md)
- [`ZEROS`](ZEROS.md)
- [`INVERSE`](INVERSE.md)
