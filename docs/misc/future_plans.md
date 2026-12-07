# Future plans

Plans for enhancements in the future

Concrete proposals for the next versions of the standards (Core 1.2, Stock 1.2), with drafts of the specification, and the changes kept for 2.0, are in [Proposals for the 1.2 standards](proposals.md).

## Future Extensions

### 1. Stock Extension

Specified as the [**Stock**](../standards/stock/README.md) standard (`stock-1.1`).

### 2. Time (Core)

Specified in the **Core** standard: points in time are **Number** values (Unix time in milliseconds, UTC), with the [time functions](../standards/core/functions/README.md#10-time-functions) (`YEAR`, `MONTH`, `DAY`, `WEEKDAY`, `HOUR`, `MINUTE`, `SECOND`, `MILLISECOND`, `DATE`, `FORMAT_TIME`), the `NOW` constant, the `@time_offset` variable and the [Time Context](../core/context.md#3-time-context).

Possible future additions: time zone names with daylight saving time (e.g. `"Europe/Warsaw"`), parsing text into a point in time, and the names of months and days in `FORMAT_TIME`.

### 3. Geometry Extension

Not a separate standard. Points, vectors and transformations are covered by the [**Algebra**](../standards/algebra/README.md) standard: a 2-D or 3-D point is a vector (`[10, 4]`), the distance is `NORM($b - $a)`, and a rotation, a scale or their combination is a matrix applied with `MATMUL` (see the [Algebra examples](../standards/algebra/examples/algebra_examples.md)).

The figures of the earlier draft (`Geometry.Figure2D`, `Geometry.Circle2D` with `area` and `perimeter`) are dropped: they are rarely computed by the users of a host application, and the extended types `Geometry.*` stay only as illustrations of [extended types](../core/types.md#extended-types) and [inheritance](../semantics/inheritance.md).

### 4. Algebra Extension

Specified as the [**Algebra**](../standards/algebra/README.md) standard (`algebra-1.0`): vectors and matrices as plain arrays, element-wise arithmetic, `DOT`, `CROSS`, `NORM`, `MATMUL`, `TRANSPOSE`, `DET`, `INVERSE`, `SOLVE` and more.

Possible future additions: decompositions (LU, QR), eigenvalues and the rank, once their results can be specified as precisely as the [elimination](../standards/algebra/README.md#elimination).

### 5. Units Extension

Specified as the [**Units**](../standards/units/README.md) standard (`units-1.0`): unit literals (`250cm`, `100km/h`), dimensions, conversions, temperatures and custom units of the host application.

Possible future additions: quantities in the element-wise arithmetic of **Algebra** (vectors with units), angle units, and the formatting of quantities.

## Implementations

Done: the standard is implemented by [FormuLang.NET](https://github.com/Adisoreq/formulang-dotnet) (NuGet, C# .NET 8.0+) and [FormuLang-TS](https://github.com/Adisoreq/formulang-ts) (npm `formulang-ts`, TypeScript and JavaScript). See [Implementations](../../README.md#implementations).
