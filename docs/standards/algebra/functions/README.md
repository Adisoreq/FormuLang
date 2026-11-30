# Algebra functions

Functions of the [**Algebra**](../README.md) standard. Vectors and matrices are plain **Array** values: see [Vectors and matrices](../README.md#vectors-and-matrices). The element-wise overloads of `+`, `-`, `*`, `/` and unary `-` are described in [Element-wise arithmetic](../README.md#element-wise-arithmetic).

Common rules:

- An argument that is not an **Array** matches no overload (`ARGUMENT_ERROR`). An **Array** that is not a vector or a matrix of the required size is an `OPERATION_ERROR`.
- A function that computes a value from the elements returns `null` if one of them is `null` ([missing values](../README.md#missing-values)). The size is checked first.
- A result that is not a finite number is an `OPERATION_ERROR`, like in the Core arithmetic.
- Sums are added from the first element to the last one, starting from `0`, so that every implementation gives the same floating-point result.

## Construction and shape functions

| Function | Description | Return Type |
| :------- | :---------- | :---------: |
| [`ZEROS(length)`](ZEROS.md) | Returns a vector of `length` zeros, or with `ZEROS(rows, columns)` a matrix of zeros. | `Array` |
| [`IDENTITY(n)`](IDENTITY.md) | Returns the identity matrix with `n` rows and `n` columns. | `Array` |
| [`SHAPE(value)`](SHAPE.md) | Returns `[length]` of a vector or `[rows, columns]` of a matrix. | `Array` |
| [`ISVEC(value)`](ISVEC.md) | Checks if the value is a vector. | `Boolean` |
| [`ISMAT(value)`](ISMAT.md) | Checks if the value is a matrix. | `Boolean` |
| [`COLUMN(matrix, index)`](COLUMN.md) | Returns a column of the matrix as a vector. Follows `@array_indexing`. | `Array` |

## Vector functions

| Function | Description | Return Type |
| :------- | :---------- | :---------: |
| [`DOT(a, b)`](DOT.md) | Returns the dot product of two vectors of the same length. | `Number` / `Null` |
| [`CROSS(a, b)`](CROSS.md) | Returns the cross product of two vectors of length 3. | `Array` / `Null` |
| [`NORM(vector)`](NORM.md) | Returns the length (Euclidean norm) of the vector. | `Number` / `Null` |
| [`NORMALIZE(vector)`](NORMALIZE.md) | Returns the vector with the same direction and the length `1`. | `Array` / `Null` |

## Matrix functions

| Function | Description | Return Type |
| :------- | :---------- | :---------: |
| [`MATMUL(a, b)`](MATMUL.md) | Returns the matrix product of two matrices, of a matrix and a vector, or of a vector and a matrix. | `Array` / `Null` |
| [`TRANSPOSE(matrix)`](TRANSPOSE.md) | Returns the matrix with the rows and the columns swapped. | `Array` |
| [`TRACE(matrix)`](TRACE.md) | Returns the sum of the elements on the main diagonal of a square matrix. | `Number` / `Null` |
| [`DET(matrix)`](DET.md) | Returns the determinant of a square matrix. | `Number` / `Null` |
| [`INVERSE(matrix)`](INVERSE.md) | Returns the inverse of a square matrix. | `Array` / `Null` |
| [`SOLVE(a, b)`](SOLVE.md) | Solves the linear system `a * x = b` for a vector or a matrix `b`. | `Array` / `Null` |

## Reference

- [Algebra standard](../README.md)
- [Core functions](../../core/functions/README.md)
