# units

Unit conversions for [NEXA](https://github.com/NEXA-New-Language/nexa):
temperature, length, weight, data size, time, speed and volume.

Pure NEXA: no FFI, no C, no dependencies. Every action is prefixed
because imported action names share one global namespace in NEXA — the
prefix keeps this package from colliding with your own actions or other
packages.

All inputs and outputs are `Float`. Write `3.0`, not `3`: NEXA has no
Int-to-Float conversion, so an `Int` argument does not type-check.

## Usage

```sh
ilico add units
```

```nexa
import units

print(unit_c_to_f(100.0))       // 212.0
print(unit_kmh_to_ms(36.0))     // 10.0
print(unit_bytes_to_kb(2048.0)) // 2.0
```

`import units` pulls in this package's entry file (`src/main.nexa`).
There is no namespacing syntax — after the import you call the prefixed
actions directly, as above.

## Conversion constants

Exact definitions are used where one exists:

| Unit | Definition |
| --- | --- |
| 1 inch | 2.54 cm (exact) |
| 1 foot | 0.3048 m (exact) |
| 1 mile | 1.609344 km (exact) |
| 1 lb | 0.45359237 kg (exact) |
| 1 oz | 28.349523125 g (exact) |
| 1 US gallon | 3.785411784 L (exact) |
| 1 tonne | 1000 kg (metric tonne) |
| 0 °C | 273.15 K (exact) |
| 1 KB / MB / GB | 1024 bytes / KB / MB (1024-based, see limits) |

## API

Every action takes one `Float` and returns one `Float`.

| Category | Actions |
| --- | --- |
| Temperature | `unit_c_to_f(x)`, `unit_f_to_c(x)`, `unit_c_to_k(x)`, `unit_k_to_c(x)`, `unit_f_to_k(x)`, `unit_k_to_f(x)` |
| Length | `unit_m_to_km(x)`, `unit_km_to_m(x)`, `unit_m_to_cm(x)`, `unit_cm_to_m(x)`, `unit_m_to_mm(x)`, `unit_mm_to_m(x)`, `unit_inch_to_cm(x)`, `unit_cm_to_inch(x)`, `unit_feet_to_m(x)`, `unit_m_to_feet(x)`, `unit_mile_to_km(x)`, `unit_km_to_mile(x)` |
| Weight | `unit_kg_to_g(x)`, `unit_g_to_kg(x)`, `unit_kg_to_lb(x)`, `unit_lb_to_kg(x)`, `unit_g_to_oz(x)`, `unit_oz_to_g(x)`, `unit_kg_to_tonne(x)`, `unit_tonne_to_kg(x)` |
| Data size | `unit_bytes_to_kb(x)`, `unit_kb_to_bytes(x)`, `unit_kb_to_mb(x)`, `unit_mb_to_kb(x)`, `unit_mb_to_gb(x)`, `unit_gb_to_mb(x)`, `unit_bits_to_bytes(x)`, `unit_bytes_to_bits(x)` |
| Time | `unit_sec_to_min(x)`, `unit_min_to_sec(x)`, `unit_min_to_hour(x)`, `unit_hour_to_min(x)`, `unit_hour_to_day(x)`, `unit_day_to_hour(x)`, `unit_sec_to_hour(x)`, `unit_hour_to_sec(x)`, `unit_day_to_week(x)`, `unit_week_to_day(x)` |
| Speed | `unit_kmh_to_ms(x)`, `unit_ms_to_kmh(x)` |
| Volume | `unit_l_to_ml(x)`, `unit_ml_to_l(x)`, `unit_l_to_gallon(x)`, `unit_gallon_to_l(x)` |
| Helper | `unit_close(a, b)` — true if `a` and `b` differ by less than 0.000000001 (absolute) |
| Smoke test | `unit_self_check()` — asserts every action once, returns `true` |

## Failure behavior and honest limits

- **Float rounding.** Results are binary floating point: very large or
  very small values lose precision, and exact-looking results may print
  with extra digits — for example `unit_mile_to_km(1.0)` prints as
  `1.6093440000000001`. Compare results with a tolerance (see
  `unit_close`), not `==`. Note `unit_close` uses an absolute
  tolerance, so it is too strict for huge values and too loose for
  tiny ones.
- **Data sizes are 1024-based**, not SI 1000-based: 1 KB here is 1024
  bytes (what SI calls 1 KiB). The names keep the common `kb`/`mb`/`gb`
  spelling, so do not use these for disk-vendor-style decimal sizes.
- **Gallon is the US gallon**, not the imperial gallon. **Tonne is the
  metric tonne** (1000 kg), not the US short ton or UK long ton.
- **No range checking.** Negative lengths, weights and data sizes, and
  temperatures below absolute zero, convert as plain arithmetic. If
  your form must reject them, check before converting.
- **Only the pairs listed.** There is no general `convert(x, from, to)`,
  and no area, pressure, energy or compound units; chain two actions
  (e.g. mile → km → m) when you need a pair that is not listed.

## Development

```sh
ilico check   # type/syntax check of the library itself
ilico test    # assert-based tests in tests/test_units.nexa
```

Verified against NEXA 1.8.0 (x86_64 Linux, real execution). No dependencies.

## License

MIT — see [LICENSE](LICENSE).
