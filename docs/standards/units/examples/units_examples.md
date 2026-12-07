# Units examples

Formulas that use the [**Units**](../README.md) standard. A quantity result is written like a unit literal: `350g` is `{ value: 350, unit: "g" }` (see [Quantities](../README.md#quantities)). Results of conversions are shown without rounding errors, unless the example is about them.

## Example 1: Ingredients in different units

Quantities with the same dimension are added after an automatic conversion. The result is in the unit of the left operand.

#### Formula:

```php
REQUIRE "units-1.0+"

$flour = 250g
$sugar = 0.1kg
$butter = 4oz

$flour + $sugar + $butter
```

#### Result:

```js
463.3980925g
```

`4oz` is `113.3980925g`. `CONVERT($flour + $sugar + $butter, "kg")` gives `0.4633980925kg`.


## Example 2: Average speed

Dividing a length by a time gives a speed. Times in different units are added first.

#### Formula:

```php
REQUIRE "units-1.0+"

$distance = 120km
$time = 1h + 30min      # 1.5h
$speed = $distance / $time

[$speed, CONVERT($speed, "mph"), CONVERT($speed, "m/s")]
```

#### Result:

```js
[80km/h, 49.70969537898672mph, 22.22222222222222m/s]
```


## Example 3: Kinetic energy

A formula of physics, `E = m * v^2 / 2`, with the speed given in `km/h`. The units of the result are computed (`kg*m^2/s^2`), and [`CONVERT`](../functions/CONVERT.md) gives them a name.

#### Formula:

```php
REQUIRE "units-1.0+"

$mass = 1200kg
$speed = CONVERT(100km/h, "m/s")
$energy = $mass * $speed^2 / 2      # kg*m^2/s^2

ROUND(CONVERT($energy, "kJ"), 1)
```

#### Result:

```js
463kJ
```

Without the `CONVERT` of the speed, `$mass * (100km/h)^2 / 2` is `6000000kg*km^2/h^2`, which is the same energy in other units: `CONVERT(..., "kJ")` gives the same result.


## Example 4: Temperature readings

[Aggregates](../README.md#aggregates) convert every element to the unit of the first one, as a point on the scale. The difference of two temperatures is a temperature difference in the unit of the left operand.

#### Formula:

```php
REQUIRE "units-1.0+"

$readings = [21.5C, 70F, 295K]
$average = ROUND(AVG($readings), 1)     # 21.5C
$target = 22C

{ average: $average, missing: $target - $average, too_cold: $average < $target }
```

#### Result:

```js
{ average: 21.5C, missing: 0.5C, too_cold: true }
```


## Example 5: Download time

Data units have SI prefixes (`kB = 1000 B`) and binary prefixes (`KiB = 1024 B`). In `$file / $speed`, the unit `Mbit` is converted to `GB` (the same dimension), so the `GB` factors cancel and the result is a time.

#### Formula:

```php
REQUIRE "units-1.0+"

$file = 4.7GB
$speed = 100Mbit/s

$time = $file / $speed       # 376s
CONVERT($time, "min")
```

#### Result:

```js
6.266666666666667min
```


## Example 6: Electricity cost with a custom unit

The host application defines the currency as a [custom unit](../README.md#custom-units): `CUSTOM_UNITS` is `[{ symbol: "PLN", name: "zloty" }]`. A price per kilowatt-hour is a unit literal with a `/`.

#### Formula:

```php
REQUIRE "units-1.0+"

$power = 2kW
$time = 3.5h
$energy = CONVERT($power * $time, "kWh")     # 7kWh
$price = 0.95PLN/kWh

ROUND($energy * $price, 2)
```

#### Result:

```js
6.65PLN
```

`$energy * $price` multiplies `kWh` by `PLN/kWh`: the `kWh` factors cancel. Without the `CONVERT`, `$power * $time * $price` has the unit `kW*h*PLN/kWh`; `CONVERT(..., "PLN")` simplifies it.


## Example 7: A unit chosen by the user

The host application gives the unit chosen by the user as the **Text** `$unit`. [`COMPATIBLE`](../functions/COMPATIBLE.md) checks it before the conversion, so a wrong choice gives a message instead of an error.

#### Formula:

```php
REQUIRE "units-1.0+"

$length = 1.83m
$unit = "ft"

IF(COMPATIBLE($length, $unit),
   ROUND(CONVERT($length, $unit), 2),
   CONCAT("Cannot show a length in ", $unit))
```

#### Result:

```js
6ft
```

With `$unit = "kg"`, the result is `"Cannot show a length in kg"`.


## Reference

- [Units standard](../README.md)
- [Units functions](../functions/README.md)
- [Unit catalog](../catalog.md)
