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
| `units` | `1.0` | `core-1.3+` | Physical quantities: unit literals (`250cm`, `100km/h`), conversions, dimensions carried through arithmetic, temperatures and custom units of the host application. [[Read more]](./units/README.md) |

Extension standards are independent of each other: a host application may support any of them, and a formula requires the ones it uses (e.g. `REQUIRE(["stock-1.3+", "units-1.0+"])`).

## Dependency tree

An arrow points from a standard to the standard it requires, with the required versions ([`REQUIRE`](core/procedures/REQUIRE.md) format). A standard has every element of the standards it requires: e.g. the Stock context types derive from the Core Iteration Context.

```mermaid
graph BT
    core["core-1.3"]
    stock["stock-1.3"]
    algebra["algebra-1.0"]
    units["units-1.0"]

    stock -- "core-1.3+" --> core
    algebra -- "core-1.3+" --> core
    units -- "core-1.3+" --> core
```

```
core-1.3
├── stock-1.3      (requires core-1.3+)
├── algebra-1.0    (requires core-1.3+)
└── units-1.0      (requires core-1.3+)
```

## Overloads added by extension standards

An extension standard may add overloads to the functions of the standards it requires, e.g. the [element-wise arithmetic](algebra/README.md#element-wise-arithmetic) of **Algebra** adds overloads of `ADD`, `SUB`, `MUL`, `DIV` and `NEG` for arrays.

Rules:

1. The added overloads are checked **after** the overloads of the required standard, in the order in which the extension standard lists them (see [function overloads](../implementation/argument_collection_template.md#function-overloads)).
2. An added overload may only match arguments that match no overload of the required standard. So every call that gives a value without the extension standard gives the same value with it; only a call that was an `ARGUMENT_ERROR` can give a value or another **Error**.
3. The added overloads exist only in an environment that supports the extension standard (its identifier is in `STANDARDS`).
4. The page of the function in the required standard links to the added overloads.

## Syntax added by extension standards

An extension standard may also give a meaning to a sequence of characters that has none in the standards it requires, e.g. the [unit literals](units/README.md#unit-literals) of **Units** (`250cm`, a number directly followed by a letter).

Rules:

1. The added syntax may only cover formulas that give no value without the extension standard: a **syntax error**, or an **Error** of the evaluation. So every formula that gives a value without the extension standard gives the same value with it, like for the [added overloads](#overloads-added-by-extension-standards).
2. The added syntax is a part of the [tokenization](../semantics/tokenization.md) or of the [parsing](core/semantics/parsing.md) only in an environment that supports the extension standard (its identifier is in `STANDARDS`). The tokenization and the parsing therefore depend on `STANDARDS`, which the host application sets before the execution.
3. The added syntax is translated into calls of functions (e.g. `250cm` into `QTY(250, "cm")`), so it adds no new kind of node to the expression tree.
4. The added syntax is reserved: a later version of a required standard does not give the same characters another meaning. E.g. Core will not use a number directly followed by a letter for an implicit multiplication (`2x`), and a Core procedure with 3 or more arguments must accept a unit literal as one argument.
5. A host application without the extension standard reports the added syntax as a **syntax error**, before a `REQUIRE` of the formula is executed. The message of the error should name the standard that is required (see [Messages of the parsing errors](core/semantics/warnings.md#messages-of-the-parsing-errors)).
6. The pages of the tokenization and the parsing link to the added syntax.

## Reference
- [Context](../core/context.md)
- [Environment](../core/environment.md)
