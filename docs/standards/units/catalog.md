# Unit catalog

The built-in units of the [**Units**](README.md) standard, version `1.0`. The properties of the units are described in [Units](README.md#units), and the way they are used in [Conversion](README.md#conversion).

- **Coefficient** and **Exponent**: the size of the unit is `coefficient * 10^exponent` coherent units of its dimension (e.g. `m`, `kg`, `s`, `m^3`, `kg*m/s^2`). The coefficient is written as a decimal number literal and every implementation uses the floating-point number nearest to it.
- **Offset**: see [Temperatures](README.md#temperatures).
- **Prefixes**: whether the unit accepts the [prefixes](#prefixes).

The symbols are case-sensitive.


## Prefixes

### SI prefixes

Accepted by every unit marked with **yes** in the **Prefixes** column. A prefix adds its exponent to the exponent of the unit.

| Prefix | Name | Exponent |
| :----- | :--- | :------: |
| `P` | peta | `15` |
| `T` | tera | `12` |
| `G` | giga | `9` |
| `M` | mega | `6` |
| `k` | kilo | `3` |
| `h` | hecto | `2` |
| `da` | deca | `1` |
| `d` | deci | `-1` |
| `c` | centi | `-2` |
| `m` | milli | `-3` |
| `u` | micro | `-6` |
| `n` | nano | `-9` |
| `p` | pico | `-12` |

The micro prefix is the letter `u`, because unit symbols are ASCII letters: `us` is a microsecond, `um` a micrometre.

### Binary prefixes

Accepted only by the units of the `data` dimension (`bit`, `B`). A binary prefix multiplies the coefficient of the unit by its factor (a power of two, so the multiplication is exact).

| Prefix | Name | Factor |
| :----- | :--- | :----- |
| `Ki` | kibi | `1024` |
| `Mi` | mebi | `1048576` |
| `Gi` | gibi | `1073741824` |
| `Ti` | tebi | `1099511627776` |

`kB` is `1000` bytes, `KiB` is `1024` bytes.


## Units

### Length

| Symbol | Name | Dimension | Coefficient | Exponent | Offset | Prefixes |
| :----- | :--- | :-------- | ----------: | :------: | :----: | :------: |
| `m` | metre | `length` | `1` | `0` | `0` | yes |
| `in` | inch | `length` | `0.0254` | `0` | `0` | no |
| `ft` | foot | `length` | `0.3048` | `0` | `0` | no |
| `yd` | yard | `length` | `0.9144` | `0` | `0` | no |
| `mi` | mile | `length` | `1609.344` | `0` | `0` | no |
| `nmi` | nautical mile | `length` | `1852` | `0` | `0` | no |

### Area and volume

| Symbol | Name | Dimension | Coefficient | Exponent | Offset | Prefixes |
| :----- | :--- | :-------- | ----------: | :------: | :----: | :------: |
| `ha` | hectare | `length^2` | `1` | `4` | `0` | no |
| `L` | litre | `length^3` | `1` | `-3` | `0` | yes |
| `l` | litre | `length^3` | `1` | `-3` | `0` | yes |
| `gal` | US gallon | `length^3` | `3.785411784` | `-3` | `0` | no |

Areas and volumes in other units are written with exponents: `m^2`, `cm^3`, `ft^2`.

### Mass

| Symbol | Name | Dimension | Coefficient | Exponent | Offset | Prefixes |
| :----- | :--- | :-------- | ----------: | :------: | :----: | :------: |
| `g` | gram | `mass` | `1` | `-3` | `0` | yes |
| `t` | tonne | `mass` | `1` | `3` | `0` | no |
| `lb` | pound | `mass` | `0.45359237` | `0` | `0` | no |
| `oz` | ounce | `mass` | `0.028349523125` | `0` | `0` | no |

The coherent unit of mass is the kilogram: `kg` is the gram with the prefix `k` (exponent `-3 + 3 = 0`).

### Time

| Symbol | Name | Dimension | Coefficient | Exponent | Offset | Prefixes |
| :----- | :--- | :-------- | ----------: | :------: | :----: | :------: |
| `s` | second | `time` | `1` | `0` | `0` | yes |
| `min` | minute | `time` | `60` | `0` | `0` | no |
| `h` | hour | `time` | `3600` | `0` | `0` | no |
| `d` | day | `time` | `86400` | `0` | `0` | no |
| `wk` | week | `time` | `604800` | `0` | `0` | no |

Months and years are not units: their length depends on the date. Use the Core [time functions](../core/functions/README.md#10-time-functions) for dates. A point in time of Core (Unix time in milliseconds) becomes a quantity with `QTY(NOW, "ms")`.

### Speed and frequency

| Symbol | Name | Dimension | Coefficient | Exponent | Offset | Prefixes |
| :----- | :--- | :-------- | ----------: | :------: | :----: | :------: |
| `mph` | mile per hour | `length/time` | `0.44704` | `0` | `0` | no |
| `kn` | knot | `length/time` | `0.5144444444444445` | `0` | `0` | no |
| `Hz` | hertz | `1/time` | `1` | `0` | `0` | yes |

Other speeds are written with `/`: `km/h`, `m/s`, `ft/s`.

### Temperature

| Symbol | Name | Dimension | Coefficient | Exponent | Offset | Prefixes |
| :----- | :--- | :-------- | ----------: | :------: | :----: | :------: |
| `K` | kelvin | `temperature` | `1` | `0` | `0` | yes |
| `C` | degree Celsius | `temperature` | `1` | `0` | `273.15` | no |
| `F` | degree Fahrenheit | `temperature` | `0.5555555555555556` | `0` | `459.67` | no |

The coefficient of `F` is the floating-point number nearest to `5 / 9`. `C` and `F` are [offset units](README.md#offset-units).

### Mechanics

| Symbol | Name | Dimension | Coefficient | Exponent | Offset | Prefixes |
| :----- | :--- | :-------- | ----------: | :------: | :----: | :------: |
| `N` | newton | `mass*length/time^2` | `1` | `0` | `0` | yes |
| `lbf` | pound-force | `mass*length/time^2` | `4.4482216152605` | `0` | `0` | no |
| `Pa` | pascal | `mass/length/time^2` | `1` | `0` | `0` | yes |
| `bar` | bar | `mass/length/time^2` | `1` | `5` | `0` | yes |
| `atm` | standard atmosphere | `mass/length/time^2` | `101325` | `0` | `0` | no |
| `psi` | pound-force per square inch | `mass/length/time^2` | `6894.757293168361` | `0` | `0` | no |
| `J` | joule | `mass*length^2/time^2` | `1` | `0` | `0` | yes |
| `Wh` | watt-hour | `mass*length^2/time^2` | `3600` | `0` | `0` | yes |
| `cal` | calorie (thermochemical) | `mass*length^2/time^2` | `4.184` | `0` | `0` | yes |
| `W` | watt | `mass*length^2/time^3` | `1` | `0` | `0` | yes |

The coefficient of `psi` is the floating-point number nearest to `4.4482216152605 / 0.00064516`.

### Electricity, amount and light

| Symbol | Name | Dimension | Coefficient | Exponent | Offset | Prefixes |
| :----- | :--- | :-------- | ----------: | :------: | :----: | :------: |
| `A` | ampere | `current` | `1` | `0` | `0` | yes |
| `V` | volt | `mass*length^2/time^3/current` | `1` | `0` | `0` | yes |
| `Ohm` | ohm | `mass*length^2/time^3/current^2` | `1` | `0` | `0` | yes |
| `mol` | mole | `amount` | `1` | `0` | `0` | yes |
| `cd` | candela | `luminosity` | `1` | `0` | `0` | yes |

### Data

| Symbol | Name | Dimension | Coefficient | Exponent | Offset | Prefixes |
| :----- | :--- | :-------- | ----------: | :------: | :----: | :------: |
| `bit` | bit | `data` | `1` | `0` | `0` | yes, also binary |
| `B` | byte | `data` | `8` | `0` | `0` | yes, also binary |


## Not included

- The coulomb (`C`) and the farad (`F`): the symbols are the temperatures, which are typed much more often in formulas.
- Angles (`rad`, `deg`): an angle has no dimension, so it would disappear in products. Use the Core functions [`RAD`](../core/functions/RAD.md) and [`DEG`](../core/functions/DEG.md).
- Months and years (see [Time](#time)), currencies (their rates change: a host application adds them as [custom units](README.md#custom-units)), and the horsepower (several definitions; a custom unit, see the example in [Custom units](README.md#custom-units)).


## Reference

- [Units standard](README.md)
- [Symbol resolution](README.md#symbol-resolution)
- [Conversion](README.md#conversion)
