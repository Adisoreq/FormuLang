# MATMUL

[**Algebra**](../README.md) standard [matrix function](README.md#matrix-functions). Returns the matrix product.

Since `algebra-1.0`. The operator `*` multiplies element by element ([element-wise arithmetic](../README.md#element-wise-arithmetic)); the matrix product is always `MATMUL`, like `MMULT` in spreadsheets.

## Overloads

### Overload 1

Signature: `MATMUL(a <Array>, b <Array>)`

Collection template:

| # | Name |   | Base type | Extended type | Any type | Multiple | Optional |
| - | :--: | - | :-------: | :-----------: | :------: | :------: | :------: |
| 1 | a | | Array | - | false | false | false |
| 2 | b | | Array | - | false | false | false |

Algorithm:

1. Checks the sizes. With `a` of `m` rows and `n` columns and `b` of `n` rows and `p` columns:

    | `a` | `b` | Condition | Result |
    | :-- | :-- | :-------- | :----- |
    | matrix `m × n` | matrix `n × p` | columns of `a` = rows of `b` | matrix `m × p` |
    | matrix `m × n` | vector of length `n` | columns of `a` = length of `b` | vector of length `m` (`b` is used as a column) |
    | vector of length `n` | matrix `n × p` | length of `a` = rows of `b` | vector of length `p` (`a` is used as a row) |

    Any other combination (two vectors, sizes that do not fit, an array that is neither a vector nor a matrix) returns an `OPERATION_ERROR`. The product of two vectors is [`DOT`](DOT.md).
2. If an element of `a` or `b` is `null`, returns `null`.
3. Every element of the result, in the row `i` and the column `j`, is the sum of `a[i][k] * b[k][j]` for `k` from the first to the last position, added in this order, starting from `0`.
4. If an element of the result is not a finite number, returns an `OPERATION_ERROR`.

Examples:

| Formula | Result |
| :------ | :----- |
| `MATMUL([[1, 2], [3, 4]], [[0, 1], [1, 0]])` | `[[2, 1], [4, 3]]` |
| `MATMUL([[1, 2, 3], [4, 5, 6]], [[7, 8], [9, 10], [11, 12]])` | `[[58, 64], [139, 154]]` |
| `MATMUL([[1, 2], [3, 4]], [5, 6])` | `[17, 39]` |
| `MATMUL([5, 6], [[1, 2], [3, 4]])` | `[23, 34]` |
| `MATMUL(IDENTITY(2), [[1, 2], [3, 4]])` | `[[1, 2], [3, 4]]` |
| `MATMUL([[1, null], [3, 4]], [1, 1])` | `null` |
| `MATMUL([1, 2], [3, 4])` | `[OPERATION_ERROR (3)] ...` (two vectors) |
| `MATMUL([[1, 2, 3]], [[1, 2]])` | `[OPERATION_ERROR (3)] ...` (3 columns, 1 row) |

A rotation of the point `[1, 0]` by 90° counterclockwise:

```php
$angle = RAD(90)
$rotation = [[COS($angle), -SIN($angle)], [SIN($angle), COS($angle)]]
MATMUL($rotation, [1, 0])   # [0, 1], up to rounding: [6.123233995736766e-17, 1]
```

## Errors

- [`OPERATION_ERROR`](../../core/errors/OPERATION_ERROR.md) - the arguments are not a vector or a matrix of fitting sizes, or the result is not finite.
- [`ARGUMENT_ERROR`](../../core/errors/ARGUMENT_ERROR.md) - the arguments match no overload. If one of the arguments is an **Error**, that **Error** is returned instead (see [Evaluation](../../../semantics/evaluation.md#3-function-call)).

## Reference

- [Algebra functions](README.md)
- [Element-wise arithmetic](../README.md#element-wise-arithmetic)
- [`DOT`](DOT.md)
- [`TRANSPOSE`](TRANSPOSE.md)
