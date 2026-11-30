# ISVEC

[**Algebra**](../README.md) standard [shape function](README.md#construction-and-shape-functions). Checks if a value is a vector.

Since `algebra-1.0`. A value of any type can be checked, like with [`ISARR`](../../core/functions/ISARR.md).

## Overloads

### Overload 1

Signature: `ISVEC(value <Any>)`

Collection template:

| # | Name |   | Base type | Extended type | Any type | Multiple | Optional |
| - | :--: | - | :-------: | :-----------: | :------: | :------: | :------: |
| 1 | value | | - | - | true | false | false |

Algorithm:

- Returns `true` if `value` is a non-empty **Array** whose every element is a **Number** or `null` (a [vector](../README.md#vectors-and-matrices)), and `false` otherwise.

Examples:

| Formula | Result |
| :------ | :----- |
| `ISVEC([1, 2, 3])` | `true` |
| `ISVEC([1, null])` | `true` |
| `ISVEC([[1, 2]])` | `false` (a matrix) |
| `ISVEC([])` | `false` |
| `ISVEC([1, "2"])` | `false` |
| `ISVEC(5)` | `false` |

## Errors

None. The argument accepts **Any type**, so an **Error** argument is received as a value (the result is `false`) and is not propagated.

## Reference

- [Algebra functions](README.md)
- [`ISMAT`](ISMAT.md)
- [`ISARR`](../../core/functions/ISARR.md)
