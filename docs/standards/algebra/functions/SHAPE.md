# SHAPE

[**Algebra**](../README.md) standard [shape function](README.md#construction-and-shape-functions). Returns the size of a vector or a matrix.

Since `algebra-1.0`.

## Overloads

### Overload 1

Signature: `SHAPE(value <Array>)`

Collection template:

| # | Name |   | Base type | Extended type | Any type | Multiple | Optional |
| - | :--: | - | :-------: | :-----------: | :------: | :------: | :------: |
| 1 | value | | Array | - | false | false | false |

Algorithm:

1. If `value` is a [vector](../README.md#vectors-and-matrices), returns `[length]`: an **Array** with its number of elements.
2. If `value` is a [matrix](../README.md#vectors-and-matrices), returns `[rows, columns]`.
3. Otherwise (an empty array, rows of different lengths, or an element of another type), returns an `OPERATION_ERROR`.

`null` elements are allowed, like in every vector and matrix.

Examples:

| Formula | Result |
| :------ | :----- |
| `SHAPE([1, 2, 3])` | `[3]` |
| `SHAPE([[1, 2, 3], [4, 5, 6]])` | `[2, 3]` |
| `SHAPE([[1], [2]])` | `[2, 1]` |
| `SHAPE([1, null])` | `[2]` |
| `SHAPE([])` | `[OPERATION_ERROR (3)] ...` |
| `SHAPE([[1, 2], [3]])` | `[OPERATION_ERROR (3)] ...` |
| `SHAPE(["a"])` | `[OPERATION_ERROR (3)] ...` |

A formula that checks the size of a square matrix (`@array_indexing` = `0`):

```php
$size = SHAPE($m)
LEN($size) == 2 && $size[0] == $size[1]
```

## Errors

- [`OPERATION_ERROR`](../../core/errors/OPERATION_ERROR.md) - `value` is neither a vector nor a matrix.
- [`ARGUMENT_ERROR`](../../core/errors/ARGUMENT_ERROR.md) - the arguments match no overload. If one of the arguments is an **Error**, that **Error** is returned instead (see [Evaluation](../../../semantics/evaluation.md#3-function-call)).

## Reference

- [Algebra functions](README.md)
- [`ISVEC`](ISVEC.md)
- [`ISMAT`](ISMAT.md)
- [`LEN`](../../core/functions/LEN.md)
