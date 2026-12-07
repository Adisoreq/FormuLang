# FormuLang Units

**FormuLang** **Units** standard documentation.


## Basic information

**Name**: `Units`

**Latest version**: `1.0`

**Identifier**: `units-1.0`

**Requires**: `core-1.3+`

**Description**: Extension standard for physical quantities: numbers with units of measure, written as literals (`250cm`, `100km/h`) or with [`QTY`](functions/QTY.md). Quantities are converted automatically in arithmetic and comparisons, carry their dimension through `*` and `/` (`100km / 2h` is `50km/h`), and are converted explicitly with [`CONVERT`](functions/CONVERT.md). The host application may add its own units.

Changes between versions: [Units changelog](CHANGELOG.md).


## Quantities

A **quantity** is a number with a unit: a value of the extended type [`Units.Quantity`](types/Quantity.md), an **Object** with two keys:

| Key | Type | Description |
| :-- | :--: | :---------- |
| `value` | `Number` | The number, in the unit `unit`. |
| `unit` | `Text` | The unit, as a [unit expression](#unit-expressions) in the [canonical form](#canonical-form), e.g. `"cm"`, `"km/h"`, `"kg*m/s^2"`. |

```php
$a = 250cm          # [Units.Quantity] { value: 250, unit: "cm" }
$a.value            # 250
$a + 5m             # 750cm
CONVERT($a, "in")   # 98.42519685039372in
```

Rules:

- A quantity always has a **dimension** other than the dimension of a plain number. A computation whose result has no dimension (e.g. `2m / 50cm`) returns a **Number** (`4`), not a quantity: see [Dimensionless results](#dimensionless-results).
- The `value` of a quantity is always a finite number. A computation whose result is not finite returns an `OPERATION_ERROR`, like the Core arithmetic.
- A quantity is created only by a [unit literal](#unit-literals), by [`QTY`](functions/QTY.md) or by the functions and operators of this standard. An object literal `{ value: 5, unit: "m" }` is an ordinary **Object**, not a quantity: it has no extended type.
- A quantity is an **Object**, so the Core functions for objects work with it: `$q.value`, `$q.unit`, `ISOBJ(5m)` is `true`.

In this documentation, a quantity result is written like a unit literal: `750cm` is the quantity `{ value: 750, unit: "cm" }`. A unit that starts with `1/` is written after a space: `0.25 1/s` is `{ value: 0.25, unit: "1/s" }`.

### Missing values

Units follows the [missing values](../core/README.md#missing-values) of `core-1.3`: `null` is a quantity that is not known.

- Arithmetic with `null` gives `null`: `5m + null` is `null`, `null * 2m` is `null`.
- Comparisons with `null` give `false`: `null > 1m` is `false`.
- [`MIN`, `MAX`, `SUM`, `AVG`](#aggregates) of an array with a `null` element give `null`.
- [`QTY(null, "m")`](functions/QTY.md) and [`CONVERT(null, "m")`](functions/CONVERT.md) give `null`.


## Dimensions

Every unit has a **dimension**: the exponents of the **base dimensions**. Two quantities can be added, subtracted, compared and converted into each other only if their dimensions are equal.

| Base dimension | Coherent unit | Example units |
| :------------- | :-----------: | :------------ |
| `length` | `m` | `m`, `km`, `in`, `mi` |
| `mass` | `kg` | `g`, `kg`, `t`, `lb` |
| `time` | `s` | `s`, `min`, `h`, `d` |
| `current` | `A` | `A`, `mA` |
| `temperature` | `K` | `K`, `C`, `F` |
| `amount` | `mol` | `mol`, `mmol` |
| `luminosity` | `cd` | `cd` |
| `data` | `bit` | `bit`, `B`, `kB`, `MiB` |

Examples: `km/h` has the dimension `length^1 time^-1`, `N` (newton) has `mass^1 length^1 time^-2`, `kWh` has `mass^1 length^2 time^-2`, the same as `J`, so `1kWh` can be converted to `J`.

A [custom unit](#custom-units) of the host application may introduce a new base dimension (e.g. `EUR` or `pallet`), named by its symbol.

A plain **Number** has no dimension (all exponents are `0`).


## Units

The **built-in units** are listed in the [unit catalog](catalog.md). Every unit has:

| Property | Description |
| :------- | :---------- |
| Symbol | Letters only, case-sensitive: `m`, `km`, `Pa`, `kWh`. |
| Dimension | The exponents of the base dimensions. |
| Coefficient | A **Number**: the size of the unit in the coherent units of its dimension, without the decimal exponent. |
| Decimal exponent | A whole number `k`: the size of the unit is `coefficient * 10^k`. Kept apart from the coefficient so that the SI prefixes change only the exponent (`cm` to `m` is a division by `100`, exactly). |
| Offset | `0` for every unit except `C` (`273.15`) and `F` (`459.67`). See [Temperatures](#temperatures). |
| Prefixes | Whether the unit accepts the [prefixes](catalog.md#prefixes): `km`, `mg`, `kWh`, `MiB`. |

### Symbol resolution

A symbol of a unit expression is resolved in this order:

1. A unit of the [catalog](catalog.md) with exactly this symbol.
2. A [custom unit](#custom-units) with exactly this symbol.
3. A [prefix](catalog.md#prefixes) followed by the symbol of a unit (of the catalog or a custom unit) that accepts prefixes. Prefixes with 2 letters (`da`, `Ki`, `Mi`, `Gi`, `Ti`) are tried before prefixes with 1 letter. The binary prefixes (`Ki`, `Mi`, `Gi`, `Ti`) are accepted only by the units of the `data` dimension.
4. Otherwise, the symbol is not defined: an `UNKNOWN_SYMBOL_ERROR`.

Because exact symbols come first, `min` is the minute (not a milli-inch), `cd` is the candela, `mi` is the mile, `ha` is the hectare, `Pa` is the pascal and `mph` is the mile per hour. `nm` is a nanometre, `ms` a millisecond, `dam` a decametre.

A prefixed unit has the dimension, the coefficient and the offset of its unit; the decimal exponent of an SI prefix is added to the decimal exponent of the unit (`km`: `0 + 3`), and the coefficient is multiplied by the value of a binary prefix (`KiB`: `8 * 1024`).


## Unit expressions

A **unit expression** is a **Text** that describes a unit made of symbols, e.g. `"km/h"`, `"m/s^2"`, `"kg*m/s^2"`, `"1/s"`. Unit expressions are the second argument of [`QTY`](functions/QTY.md), the target of [`CONVERT`](functions/CONVERT.md) and the `unit` key of every quantity.

```
expression  := "" | first ( ("*" | "/") factor )*
first       := "1" | factor
factor      := symbol ( "^" exponent )?
symbol      := letter ( letter )*
exponent    := "-"? digit ( digit )*
```

Rules:

- White space is ignored: `"km / h"` is `"km/h"`.
- `/` divides by the next factor only, from left to right: `"m/s/s"` is `"m/s^2"`, `"m/s*kg"` is `"m*kg/s"`.
- An exponent is a whole number other than `0`: `"m^2"`, `"s^-1"`. `"m^0"` and `"m^1.5"` are not valid.
- `"1"` may only be the first factor: `"1/s"`.
- `""` is the unit of a plain number (no dimension).
- A unit expression that does not match the pattern is an `OPERATION_ERROR`. A symbol that cannot be [resolved](#symbol-resolution) is an `UNKNOWN_SYMBOL_ERROR`.

### Canonical form

The `unit` key of a quantity is always in the **canonical form**, built from the factors of the expression:

1. Every factor gets its exponent, negated if it follows `/`.
2. Factors with the same symbol (exactly the same text, e.g. `m` and `m`, but not `m` and `cm`) are merged into the first of them, with the sum of their exponents. Factors whose exponent becomes `0` are removed.
3. The factors with a positive exponent are written in their order, joined with `*`; `symbol` for the exponent `1`, `symbol^e` otherwise. If there is none, `1` is written.
4. Every factor with a negative exponent follows, in its order, as `/symbol` or `/symbol^e` (with the exponent made positive).
5. If no factor is left, the canonical form is `""`.

| Expression | Canonical form |
| :--------- | :------------- |
| `"km / h"` | `"km/h"` |
| `"m*m"` | `"m^2"` |
| `"s^-1"` | `"1/s"` |
| `"m/s/s"` | `"m/s^2"` |
| `"kg*m*s^-2"` | `"kg*m/s^2"` |
| `"m/s*kg"` | `"m*kg/s"` |
| `"m/m"` | `""` |
| `"m/cm"` | `"m/cm"` (different symbols are not merged; see [Dimensionless results](#dimensionless-results)) |

### Offset units

`C` and `F` have an offset: `0C` is not "no temperature". They may appear in a unit expression only alone, with the exponent `1`: `"C"` is valid, `"C/s"`, `"C^2"` and `"m*F"` are an `OPERATION_ERROR`. Temperatures that are combined with other units are written in `K`: `"W/m^2/K"`.


## Conversion

Converting a value `v` from a unit expression **A** to a unit expression **B** with the same dimension. It is specified step by step, so that every implementation does the same floating-point operations in the same order.

For a unit expression, let **coefficient** be `1`, multiplied by the coefficient of every factor once for every unit of a positive exponent (e.g. twice for `^2`), and divided by it once for every unit of a negative exponent, factor by factor in the order of the canonical form. Let **exponent** be the sum of the decimal exponent of every factor multiplied by the exponent of the factor (a whole number).

1. Let `s = v + offset(A)`, where `offset(A)` is the offset of the single factor of **A** if it is an [offset unit](#offset-units), and `0` otherwise.
2. `s = (s * coefficient(A)) / coefficient(B)`.
3. Let `d = exponent(A) - exponent(B)`. If `d > 0`, `s = s * 10^d`; if `d < 0`, `s = s / 10^(-d)`. `10^n` is the floating-point number nearest to the power of ten (exact for `n <= 22`).
4. The result is `s - offset(B)`.
5. If the result is not finite, it is an `OPERATION_ERROR`.

A **difference conversion** is the same algorithm with both offsets equal to `0`. It converts a difference of two values (e.g. "10 degrees warmer"), not a point on a scale.

| Conversion | Steps | Result |
| :--------- | :---- | :----- |
| `5` from `m` to `cm` | `s = 5`, `s = (5 * 1) / 1`, `d = 0 - (-2) = 2`, `s = 5 * 100` | `500` |
| `100` from `km/h` to `m/s` | `coefficient(km/h) = 1 / 3600`, `s = 100 * (1 / 3600)`, `d = 3`, `s = s * 1000` | `27.777777777777775` |
| `20` from `C` to `F` | `s = 20 + 273.15`, `s = (293.15 * 1) / 0.5555555555555556`, `d = 0`, `s - 459.67` | `67.99999999999994` (68) |
| `20` from `C` to `F`, difference | `s = (20 * 1) / 0.5555555555555556` | `36` |

Examples in this documentation show results without rounding errors (`68F`), like the [Algebra examples](../algebra/examples/algebra_examples.md). The [conformance tests](../../../tests/README.md#values) compare numbers with a tolerance.


## Unit literals

A number directly followed by a unit, without white space, is a **unit literal**: `250cm`, `1.5kg`, `30min`, `100km/h`, `9.81m/s^2`, `2m^2`, `1e3m`. It is equivalent to the call of [`QTY`](functions/QTY.md) with the number and the unit as a **Text**: `100km/h` is `QTY(100, "km/h")`.

The literal is read by the [tokenization](../../semantics/tokenization.md) when `units-1.0` is in `STANDARDS`. The suffix is the **unit suffix** of the **Number** token:

1. In the **Number** mode, a letter that does not keep the token a valid number prefix (Core step 5.3) opens the unit suffix, instead of closing the token and opening an **Identifier** (Core step 5.5). A hexadecimal token (`0x...`) never has a unit suffix: Core step 5.5 applies.
2. If the number part ends with an exponent marker `e` or `E` that has no digits (e.g. `5e` before `m` in `5em`), the marker is the first character of the unit suffix, not of the number.
3. Within the unit suffix:
   - letters, digits and underlines are appended;
   - `/` is appended if the next character is a letter (`100km/h`);
   - `^` is appended if the next character is a digit, or `-` followed by a digit; that `-` is appended too (`2m^2`, `5s^-1`);
   - any other character (white space, `*`, `+`, `.`, `)`, ...) closes the token and is handled like in the Core **Number** mode.

The [parsing](../core/semantics/parsing.md#prefix-step) turns a **Number** token with a unit suffix into a **Function** node `QTY(number, "suffix")`, where the number part must match a [number literal](../../syntax/literals.md#3-number) pattern (otherwise a **syntax error**).

| Formula | Read as |
| :------ | :------ |
| `250cm` | `QTY(250, "cm")` |
| `-5m` | `NEG(QTY(5, "m"))` |
| `100km/h` | `QTY(100, "km/h")` |
| `100km / 2h` | `DIV(QTY(100, "km"), QTY(2, "h"))` |
| `2m^2` | `QTY(2, "m^2")` (the area of 2 square metres) |
| `(2m)^2` | `POW(QTY(2, "m"), 2)` (4 square metres) |
| `2m*3m` | `MUL(QTY(2, "m"), QTY(3, "m"))` (`*` is never a part of the suffix) |
| `5m.value` | `GET(QTY(5, "m"), "value")` |
| `1e3m` | `QTY(1e3, "m")` |
| `1_000kg` | `QTY(1000, "kg")` |
| `5 m` | a **Number** `5` and the constant `m`: a **syntax error**, like without Units |
| `0x10m` | a **syntax error**, like without Units |
| `10m/x` | `QTY(10, "m/x")`: an `UNKNOWN_SYMBOL_ERROR` if `x` is not a unit. Write `10m / x` to divide by `x`. |

### Compatibility

A unit literal is a [syntax added by an extension standard](../README.md#syntax-added-by-extension-standards). Without Units, a number directly followed by a letter is never a part of a formula that gives a value: it is a **syntax error** (an unexpected token after a number), or, as the first argument of a Core procedure without parentheses (`STORE 5cm`), an argument that the procedure does not accept. So every formula that gives a value without Units gives the same value with Units.

The tokenization depends on `STANDARDS`, so a host application without Units reports `250cm` as a **syntax error** before a `REQUIRE "units-1.0+"` of the formula is executed. The message of the error says that the literal requires `units-1.0` (see [Messages of the parsing errors](../core/semantics/warnings.md#messages-of-the-parsing-errors)).


## Arithmetic

Units adds overloads to the Core arithmetic functions. Following the [rule for added overloads](../README.md#overloads-added-by-extension-standards), they are checked after the Core overloads, and they only match arguments for which Core has no overload: every formula that gives a value without Units gives the same value with Units.

In the collection templates, **Quantity** is the base type `Object` with the extended type `Units.Quantity`.

### Addition and subtraction

Signatures: `ADD(a <Units.Quantity>, b <Units.Quantity>)`, `SUB(a <Units.Quantity>, b <Units.Quantity>)`. Operator forms: `a + b`, `a - b`.

Collection template:

| # | Name |   | Base type | Extended type | Any type | Multiple | Optional |
| - | :--: | - | :-------: | :-----------: | :------: | :------: | :------: |
| 1 | a | | Object | Units.Quantity | false | false | false |
| 2 | b | | Object | Units.Quantity | false | false | false |

Algorithm:

1. If the dimensions of `a` and `b` are different, returns an `OPERATION_ERROR`.
2. Converts `b.value` from `b.unit` to `a.unit` with the [difference conversion](#conversion).
3. Returns the quantity with the unit `a.unit` and the value `a.value + b'` (`a.value - b'` for `SUB`).

The result is in the unit of the left operand: `250cm + 5m` is `750cm`, `5m + 250cm` is `7.5m`.

Further overloads of `ADD` and `SUB`:

| Signature | Result |
| :-------- | :----- |
| `(a <Units.Quantity>, b <Null>)`, `(a <Null>, b <Units.Quantity>)` | `null` |
| `(a <Units.Quantity>, b <Number>)`, `(a <Number>, b <Units.Quantity>)` | `OPERATION_ERROR`: a number has no dimension, so `5m + 2` adds values of different dimensions. |

### Multiplication and division

Signatures: `MUL(a, b)` and `DIV(a, b)` where `a` and `b` are a **Quantity**, a **Number** or `null`, and at least one of them is a **Quantity**. Operator forms: `a * b`, `a / b`.

The overloads, checked in this order:

| # | `a` | `b` |
| - | :-- | :-- |
| 1 | `Units.Quantity` | `Units.Quantity` |
| 2 | `Units.Quantity` | `Number` |
| 3 | `Number` | `Units.Quantity` |
| 4 | `Units.Quantity` | `Null` |
| 5 | `Null` | `Units.Quantity` |

Collection template of overload 1 (the others replace a parameter with the base type `Number` or `Null`, without an extended type):

| # | Name |   | Base type | Extended type | Any type | Multiple | Optional |
| - | :--: | - | :-------: | :-----------: | :------: | :------: | :------: |
| 1 | a | | Object | Units.Quantity | false | false | false |
| 2 | b | | Object | Units.Quantity | false | false | false |

Algorithm:

1. If `a` or `b` is `null`, returns `null`.
2. A **Quantity** and a **Number**: returns the quantity with the same unit and the value `a.value * b` (`MUL`), `a * b.value` (`MUL`) or `a.value / b` (`DIV`). The unit may be an [offset unit](#offset-units): `20C * 2` is `40C`.
3. A **Number** divided by a **Quantity**: if `b.unit` is an offset unit, returns an `OPERATION_ERROR`. Otherwise, returns the quantity with the value `a / b.value` and the canonical form of `b.unit` with every exponent negated: `1 / 4s` has the value `0.25` and the unit `"1/s"`.
4. Two quantities:
   1. If `a.unit` or `b.unit` is an [offset unit](#offset-units), returns an `OPERATION_ERROR`.
   2. **Matching factors.** For every factor of `b.unit`, in order: if a factor of `a.unit` has a different symbol and its unit (with the exponent `1`) has the same dimension as the unit of the factor of `b`, the symbol of the factor of `b` is replaced with the symbol of the first such factor of `a`. Let `b'` be `b` [converted](#conversion) to the resulting unit expression (its value changes, its dimension does not). Example: in `2m * 30cm`, the factor `cm` matches `m`, so `b'` is `0.3m`.
   3. The value of the result is `a.value * b'.value` (`MUL`) or `a.value / b'.value` (`DIV`).
   4. The unit of the result is the [canonical form](#canonical-form) of `a.unit * b'.unit` (`MUL`), or of `a.unit` followed by every factor of `b'.unit` with a negated exponent (`DIV`).
5. If the result has no dimension, it is a **Number**: see [Dimensionless results](#dimensionless-results).
6. Division by a value `0` is an `OPERATION_ERROR`, like the Core [`DIV`](../core/functions/DIV.md). A result that is not finite is an `OPERATION_ERROR`.

| Formula | Result |
| :------ | :----- |
| `2m * 3m` | `6m^2` |
| `2m * 30cm` | `0.6m^2` (`cm` is converted to `m`) |
| `30cm * 2m` | `60cm^2` (the unit of the left operand wins) |
| `100km / 2h` | `50km/h` |
| `60km/h * 30min` | `30km` (`min` is converted to `h`, the `h` factors cancel) |
| `5kg * 9.81m/s^2` | `49.05kg*m/s^2` (not converted to `N` automatically; use `CONVERT($f, "N")`) |
| `10N * 2m` | `20N*m` |
| `1 / 4s` | `0.25 1/s` |
| `2m / 50cm` | `4` (a **Number**) |
| `1kWh / 1J` | `3600000` (a **Number**) |
| `20C * 2` | `40C` |
| `20C * 1m` | `[OPERATION_ERROR (3)] ...` (an offset unit in a product) |

### Dimensionless results

A quantity never has the dimension of a plain number. When the result of [`QTY`](functions/QTY.md), [`MUL`, `DIV`](#multiplication-and-division) or [`POW`](#powers-and-roots) has no dimension, the result is the **Number** given by the [conversion](#conversion) of the value from its unit expression to `""`: `2m / 50cm` is `4`, `QTY(1, "m/cm")` is `100`, `QTY(5, "")` is `5`.

### Sign and rounding

| Signature | Result |
| :-------- | :----- |
| `NEG(num <Units.Quantity>)` (operator `-num`) | The quantity with the value `-num.value` and the same unit. |
| `ABS(num <Units.Quantity>)` | The quantity with the value `ABS(num.value)` and the same unit. |
| `ROUND(number <Units.Quantity>, precision? <Number>)` | The quantity with the value `ROUND(number.value, precision)` and the same unit (rounded in its own unit: `ROUND(1.2345km, 2)` is `1.23km`). |

These overloads accept offset units: `-5C` is `-5C`, `ABS(-5C)` is `5C`.

### Powers and roots

| Signature | Result |
| :-------- | :----- |
| `POW(base <Units.Quantity>, exp <Number>)` (operator `base ^ exp`) | Every exponent of `base.unit` multiplied by `exp`; the value is `POW(base.value, exp)`. |
| `SQRT(num <Units.Quantity>)` | Like `POW(num, 0.5)`, with the value `SQRT(num.value)`. |

Algorithm:

1. If `base.unit` is an offset unit, returns an `OPERATION_ERROR`.
2. If an exponent of the result is not a whole number, returns an `OPERATION_ERROR`: `SQRT(9m^2)` is `3m`, `SQRT(9m)` is an error.
3. The value is computed by the Core function (`POW` or `SQRT`), with its errors.
4. If every exponent is `0` (e.g. `POW(5m, 0)`), the result is a **Number**, see [Dimensionless results](#dimensionless-results).

| Formula | Result |
| :------ | :----- |
| `(3m)^2` | `9m^2` |
| `(2km/h)^2` | `4km^2/h^2` |
| `SQRT(16m^2)` | `4m` |
| `(4m^2)^0.5` | `2m` |
| `(5m)^0` | `1` |
| `(8m)^(1/3)` | `[OPERATION_ERROR (3)] ...` |
| `5m ^ 2m` | `[ARGUMENT_ERROR (6)] ...` (the exponent is not a **Number**) |

`MOD` (`%`) has no Units overloads.


## Comparisons

Signatures: `LES(a, b)`, `LEQ(a, b)`, `GRE(a, b)`, `GEQ(a, b)` with `a <Units.Quantity>` and `b <Units.Quantity>`. Operator forms: `a < b`, `a <= b`, `a > b`, `a >= b`.

Algorithm:

1. If the dimensions of `a` and `b` are different, returns an `OPERATION_ERROR`.
2. Converts `b.value` from `b.unit` to `a.unit` with the full [conversion](#conversion) (with the offsets: a comparison compares two points on the scale).
3. Compares `a.value` with the converted value like the Core function.

Further overloads: a **Quantity** with `null` gives `false` (like `null > 1` in Core). A **Quantity** with a **Number** is an `OPERATION_ERROR` (different dimensions).

| Formula | Result |
| :------ | :----- |
| `1m > 50cm` | `true` |
| `1km <= 1000m` | `true` |
| `20C > 60F` | `true` (`60F` is about `15.6C`) |
| `1kg > 1m` | `[OPERATION_ERROR (3)] ...` |
| `null > 1m` | `false` |

### Equality

`==` and `!=` ([`EQU`](../core/functions/EQU.md), [`NEQ`](../core/functions/NEQ.md)) have **no** Units overloads. Core already defines them for every **Object**, and a quantity is an object, so they compare the `value` and the `unit` keys: `100cm == 1m` is `false`, because the units are different, while `100cm <= 1m` and `100cm >= 1m` are both `true`.

To compare quantities in different units, use [`EQUIV`](functions/EQUIV.md): `EQUIV(100cm, 1m)` is `true`. The warning [`QUANTITY_EQUALITY`](#warnings) points out `==` and `!=` with a unit literal.


## Temperatures

`C` (degree Celsius) and `F` (degree Fahrenheit) are points on a scale that does not start at `0`, unlike `K` (kelvin). The operations treat them as follows:

| Operation | The right operand is | Example |
| :-------- | :------------------- | :------ |
| `+` and `-` | a **difference** of temperatures ([difference conversion](#conversion)) | `20C + 10K` is `30C`, `20C + 10C` is `30C`, `30C - 20C` is `10C`, `68F - 20C` is `32F` (20 degrees Celsius are 36 degrees Fahrenheit) |
| Comparisons, [`MIN`, `MAX`, `SUM`, `AVG`](#aggregates), [`CONVERT`](functions/CONVERT.md), [`EQUIV`](functions/EQUIV.md) | a **point** on the scale (full conversion) | `CONVERT(20C, "F")` is `68F`, `20C > 60F` is `true`, `AVG([20C, 86F])` is `25C` |
| `*` and `/` with a **Number**, `-`, `ABS`, `ROUND` | kept in its unit | `20C * 2` is `40C` |
| `*`, `/` with a **Quantity**, `^`, `SQRT` | not allowed (`OPERATION_ERROR`) | `20C * 1m` |

The rule for `+` and `-` follows the way temperatures are usually written in formulas: `$temperature + 5C` means "5 degrees warmer". Adding two points of different scales (`20C + 50F`) has no physical meaning; it is defined by the same rule, but such formulas should convert the values first.


## Aggregates

Units adds overloads to [`MIN`](../core/functions/MIN.md), [`MAX`](../core/functions/MAX.md), [`SUM`](../core/functions/SUM.md) and [`AVG`](../core/functions/AVG.md) for quantities:

| Signature | Result |
| :-------- | :----- |
| `MIN(...quantities <Units.Quantity>)`, `MAX(...quantities <Units.Quantity>)` (2 or more arguments) | The smallest (greatest) quantity, in its own unit. |
| `MIN(quantities <Array>)`, `MAX(quantities <Array>)` | The smallest (greatest) element, in its own unit. |
| `SUM(quantities <Array>)` | The sum, in the unit of the first element. |
| `AVG(quantities <Array>)` | The arithmetic mean, in the unit of the first element. |

Algorithm:

1. The overloads for an **Array** match only a non-empty array whose every element is a **Quantity** or `null`, with at least one **Quantity** (other arrays keep the Core overloads and errors).
2. If an element is `null`, returns `null`.
3. If the elements have different dimensions, returns an `OPERATION_ERROR`.
4. Every element is converted to the unit of the first element with the full [conversion](#conversion): the elements of a list are values of the same kind (e.g. measured temperatures), not differences.
5. `MIN` and `MAX` compare the converted values and return the first element with the smallest (greatest) one, unchanged. `SUM` adds the converted values from the first one, starting from `0`. `AVG` divides that sum by the number of the elements.

| Formula | Result |
| :------ | :----- |
| `SUM([1km, 500m, 250m])` | `1.75km` |
| `AVG([20C, 22C, 27C])` | `23C` |
| `AVG([20C, 86F])` | `25C` |
| `MAX(1m, 120cm, 0.5m)` | `120cm` |
| `MIN([2kg, 1500g])` | `1500g` |
| `SUM([1m, 1s])` | `[OPERATION_ERROR (3)] ...` |
| `SUM([1m, null])` | `null` |


## Custom units

The host application may add units with the environment constant [`CUSTOM_UNITS`](#1-environment-constants): an **Array** of **Objects**, one for every unit.

| Key | Type | Required | Description |
| :-- | :--: | :------: | :---------- |
| `symbol` | `Text` | yes | The symbol: letters only. |
| `name` | `Text` | no | The name for the user. |
| `unit` | `Text` / `Null` | no | A unit expression of built-in units and of the custom units listed **before** this one. `null` (the default) introduces a new base dimension, named by the symbol. |
| `factor` | `Number` | no | The size of the unit in the units of `unit`: a finite number greater than `0`. Default `1`. Must be `1` when `unit` is `null`. |
| `prefixes` | `Boolean` | no | Whether the unit accepts the SI prefixes. Default `false`. |

A custom unit has the dimension of `unit` (or its own new base dimension), the coefficient `factor * coefficient(unit)`, the decimal exponent `exponent(unit)` (see [Conversion](#conversion)) and no offset.

```js
CUSTOM_UNITS = [
    { symbol: "pallet", name: "pallet" },                          // a new base dimension
    { symbol: "box", unit: "pallet", factor: 0.025 },              // 40 boxes in a pallet
    { symbol: "EUR", name: "euro" },                               // a new base dimension
    { symbol: "PLN", unit: "EUR", factor: 0.23 },                  // a rate set by the host
    { symbol: "hp", unit: "W", factor: 745.69987158227022 }        // mechanical horsepower
]
```

```php
CONVERT(120box, "pallet")      # 3pallet
CONVERT(100PLN, "EUR")         # 23EUR
$price = 12EUR / 1pallet
$price * 40box                 # 12EUR (box is converted to pallet)
```

### Rules

- Every element must meet the requirements above. A symbol that is resolved by the catalog of `units-1.0` (exactly or with a prefix, e.g. `m` or `km`), a symbol that is repeated, a `unit` that is not valid or contains an [offset unit](#offset-units), and a `factor` that is not a finite number greater than `0` are an `ENVIRONMENT_ERROR` of the [environment checks](#environment-checks). A custom unit never changes the meaning of a built-in unit, so the built-in conversions give the same results in every host application.
- **Later versions of Units.** The custom units are checked only against the catalog of `units-1.0`. If a later version of Units adds a unit with the same symbol as a custom unit, the custom unit is used (a custom unit is resolved before the units added after `units-1.0`), so a new version of the catalog never breaks a host application.
- The rates of custom units are constant during an execution, like every environment constant. A host application that changes them (e.g. currency rates) sets the new value before the execution.


## Context structure

Units defines no context types, context constants or memory. Quantities work in every context type of the Core standard and of other extension standards.


## Metadata

Units defines no key of the [metadata](../../core/metadata.md). A parameter of a formula may have the type `"Units.Quantity"` in its [parameter description](../core/README.md#metadata).


## Environment structure

### 1. Environment constants

| Constant | Type | Initial value | Description |
| :------- | :--: | :------------ | :---------- |
| `STANDARDS` | `Array` | contains `"units-1.0"` | The Core constant must contain the identifiers of the supported Units standard versions (and of the required Core standard). |
| `CUSTOM_UNITS` | `Array` | `[]` | The [custom units](#custom-units) of the host application. |

A formula checks that Units is supported with [`REQUIRE`](../core/procedures/REQUIRE.md):

```php
REQUIRE "units-1.0+"
```

### Environment checks

In addition to the Core [environment checks](../core/semantics/validation.md#environment-checks), an environment with `units-1.0` in `STANDARDS` must provide:

| Element | Kind | Required type | Additional requirement |
| :------ | :--- | :------------ | :--------------------- |
| `CUSTOM_UNITS` | Constant | `Array` of `Object` | Every element meets the [rules of custom units](#rules). |

Every element that is missing or does not meet the requirement is reported as an `ENVIRONMENT_ERROR`.


## Warnings

Units adds one [warning](../core/semantics/warnings.md) to the Core warnings:

| Code | Problem | Message pattern |
| :--- | :------ | :-------------- |
| `QUANTITY_EQUALITY` | An operand of `==`, `!=` or `<>` is a [unit literal](#unit-literals). `==` compares the value and the unit of quantities, so `100cm == 1m` is `false`. | `"==" compares quantities with their units, so 100cm == 1m is false. Use EQUIV(a, b) to compare quantities in different units.` |


## Built-in Functions

| Function | Description | Return Type |
| :------- | :---------- | :---------: |
| [`QTY(value, unit)`](functions/QTY.md) | Returns a quantity: the number `value` with the unit expression `unit`. | `Units.Quantity` / `Number` / `Null` |
| [`CONVERT(quantity, unit)`](functions/CONVERT.md) | Converts a quantity to another unit with the same dimension. `CONVERT(number, from, to)` converts a number. | `Units.Quantity` / `Number` / `Null` |
| [`ISQTY(value)`](functions/ISQTY.md) | Checks if the value is a quantity. | `Boolean` |
| [`COMPATIBLE(a, b)`](functions/COMPATIBLE.md) | Checks if two quantities, numbers or unit expressions have the same dimension. | `Boolean` |
| [`EQUIV(a, b, tolerance?)`](functions/EQUIV.md) | Checks if two quantities are equal after the conversion, optionally within a tolerance. | `Boolean` |


## Examples

- [Units examples](examples/units_examples.md)


## Reference

- [Core standard](../core/README.md)
- [Standards](../README.md)
- [Unit catalog](catalog.md)
- [`Units.Quantity`](types/Quantity.md)
- [Argument collection template](../../implementation/argument_collection_template.md)
- [Missing values](../core/README.md#missing-values)
