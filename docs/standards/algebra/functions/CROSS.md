# CROSS

[**Algebra**](../README.md) standard [vector function](README.md#vector-functions). Returns the cross product of two vectors of length 3.

Since `algebra-1.0`. The cross product is perpendicular to both vectors, and its length is the area of the parallelogram they span.

## Overloads

### Overload 1

Signature: `CROSS(a <Array>, b <Array>)`

Collection template:

| # | Name |   | Base type | Extended type | Any type | Multiple | Optional |
| - | :--: | - | :-------: | :-----------: | :------: | :------: | :------: |
| 1 | a | | Array | - | false | false | false |
| 2 | b | | Array | - | false | false | false |

Algorithm:

1. If `a` or `b` is not a [vector](../README.md#vectors-and-matrices) of length `3`, returns an `OPERATION_ERROR`.
2. If an element of `a` or `b` is `null`, returns `null`.
3. With the elements `[a1, a2, a3]` and `[b1, b2, b3]`, returns `[a2 * b3 - a3 * b2, a3 * b1 - a1 * b3, a1 * b2 - a2 * b1]`.
4. If an element of the result is not a finite number, returns an `OPERATION_ERROR`.

Examples:

| Formula | Result |
| :------ | :----- |
| `CROSS([1, 0, 0], [0, 1, 0])` | `[0, 0, 1]` |
| `CROSS([0, 1, 0], [1, 0, 0])` | `[0, 0, -1]` |
| `CROSS([1, 2, 3], [4, 5, 6])` | `[-3, 6, -3]` |
| `CROSS([1, 2, 3], [2, 4, 6])` | `[0, 0, 0]` (parallel) |
| `CROSS([1, null, 0], [0, 1, 0])` | `null` |
| `CROSS([1, 0], [0, 1])` | `[OPERATION_ERROR (3)] ...` |

The cross product of 2-D vectors is not defined; the signed area of the parallelogram of `[x1, y1]` and `[x2, y2]` is `DET([[x1, y1], [x2, y2]])`.

## Errors

- [`OPERATION_ERROR`](../../core/errors/OPERATION_ERROR.md) - an argument is not a vector of length 3, or the result is not finite.
- [`ARGUMENT_ERROR`](../../core/errors/ARGUMENT_ERROR.md) - the arguments match no overload. If one of the arguments is an **Error**, that **Error** is returned instead (see [Evaluation](../../../semantics/evaluation.md#3-function-call)).

## Reference

- [Algebra functions](README.md)
- [`DOT`](DOT.md)
- [`DET`](DET.md)
