# DET

[**Algebra**](../README.md) standard [matrix function](README.md#matrix-functions). Returns the determinant of a square matrix.

Since `algebra-1.0`. The determinant is `0` exactly when the matrix has no inverse. The absolute value of `DET([[x1, y1], [x2, y2]])` is the area of the parallelogram spanned by the vectors `[x1, y1]` and `[x2, y2]`.

## Overloads

### Overload 1

Signature: `DET(matrix <Array>)`

Collection template:

| # | Name |   | Base type | Extended type | Any type | Multiple | Optional |
| - | :--: | - | :-------: | :-----------: | :------: | :------: | :------: |
| 1 | matrix | | Array | - | false | false | false |

Algorithm:

1. If `matrix` is not a [square matrix](../README.md#vectors-and-matrices), returns an `OPERATION_ERROR`.
2. If an element is `null`, returns `null`.
3. Runs the [elimination](../README.md#elimination) of `matrix`, without a right-hand side.
4. If the matrix is **singular**, returns `0`.
5. Otherwise, returns the product of the diagonal elements of the eliminated matrix, multiplied from the first row, starting from `1` if **swaps** is even or from `-1` if it is odd.
6. If the result is not a finite number, returns an `OPERATION_ERROR`.

Examples:

| Formula | Result |
| :------ | :----- |
| `DET([[1, 2], [3, 4]])` | `-2` |
| `DET([[5]])` | `5` |
| `DET([[2, 0, 0], [0, 3, 0], [0, 0, 4]])` | `24` |
| `DET([[0, 1], [1, 0]])` | `-1` |
| `DET([[2, -3, 1], [2, 0, -1], [1, 4, 5]])` | `49` (up to rounding: `48.99999999999999`) |
| `DET([[1, 2], [2, 4]])` | `0` (singular: the second row is twice the first one) |
| `DET([[1, 2, 3], [4, 5, 6], [7, 8, 9]])` | `0` (singular) |
| `DET([[1, null], [3, 4]])` | `null` |
| `DET([[1, 2, 3], [4, 5, 6]])` | `[OPERATION_ERROR (3)] ...` (not square) |

Results are compared with a [tolerance](../../../../tests/README.md#values) in the conformance tests, so `49` and `48.99999999999999` are equal there. Round the result with [`ROUND`](../../core/functions/ROUND.md) to show it to the user.

## Errors

- [`OPERATION_ERROR`](../../core/errors/OPERATION_ERROR.md) - `matrix` is not a square matrix, or the result is not finite.
- [`ARGUMENT_ERROR`](../../core/errors/ARGUMENT_ERROR.md) - the arguments match no overload. If one of the arguments is an **Error**, that **Error** is returned instead (see [Evaluation](../../../semantics/evaluation.md#3-function-call)).

## Reference

- [Algebra functions](README.md)
- [Elimination](../README.md#elimination)
- [`INVERSE`](INVERSE.md)
- [`SOLVE`](SOLVE.md)
