# FormuLang Algebra

**FormuLang** **Algebra** standard documentation.


## Basic information

**Name**: `Algebra`

**Latest version**: `1.0`

**Identifier**: `algebra-1.0`

**Requires**: `core-1.3+`

**Description**: Extension standard for linear algebra: vectors and matrices written as plain **Array** values, element-wise arithmetic with the Core operators, and vector and matrix functions (dot and cross product, norm, matrix product, transpose, determinant, inverse, linear systems).

Changes between versions: [Algebra changelog](CHANGELOG.md).


## Vectors and matrices

Algebra adds no new types. Vectors and matrices are ordinary **Array** values, so they are written with array literals, read with `$m[i][j]`, and used with every Core array function (`MAP`, `SUM`, `LEN`, `CONCAT`, ...). This follows spreadsheets, where matrix functions work on ranges and arrays.

| Name | Definition | Example |
| :--- | :--------- | :------ |
| **Vector** | A non-empty **Array** whose every element is a **Number** or `null`. | `[1, 2, 3]` |
| **Matrix** | A non-empty **Array** of vectors (the **rows**) that all have the same length (the number of **columns**). | `[[1, 2, 3], [4, 5, 6]]` (2 rows, 3 columns) |
| **Square matrix** | A matrix with as many rows as columns. | `[[1, 2], [3, 4]]` |

Rules:

- A vector is never a matrix and a matrix is never a vector: `[1, 2, 3]` is a vector, `[[1, 2, 3]]` is a matrix with one row (a **row matrix**), `[[1], [2], [3]]` is a matrix with one column (a **column matrix**). No function converts between them implicitly; [`TRANSPOSE([$v])`](functions/TRANSPOSE.md) makes a column matrix from the vector `$v`.
- [`ISVEC`](functions/ISVEC.md) and [`ISMAT`](functions/ISMAT.md) check these definitions; [`SHAPE`](functions/SHAPE.md) returns the size.
- Rows and columns are counted from `@array_indexing`, like every array index: with `@array_indexing` = `0`, `$m[0][1]` is the element in the first row and the second column.
- A function that receives an **Array** that is not a vector or a matrix of the required size returns an `OPERATION_ERROR`. A value that is not an **Array** matches no overload (`ARGUMENT_ERROR`).

### Missing values

Algebra follows the [missing values](../core/README.md#missing-values) of `core-1.3`: one missing element makes the result unknown.

- Element-wise arithmetic gives `null` in the position of a `null` element: `[1, null] + [1, 2]` is `[2, null]`.
- A function that computes a value from the elements ([`DOT`](functions/DOT.md), [`CROSS`](functions/CROSS.md), [`NORM`](functions/NORM.md), [`NORMALIZE`](functions/NORMALIZE.md), [`MATMUL`](functions/MATMUL.md), [`TRACE`](functions/TRACE.md), [`DET`](functions/DET.md), [`INVERSE`](functions/INVERSE.md), [`SOLVE`](functions/SOLVE.md)) returns `null` if one of the elements it receives is `null`. The size is checked first: a `null` does not hide an `OPERATION_ERROR` of a wrong size.
- Functions that only move elements ([`TRANSPOSE`](functions/TRANSPOSE.md), [`COLUMN`](functions/COLUMN.md), [`SHAPE`](functions/SHAPE.md)) keep the `null` elements.


## Context structure

Algebra defines no context types, context constants or memory. Its functions are pure and work in every context type of the Core standard and of other extension standards (e.g. on the series of the **Stock** standard).


## Metadata

Algebra defines no key of the [metadata](../../core/metadata.md).


## Environment structure

### 1. Environment constants

| Constant | Type | Initial value | Description |
| :------- | :--: | :------------ | :---------- |
| `STANDARDS` | `Array` | contains `"algebra-1.0"` | The Core constant must contain the identifiers of the supported Algebra standard versions (and of the required Core standard). |

A formula checks that Algebra is supported with [`REQUIRE`](../core/procedures/REQUIRE.md):

```php
REQUIRE "algebra-1.0+"
```


## Element-wise arithmetic

Algebra adds overloads to the Core arithmetic functions [`ADD`](../core/functions/ADD.md) (`+`), [`SUB`](../core/functions/SUB.md) (`-`), [`MUL`](../core/functions/MUL.md) (`*`), [`DIV`](../core/functions/DIV.md) (`/`) and [`NEG`](../core/functions/NEG.md) (unary `-`). Following the [rule for added overloads](../README.md#overloads-added-by-extension-standards), they are checked after the Core overloads, so they only match arguments for which Core has no overload: every formula that gives a value without Algebra gives the same value with Algebra.

The operations work **element by element**, like the array operations of spreadsheets: `*` is not the matrix product (that is [`MATMUL`](functions/MATMUL.md)), and `[1, 2] * [3, 4]` is `[3, 8]`.

Let **F** be one of `ADD`, `SUB`, `MUL`, `DIV`.

### Overload A: Array and Array

Signature: `F(a <Array>, b <Array>)`

Collection template:

| # | Name |   | Base type | Extended type | Any type | Multiple | Optional |
| - | :--: | - | :-------: | :-----------: | :------: | :------: | :------: |
| 1 | a | | Array | - | false | false | false |
| 2 | b | | Array | - | false | false | false |

Algorithm:

1. If `a` and `b` have different lengths, returns an `OPERATION_ERROR`.
2. For every position `k`, from the first one, computes the element `F(a[k], b[k])`:
   - if both elements are **Arrays**, by this overload (so matrices, and arrays of any depth, are computed row by row);
   - if both elements are a **Number** or `null`, by the Core overloads of **F** (a `null` gives `null`, `DIV(1, 0)` gives an `OPERATION_ERROR`);
   - otherwise (one element is an **Array** and the other is not, or an element is of another type, e.g. a **Text**), the element is an `OPERATION_ERROR`.
3. If an element is an **Error**, returns the first such **Error**. Otherwise, returns the **Array** of the elements.

The arrays may be empty: `[] + []` is `[]`.

### Overload B: Array and scalar

Signature: `F(a <Array>, b <Number | Null>)`

Collection template:

| # | Name |   | Base type | Extended type | Any type | Multiple | Optional |
| - | :--: | - | :-------: | :-----------: | :------: | :------: | :------: |
| 1 | a | | Array | - | false | false | false |
| 2 | b | | Number, Null | - | false | false | false |

Algorithm: like overload A, with `b` in place of every element of `b`: the element at the position `k` is `F(a[k], b)`. An element of `a` that is an **Array** is computed by this overload again.

### Overload C: scalar and Array

Signature: `F(a <Number | Null>, b <Array>)`

Collection template:

| # | Name |   | Base type | Extended type | Any type | Multiple | Optional |
| - | :--: | - | :-------: | :-----------: | :------: | :------: | :------: |
| 1 | a | | Number, Null | - | false | false | false |
| 2 | b | | Array | - | false | false | false |

Algorithm: the element at the position `k` is `F(a, b[k])`, like overload B.

### Overload of `NEG`

Signature: `NEG(num <Array>)`. Operator form: `-num`.

Returns the **Array** in which every element is `NEG(num[k])`, computed like in overload A: an **Array** element by this overload, a **Number** or `null` by the Core overloads, and any other element as an `OPERATION_ERROR`. The first **Error** element is returned instead of the array.

### Examples

| Formula | Result |
| :------ | :----- |
| `[1, 2, 3] + [10, 20, 30]` | `[11, 22, 33]` |
| `[[1, 2], [3, 4]] - [[1, 1], [1, 1]]` | `[[0, 1], [2, 3]]` |
| `[1, 2] * [3, 4]` | `[3, 8]` |
| `[[1, 2], [3, 4]] * 2` | `[[2, 4], [6, 8]]` |
| `1 / [1, 2, 4]` | `[1, 0.5, 0.25]` |
| `-[1, -2]` | `[-1, 2]` |
| `[1, null] + 1` | `[2, null]` |
| `[1, 2] + null` | `[null, null]` |
| `[1, 2] + [1, 2, 3]` | `[OPERATION_ERROR (3)] ...` (different lengths) |
| `[[1, 2], [3, 4]] + [10, 20]` | `[OPERATION_ERROR (3)] ...` (a row and a number in the same position) |
| `[1, 2] / [1, 0]` | `[OPERATION_ERROR (3)] ...` (division by zero) |
| `["a"] + ["b"]` | `[OPERATION_ERROR (3)] ...` (a **Text** element) |
| `[1, 2] + "a"` | `[ARGUMENT_ERROR (6)] ...` (no overload) |

`%` ([`MOD`](../core/functions/MOD.md)) and `^` ([`POW`](../core/functions/POW.md)) have no Algebra overloads. Use [`MAP`](../core/functions/MAP.md): `MAP($v, (x) => x ^ 2)`.


## Elimination

[`DET`](functions/DET.md), [`INVERSE`](functions/INVERSE.md) and [`SOLVE`](functions/SOLVE.md) use the same algorithm: Gaussian elimination with partial pivoting. It is specified step by step, so that every implementation does the same floating-point operations in the same order and gives the same results.

Input: a square matrix **A** with `n` rows, without `null` elements, and optionally a matrix **B** with `n` rows (the right-hand side). Positions are written from `1` to `n` and do not depend on `@array_indexing`.

1. Let **scale** be the greatest absolute value of the elements of **A**. If **scale** is `0`, **A** is **singular**: stop.
2. Let **swaps** be `0`. For every column `c` from `1` to `n`:
   1. The **pivot row** `p` is the row from `c` to `n` with the greatest absolute value in the column `c`. If several rows have it, the first of them.
   2. If `|A[p][c]| <= 1e-12 * scale`, **A** is **singular**: stop.
   3. If `p` is not `c`, swaps the rows `p` and `c` of **A** (and of **B**), and adds `1` to **swaps**.
   4. For every row `r` from `c + 1` to `n`: let `f = A[r][c] / A[c][c]`; for every column `j` from `c` to `n`, `A[r][j] = A[r][j] - f * A[c][j]`; and for every column `j` of **B**, `B[r][j] = B[r][j] - f * B[c][j]`.
3. **A** is now upper triangular. When **B** is given, **back substitution** computes the solution **X** (`n` rows, as many columns as **B**): for every row `r` from `n` down to `1` and every column `j` of **B**, `X[r][j] = (B[r][j] - s) / A[r][r]`, where `s` is the sum of `A[r][k] * X[k][j]` for `k` from `r + 1` to `n`, added in this order, starting from `0`.

The threshold `1e-12 * scale` treats a matrix whose rows are equal or proportional as singular, also when rounding errors leave a tiny pivot instead of `0`. The results of the conformance tests are compared with a [tolerance](../../../tests/README.md#values), so an implementation does not have to reproduce every last bit, but it must make the same decision whether a matrix is singular.


## Built-in Functions

### 1. Construction and shape functions

| Function | Description | Return Type |
| :------- | :---------- | :---------: |
| [`ZEROS(length)`](functions/ZEROS.md) | Returns a vector of `length` zeros, or with `ZEROS(rows, columns)` a matrix of zeros. | `Array` |
| [`IDENTITY(n)`](functions/IDENTITY.md) | Returns the identity matrix with `n` rows and `n` columns. | `Array` |
| [`SHAPE(value)`](functions/SHAPE.md) | Returns `[length]` of a vector or `[rows, columns]` of a matrix. | `Array` |
| [`ISVEC(value)`](functions/ISVEC.md) | Checks if the value is a vector. | `Boolean` |
| [`ISMAT(value)`](functions/ISMAT.md) | Checks if the value is a matrix. | `Boolean` |
| [`COLUMN(matrix, index)`](functions/COLUMN.md) | Returns a column of the matrix as a vector. | `Array` |

### 2. Vector functions

| Function | Description | Return Type |
| :------- | :---------- | :---------: |
| [`DOT(a, b)`](functions/DOT.md) | Returns the dot product of two vectors of the same length. | `Number` / `Null` |
| [`CROSS(a, b)`](functions/CROSS.md) | Returns the cross product of two vectors of length 3. | `Array` / `Null` |
| [`NORM(vector)`](functions/NORM.md) | Returns the length (Euclidean norm) of the vector. | `Number` / `Null` |
| [`NORMALIZE(vector)`](functions/NORMALIZE.md) | Returns the vector with the same direction and the length `1`. | `Array` / `Null` |

### 3. Matrix functions

| Function | Description | Return Type |
| :------- | :---------- | :---------: |
| [`MATMUL(a, b)`](functions/MATMUL.md) | Returns the matrix product of two matrices, of a matrix and a vector, or of a vector and a matrix. | `Array` / `Null` |
| [`TRANSPOSE(matrix)`](functions/TRANSPOSE.md) | Returns the matrix with the rows and the columns swapped. | `Array` |
| [`TRACE(matrix)`](functions/TRACE.md) | Returns the sum of the elements on the main diagonal of a square matrix. | `Number` / `Null` |
| [`DET(matrix)`](functions/DET.md) | Returns the determinant of a square matrix. | `Number` / `Null` |
| [`INVERSE(matrix)`](functions/INVERSE.md) | Returns the inverse of a square matrix. | `Array` / `Null` |
| [`SOLVE(a, b)`](functions/SOLVE.md) | Solves the linear system `a * x = b` for a vector or a matrix `b`. | `Array` / `Null` |


## Examples

- [Algebra examples](examples/algebra_examples.md)


## Reference

- [Core standard](../core/README.md)
- [Standards](../README.md)
- [Argument collection template](../../implementation/argument_collection_template.md)
- [Missing values](../core/README.md#missing-values)
