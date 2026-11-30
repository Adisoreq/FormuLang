# NORMALIZE

[**Algebra**](../README.md) standard [vector function](README.md#vector-functions). Returns the unit vector: the vector with the same direction and the length `1`.

Since `algebra-1.0`.

## Overloads

### Overload 1

Signature: `NORMALIZE(vector <Array>)`

Collection template:

| # | Name |   | Base type | Extended type | Any type | Multiple | Optional |
| - | :--: | - | :-------: | :-----------: | :------: | :------: | :------: |
| 1 | vector | | Array | - | false | false | false |

Algorithm:

1. If `vector` is not a [vector](../README.md#vectors-and-matrices), returns an `OPERATION_ERROR`.
2. If an element is `null`, returns `null`.
3. Let **length** be `NORM(vector)`. If **length** is `0`, returns an `OPERATION_ERROR`: the zero vector has no direction.
4. Returns the vector of the elements `vector[k] / length`.

Examples:

| Formula | Result |
| :------ | :----- |
| `NORMALIZE([3, 4])` | `[0.6, 0.8]` |
| `NORMALIZE([0, 0, 2])` | `[0, 0, 1]` |
| `NORMALIZE([1, 1])` | `[0.7071067811865475, 0.7071067811865475]` |
| `NORMALIZE([1, null])` | `null` |
| `NORMALIZE([0, 0])` | `[OPERATION_ERROR (3)] ...` |

## Errors

- [`OPERATION_ERROR`](../../core/errors/OPERATION_ERROR.md) - `vector` is not a vector, or its length is `0` or not finite.
- [`ARGUMENT_ERROR`](../../core/errors/ARGUMENT_ERROR.md) - the arguments match no overload. If one of the arguments is an **Error**, that **Error** is returned instead (see [Evaluation](../../../semantics/evaluation.md#3-function-call)).

## Reference

- [Algebra functions](README.md)
- [`NORM`](NORM.md)
