# DOT

[**Algebra**](../README.md) standard [vector function](README.md#vector-functions). Returns the dot product (scalar product) of two vectors.

Since `algebra-1.0`. The dot product is the sum of the products of the elements in the same positions. It is `0` for perpendicular vectors, and `DOT($v, $v)` is the square of the length of `$v`.

## Overloads

### Overload 1

Signature: `DOT(a <Array>, b <Array>)`

Collection template:

| # | Name |   | Base type | Extended type | Any type | Multiple | Optional |
| - | :--: | - | :-------: | :-----------: | :------: | :------: | :------: |
| 1 | a | | Array | - | false | false | false |
| 2 | b | | Array | - | false | false | false |

Algorithm:

1. If `a` or `b` is not a [vector](../README.md#vectors-and-matrices), or their lengths are different, returns an `OPERATION_ERROR`.
2. If an element of `a` or `b` is `null`, returns `null`.
3. Returns the sum of `a[k] * b[k]` for every position `k`, added from the first position, starting from `0`.
4. If the result is not a finite number, returns an `OPERATION_ERROR`.

Examples:

| Formula | Result |
| :------ | :----- |
| `DOT([1, 2, 3], [4, 5, 6])` | `32` |
| `DOT([1, 0], [0, 1])` | `0` (perpendicular) |
| `DOT([3, 4], [3, 4])` | `25` |
| `DOT([1, null], [1, 2])` | `null` |
| `DOT([1, 2], [1, 2, 3])` | `[OPERATION_ERROR (3)] ...` |

`DOT(a, b)` is `SUM(a * b)` for vectors without `null` elements.

## Errors

- [`OPERATION_ERROR`](../../core/errors/OPERATION_ERROR.md) - an argument is not a vector, the lengths are different, or the result is not a finite number.
- [`ARGUMENT_ERROR`](../../core/errors/ARGUMENT_ERROR.md) - the arguments match no overload. If one of the arguments is an **Error**, that **Error** is returned instead (see [Evaluation](../../../semantics/evaluation.md#3-function-call)).

## Reference

- [Algebra functions](README.md)
- [`CROSS`](CROSS.md)
- [`NORM`](NORM.md)
- [`MATMUL`](MATMUL.md)
