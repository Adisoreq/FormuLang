# SOLVE

[**Algebra**](../README.md) standard [matrix function](README.md#matrix-functions). Solves a system of linear equations.

Since `algebra-1.0`. `SOLVE(a, b)` returns `x` such that `MATMUL(a, x)` is `b`, up to rounding. The system

```
2x +  y = 3
 x + 3y = 5
```

is `SOLVE([[2, 1], [1, 3]], [3, 5])`, and its solution is `[0.8, 1.4]`: `x = 0.8`, `y = 1.4`.

## Overloads

### Overload 1

Signature: `SOLVE(a <Array>, b <Array>)`

Collection template:

| # | Name |   | Base type | Extended type | Any type | Multiple | Optional |
| - | :--: | - | :-------: | :-----------: | :------: | :------: | :------: |
| 1 | a | | Array | - | false | false | false |
| 2 | b | | Array | - | false | false | false |

Algorithm:

1. If `a` is not a [square matrix](../README.md#vectors-and-matrices) of `n` rows, returns an `OPERATION_ERROR`.
2. If `b` is a vector of length `n`, it is one right-hand side: the result is a vector of length `n`. If `b` is a matrix of `n` rows, every column is a right-hand side: the result is a matrix of the same size as `b`. Otherwise, returns an `OPERATION_ERROR`.
3. If an element of `a` or `b` is `null`, returns `null`.
4. Runs the [elimination](../README.md#elimination) of `a` with `b` as the right-hand side (a vector `b` as a matrix of one column), and the back substitution.
5. If `a` is **singular**, returns an `OPERATION_ERROR`: the system has no solution or infinitely many solutions. If an element of the result is not a finite number, returns an `OPERATION_ERROR`.

Examples:

| Formula | Result |
| :------ | :----- |
| `SOLVE([[2, 1], [1, 3]], [3, 5])` | `[0.8, 1.4]` |
| `SOLVE([[1, 1, 1], [0, 2, 5], [2, 5, -1]], [6, -4, 27])` | `[5, 3, -2]` |
| `SOLVE([[0, 2], [3, 0]], [4, 9])` | `[3, 2]` (the rows are swapped by the elimination) |
| `SOLVE([[2, 1], [1, 3]], [[3, 1], [5, 0]])` | `[[0.8, 0.6], [1.4, -0.2]]` (two right-hand sides) |
| `SOLVE([[2, 1], [1, 3]], [3, null])` | `null` |
| `SOLVE([[1, 2], [2, 4]], [1, 2])` | `[OPERATION_ERROR (3)] ...` (singular) |
| `SOLVE([[2, 1], [1, 3]], [1, 2, 3])` | `[OPERATION_ERROR (3)] ...` (3 elements, 2 rows) |

## Errors

- [`OPERATION_ERROR`](../../core/errors/OPERATION_ERROR.md) - `a` is not a square matrix, `b` does not fit `a`, `a` is singular, or the result is not finite.
- [`ARGUMENT_ERROR`](../../core/errors/ARGUMENT_ERROR.md) - the arguments match no overload. If one of the arguments is an **Error**, that **Error** is returned instead (see [Evaluation](../../../semantics/evaluation.md#3-function-call)).

## Reference

- [Algebra functions](README.md)
- [Elimination](../README.md#elimination)
- [`INVERSE`](INVERSE.md)
- [`MATMUL`](MATMUL.md)
