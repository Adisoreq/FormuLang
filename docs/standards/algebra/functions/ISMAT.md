# ISMAT

[**Algebra**](../README.md) standard [shape function](README.md#construction-and-shape-functions). Checks if a value is a matrix.

Since `algebra-1.0`. A value of any type can be checked, like with [`ISARR`](../../core/functions/ISARR.md).

## Overloads

### Overload 1

Signature: `ISMAT(value <Any>)`

Collection template:

| # | Name |   | Base type | Extended type | Any type | Multiple | Optional |
| - | :--: | - | :-------: | :-----------: | :------: | :------: | :------: |
| 1 | value | | - | - | true | false | false |

Algorithm:

- Returns `true` if `value` is a non-empty **Array** of [vectors](../README.md#vectors-and-matrices) that all have the same length (a [matrix](../README.md#vectors-and-matrices)), and `false` otherwise.

Examples:

| Formula | Result |
| :------ | :----- |
| `ISMAT([[1, 2], [3, 4]])` | `true` |
| `ISMAT([[1, 2, 3]])` | `true` (a row matrix) |
| `ISMAT([[1], [null]])` | `true` (a column matrix) |
| `ISMAT([1, 2])` | `false` (a vector) |
| `ISMAT([[1, 2], [3]])` | `false` (rows of different lengths) |
| `ISMAT([[]])` | `false` (an empty row) |
| `ISMAT([[[1]]])` | `false` (a row that is not a vector) |

## Errors

None. The argument accepts **Any type**, so an **Error** argument is received as a value (the result is `false`) and is not propagated.

## Reference

- [Algebra functions](README.md)
- [`ISVEC`](ISVEC.md)
- [`SHAPE`](SHAPE.md)
