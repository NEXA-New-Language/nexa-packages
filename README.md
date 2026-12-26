# nexa-packages

The official packages for [NEXA](https://github.com/NEXA-New-Language/nexa),
all in one repository. Every package is **pure NEXA**: no FFI, no C,
no dependencies of its own. Each one lives in its own folder under
[`packages/`](packages/) with its own README, tests, and version.

## Usage

Add a package to your project by name, then import it:

```sh
ilico add csv
```

```nexa
import csv

var rows = csv_parse("name,score\nrin,42\n")
print(rows[1][0])   // rin
```

`ilico add` records the dependency in your `ilico.toml`, pointing at
this repository and the package's folder inside it
(`subdir = "packages/csv"`), pinned to an exact commit. That needs NEXA v2.0.0 or later (the `ilico` command); older
releases cannot read these entries — the package manifest is
`ilico.toml` since v2.0.0 (it was `nexa.toml` before; rename it,
the old name is not read).

Run `ilico search` to list what is available.

## Packages

| Package | What it does |
| --- | --- |
| [arrays](packages/arrays/) | Sort, reverse, contains/index/count, unique, copy, slice, first/last, equality |
| [collections](packages/collections/) | Stack, queue, and set (Int and String), built on plain arrays |
| [color](packages/color/) | RGB/HSL/HSV color conversion, blend, grayscale, lighten/darken, invert |
| [config](packages/config/) | `key=value` config text: get/set/remove with sections, typed getters with fallbacks |
| [csv](packages/csv/) | CSV parse and stringify: quoted fields, embedded commas/newlines, CRLF, round-trip safe |
| [date](packages/date/) | Proleptic Gregorian calendar math: leap years, day counts, weekdays, date arithmetic |
| [easing](packages/easing/) | Animation easing: linear, quad, cubic, sine, back, bounce |
| [format](packages/format/) | Display formatting: fixed decimals, thousands separators, money, byte sizes, durations, percents |
| [geometry](packages/geometry/) | 2D geometry: points, rectangles, circles, distance, containment, overlap tests |
| [math](packages/math/) | Small math helpers: abs/min/max/clamp, gcd/lcm, powers, primes, aggregates, Float sqrt |
| [noise](packages/noise/) | Deterministic value noise: 1D/2D value noise and fbm, seeded |
| [pathfind](packages/pathfind/) | Grid pathfinding: BFS shortest path over ASCII maps with walls, start, and goal |
| [random](packages/random/) | Deterministic seeded pseudo-random numbers: LCG, ranges, shuffle, choice |
| [stats](packages/stats/) | Descriptive statistics: mean/median/mode, variance/stddev, percentiles, correlation, regression |
| [strings](packages/strings/) | String utilities: join, repeat, search, replace, trim, pad, case conversion, word wrap |
| [units](packages/units/) | Unit conversions: temperature, length, weight, data size, time, speed, volume |
| [validate](packages/validate/) | Form-input validation: email, URL, numbers, length, character classes, password strength, IPv4 |
| [vec](packages/vec/) | 2D and 3D vector math: add/sub/scale/dot/cross/length/normalize/distance/lerp |

Imported action names share one global namespace in NEXA, so every
package prefixes its actions (`csv_`, `fmt_`, `arr_`, ...). See each
package's README for its API and its limits, stated plainly.

## License

MIT. See [LICENSE](LICENSE); each package folder carries the same
license.
