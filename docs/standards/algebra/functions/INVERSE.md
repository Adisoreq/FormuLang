# INVERSE

[**Algebra**](../README.md) standard [matrix function](README.md#matrix-functions). Returns the inverse of a square matrix.

Since `algebra-1.0`. `MATMUL(m, INVERSE(m))` is `IDENTITY(n)`, up to rounding. To solve a linear system, [`SOLVE(a, b)`](SOLVE.md) is more accurate than `MATMUL(INVERSE(a), b)`.

## Overloads

### Overload 1

Signature: `INVERSE(matrix <Array>)`

Collection template:

| # | Name |   | Base type | Extended type | Any type | Multiple | Optional |
| - | :--: | - | :-------: | :-----------: | :------: | :------: | :------: |
| 1 | matrix | | Array | - | false | false | false |

Algorithm:

1. If `matrix` is not a [square matrix](../README.md#vectors-and-matrices), returns an `OPERATION_ERROR`.
2. If an element is `null`, returns `null`.
3. Returns `SOLVE(matrix, IDENTITY(n))`, where `n` is the number of rows: the [elimination](../README.md#elimination) with the identity matrix as the right-hand side, and the back substitution.
4. If the matrix is **singular**, returns an `OPERATION_ERROR`. If an element of the result is not a finite number, returns an `OPERATION_ERROR`.

Examples:

| Formula | Result |
| :------ | :----- |
| `INVERSE([[4, 7], [2, 6]])` | `[[0.6, -0.7], [-0.2, 0.4]]` |
| `INVERSE([[1, 2], [3, 4]])` | `[[-2, 1], [1.5, -0.5]]` |
| `INVERSE([[2, 0], [0, 4]])` | `[[0.5, 0], [0, 0.25]]` |
| `INVERSE([[1, 1, 0], [0, 1, 1], [1, 0, 1]])` | `[[0.5, -0.5, 0.5], [0.5, 0.5, -0.5], [-0.5, 0.5, 0.5]]` |
| `INVERSE([[1, null], [3, 4]])` | `null` |
| `INVERSE([[1, 2], [2, 4]])` | `[OPERATION_ERROR (3)] ...` (singular) |

The results are shown without rounding errors; e.g. the first one is `[[0.6000000000000001, -0.7000000000000001], [-0.2, 0.4]]` with the floating-point numbers of the [elimination](../README.md#elimination).

## Errors

- [`OPERATION_ERROR`](../../core/errors/OPERATION_ERROR.md) - `matrix` is not a square matrix, it is singular, or the result is not finite.
- [`ARGUMENT_ERROR`](../../core/errors/ARGUMENT_ERROR.md) - the arguments match no overload. If one of the arguments is an **Error**, that **Error** is returned instead (see [Evaluation](../../../semantics/evaluation.md#3-function-call)).

## Reference

- [Algebra functions](README.md)
- [Elimination](../README.md#elimination)
- [`SOLVE`](SOLVE.md)
- [`DET`](DET.md)
