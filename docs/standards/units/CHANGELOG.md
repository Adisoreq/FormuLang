# Units changelog

Changes of the [**Units**](README.md) standard.

## 1.0

Identifier: `units-1.0`. Requires `core-1.3+`. `STANDARDS` contains `units-1.0`.

The first version. A formula whose result is a value without Units gives the same value with Units: the [overloads](README.md#arithmetic) of the Core functions only match arguments that were an `ARGUMENT_ERROR` before (see [Overloads added by extension standards](../README.md#overloads-added-by-extension-standards)), and a [unit literal](README.md#unit-literals) is a number directly followed by a letter, which was never a part of a formula that gives a value (see [Syntax added by extension standards](../README.md#syntax-added-by-extension-standards)).

### Added
- The extended type [`Units.Quantity`](types/Quantity.md): a number with a unit, an **Object** with the keys `value` and `unit`.
- [Dimensions](README.md#dimensions) over 8 base dimensions (`length`, `mass`, `time`, `current`, `temperature`, `amount`, `luminosity`, `data`), carried through `*`, `/` and `^`: `100km / 2h` is `50km/h`. A result without a dimension is a **Number**.
- [Unit expressions](README.md#unit-expressions) (`"km/h"`, `"kg*m/s^2"`) with a [canonical form](README.md#canonical-form), and the [symbol resolution](README.md#symbol-resolution) with SI and binary prefixes.
- The [unit catalog](catalog.md): length, area, volume, mass, time, speed, frequency, temperature, mechanics, electricity, amount, light and data units.
- [Conversion](README.md#conversion), specified step by step, with a coefficient and a decimal exponent for every unit, so that the prefixes are applied with exact powers of ten.
- [Unit literals](README.md#unit-literals): `250cm`, `100km/h`, `9.81m/s^2`, equivalent to [`QTY`](functions/QTY.md).
- Overloads of the Core functions: [`ADD`, `SUB`](README.md#addition-and-subtraction), [`MUL`, `DIV`](README.md#multiplication-and-division), [`NEG`, `ABS`, `ROUND`](README.md#sign-and-rounding), [`POW`, `SQRT`](README.md#powers-and-roots), [`LES`, `LEQ`, `GRE`, `GEQ`](README.md#comparisons), [`MIN`, `MAX`, `SUM`, `AVG`](README.md#aggregates).
- [Temperatures](README.md#temperatures): `C` and `F` are offset units; the right operand of `+` and `-` is a difference (`20C + 10K` is `30C`), and comparisons, aggregates and conversions use the full scale.
- [Custom units](README.md#custom-units) of the host application in the environment constant `CUSTOM_UNITS`, with new base dimensions (e.g. currencies) and [environment checks](README.md#environment-checks).
- Functions: [`QTY`](functions/QTY.md), [`CONVERT`](functions/CONVERT.md), [`ISQTY`](functions/ISQTY.md), [`COMPATIBLE`](functions/COMPATIBLE.md), [`EQUIV`](functions/EQUIV.md).
- The warning [`QUANTITY_EQUALITY`](README.md#warnings): `==` with a unit literal.
- [Examples](examples/units_examples.md).

### Not included
- Overloads of `==` and `!=`: Core already defines them for every **Object**, so `100cm == 1m` stays `false`. Use [`EQUIV`](functions/EQUIV.md).
- A function that converts to the coherent SI units: `CONVERT($q, "m")` with the wanted unit is clearer.
- Arrays of quantities in the [element-wise arithmetic](../algebra/README.md#element-wise-arithmetic) of **Algebra**: an element that is a quantity is an `OPERATION_ERROR`, as specified by `algebra-1.0`. Use `MAP`: `MAP($lengths, (x) => x * 2)`.
- Angles, months, years, currencies and the horsepower in the catalog (see [Not included](catalog.md#not-included)).
- Formatting of quantities (e.g. `"250 cm"`): `TEXT` serializes a quantity like an **Object**; use `FORMAT("{} {}", [$q.value, $q.unit])`.
