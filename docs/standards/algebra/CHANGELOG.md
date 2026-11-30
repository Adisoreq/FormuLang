# Algebra changelog

Changes of the [**Algebra**](README.md) standard.

## 1.0

Identifier: `algebra-1.0`. Requires `core-1.3+`. `STANDARDS` contains `algebra-1.0`.

The first version. A formula whose result is a value without Algebra gives the same value with Algebra: the [element-wise overloads](README.md#element-wise-arithmetic) of the Core arithmetic only match arguments that were an `ARGUMENT_ERROR` before (see [Overloads added by extension standards](../README.md#overloads-added-by-extension-standards)).

### Added
- [Vectors and matrices](README.md#vectors-and-matrices) as plain **Array** values: a vector is a non-empty **Array** of **Number** or `null` elements, a matrix is a non-empty **Array** of rows of the same length. No new types.
- [Element-wise arithmetic](README.md#element-wise-arithmetic): overloads of [`ADD`](../core/functions/ADD.md), [`SUB`](../core/functions/SUB.md), [`MUL`](../core/functions/MUL.md), [`DIV`](../core/functions/DIV.md) and [`NEG`](../core/functions/NEG.md) for two arrays of the same shape, and for an array and a **Number** (or `null`). `*` is the element-wise product; the matrix product is [`MATMUL`](functions/MATMUL.md).
- [Elimination](README.md#elimination): one Gaussian elimination with partial pivoting, specified step by step, for `DET`, `INVERSE` and `SOLVE`.
- Construction and shape functions: [`ZEROS`](functions/ZEROS.md), [`IDENTITY`](functions/IDENTITY.md), [`SHAPE`](functions/SHAPE.md), [`ISVEC`](functions/ISVEC.md), [`ISMAT`](functions/ISMAT.md), [`COLUMN`](functions/COLUMN.md).
- Vector functions: [`DOT`](functions/DOT.md), [`CROSS`](functions/CROSS.md), [`NORM`](functions/NORM.md), [`NORMALIZE`](functions/NORMALIZE.md).
- Matrix functions: [`MATMUL`](functions/MATMUL.md), [`TRANSPOSE`](functions/TRANSPOSE.md), [`TRACE`](functions/TRACE.md), [`DET`](functions/DET.md), [`INVERSE`](functions/INVERSE.md), [`SOLVE`](functions/SOLVE.md).
- [Examples](examples/algebra_examples.md).

### Not included
- Decompositions (LU, QR), eigenvalues and the rank: their results depend on more floating-point choices than the elimination, which makes identical results of different implementations harder to specify.
- Element-wise `%` and `^`: use `MAP`.
- Extended types for points, figures and transformations (the former **Geometry** draft): 2-D and 3-D points are vectors, and transformations are matrices.
