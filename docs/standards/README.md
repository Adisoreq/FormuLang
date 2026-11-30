# Standards

**FormuLang** standards make sure that different applications execute the same formula in the same way.
Every standard defines the structure of the **environment** and the **context**, its built-in functions, procedures, types and errors.

## Standard list

Core standard

| Name | Latest version | Description |
| :--- | :------------: | :---------- |
| `core` | `1.3` | Basic mathematical, logical, text and array operations. Basis of every other extension. [[Read more]](./core/README.md) |

Extension standards

| Name | Latest version | Requires | Description |
| :--- | :------------: | :------: | :---------- |
| `stock` | `1.3` | `core-1.3+` | Market data: candles, technical indicators, candle patterns and trading strategies. [[Read more]](./stock/README.md) |
| `algebra` | `1.0` | `core-1.3+` | Linear algebra: vectors and matrices as plain arrays, element-wise arithmetic, matrix product, determinant, inverse and linear systems. [[Read more]](./algebra/README.md) |

Extension standards are independent of each other: a host application may support any of them, and a formula requires the ones it uses (e.g. `REQUIRE(["stock-1.3+", "algebra-1.0+"])`).

## Dependency tree

An arrow points from a standard to the standard it requires, with the required versions ([`REQUIRE`](core/procedures/REQUIRE.md) format). A standard has every element of the standards it requires: e.g. the Stock context types derive from the Core Iteration Context.

```mermaid
graph BT
    core["core-1.3"]
    stock["stock-1.3"]
    algebra["algebra-1.0"]

    stock -- "core-1.3+" --> core
    algebra -- "core-1.3+" --> core
```

```
core-1.3
├── stock-1.3      (requires core-1.3+)
└── algebra-1.0    (requires core-1.3+)
```

## Overloads added by extension standards

An extension standard may add overloads to the functions of the standards it requires, e.g. the [element-wise arithmetic](algebra/README.md#element-wise-arithmetic) of **Algebra** adds overloads of `ADD`, `SUB`, `MUL`, `DIV` and `NEG` for arrays.

Rules:

1. The added overloads are checked **after** the overloads of the required standard, in the order in which the extension standard lists them (see [function overloads](../implementation/argument_collection_template.md#function-overloads)).
2. An added overload may only match arguments that match no overload of the required standard. So every call that gives a value without the extension standard gives the same value with it; only a call that was an `ARGUMENT_ERROR` can give a value or another **Error**.
3. The added overloads exist only in an environment that supports the extension standard (its identifier is in `STANDARDS`).
4. The page of the function in the required standard links to the added overloads.

## Reference
- [Context](../core/context.md)
- [Environment](../core/environment.md)
