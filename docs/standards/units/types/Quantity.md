# Units.Quantity

[Extended type](../../../core/types.md#extended-types) of the [**Units**](../README.md) standard, derived from [**Object**](../../core/types/Object.md).

## Description

A number with a unit of measure, e.g. `250cm`, `100km/h` or `9.81m/s^2`. See [Quantities](../README.md#quantities).

## Attributes

| Key | Type | Required | Description |
| :-- | :--: | :------: | :---------- |
| `value` | `Number` | yes | The number, in the unit `unit`. |
| `unit` | `Text` | yes | The unit: a [unit expression](../README.md#unit-expressions) in the [canonical form](../README.md#canonical-form). |

Rules:

- `value` is a finite number.
- `unit` is not `""`, and its dimension is not the dimension of a plain number: a computation without a dimension gives a **Number** ([Dimensionless results](../README.md#dimensionless-results)).
- If `unit` contains an [offset unit](../README.md#offset-units) (`C`, `F`), it is the only factor, with the exponent `1`.

## Creation

Quantities are created with [unit literals](../README.md#unit-literals) (`250cm`), with [`QTY`](../functions/QTY.md), and by the [arithmetic](../README.md#arithmetic) and the functions of the Units standard (e.g. [`CONVERT`](../functions/CONVERT.md)). An object literal with the same keys is an ordinary **Object**, not a quantity.

## Access

Attributes are accessed like the values of any **Object**, with [`GET`](../../core/functions/GET.md): `$q.value`, `$q.unit`, `5m.value`. [`ISQTY`](../functions/ISQTY.md) checks if a value is a quantity.

## Equality

[`EQU`](../../core/functions/EQU.md) (`==`) compares quantities like other objects: by the extended type and the values of the keys, so `100cm == 1m` is `false`. Use [`EQUIV`](../functions/EQUIV.md) to compare quantities after the conversion. See [Equality](../README.md#equality).

## Serialization

Serialized like an **Object**, with the keys in the order `value`, `unit`. With `include_object_class` set to `true`, the class notation is `[Units.Quantity]`:

```js
[Units.Quantity] { value: 250, unit: "cm" }
```

In the [conformance tests](../../../../tests/README.md#values), a quantity is the JSON object `{ "$type": "Units.Quantity", "value": 250, "unit": "cm" }`.

## Related functions

- [`QTY`](../functions/QTY.md)
- [`CONVERT`](../functions/CONVERT.md)
- [`ISQTY`](../functions/ISQTY.md)
- [`COMPATIBLE`](../functions/COMPATIBLE.md)
- [`EQUIV`](../functions/EQUIV.md)

## Reference

- [Units types](README.md)
- [Inheritance](../../../semantics/inheritance.md)
- [Serialization](../../core/semantics/serialization.md#object-values)
