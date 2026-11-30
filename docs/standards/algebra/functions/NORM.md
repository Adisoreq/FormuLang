# NORM

[**Algebra**](../README.md) standard [vector function](README.md#vector-functions). Returns the length (Euclidean norm) of a vector.

Since `algebra-1.0`. `NORM($b - $a)` is the distance between the points `$a` and `$b`.

## Overloads

### Overload 1

Signature: `NORM(vector <Array>)`

Collection template:

| # | Name |   | Base type | Extended type | Any type | Multiple | Optional |
| - | :--: | - | :-------: | :-----------: | :------: | :------: | :------: |
| 1 | vector | | Array | - | false | false | false |

Algorithm:

1. If `vector` is not a [vector](../README.md#vectors-and-matrices), returns an `OPERATION_ERROR`.
2. If an element is `null`, returns `null`.
3. Returns the square root of `DOT(vector, vector)` (the sum of the squares of the elements, added from the first one).
4. If the result is not a finite number, returns an `OPERATION_ERROR`.

Examples:

| Formula | Result |
| :------ | :----- |
| `NORM([3, 4])` | `5` |
| `NORM([1, 2, 2])` | `3` |
| `NORM([0, 0])` | `0` |
| `NORM([-5])` | `5` |
| `NORM([3, null])` | `null` |
| `NORM([10, 4] - [2.5, -2])` | `9.604686356149273` (the distance between two points) |
| `NORM([[1, 2]])` | `[OPERATION_ERROR (3)] ...` (a matrix) |

## Errors

- [`OPERATION_ERROR`](../../core/errors/OPERATION_ERROR.md) - `vector` is not a vector, or the result is not finite.
- [`ARGUMENT_ERROR`](../../core/errors/ARGUMENT_ERROR.md) - the arguments match no overload. If one of the arguments is an **Error**, that **Error** is returned instead (see [Evaluation](../../../semantics/evaluation.md#3-function-call)).

## Reference

- [Algebra functions](README.md)
- [`NORMALIZE`](NORMALIZE.md)
- [`DOT`](DOT.md)
