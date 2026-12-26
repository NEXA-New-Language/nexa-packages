# format

Display formatting for [NEXA](https://github.com/NEXA-New-Language/nexa):
fixed decimals, thousands separators, money, byte sizes, durations,
percents, and zero padding. Printing a Float directly shows the raw
binary value (`0.1 + 0.2` prints as `0.30000000000000004`); this
package produces the text a human expects instead.

Pure NEXA: no FFI, no C, no dependencies. Every action is prefixed
because imported action names share one global namespace in NEXA — the
prefix keeps this package from colliding with your own actions or other
packages.

## Usage

```sh
ilico add format
```

```nexa
import format

print(fmt_fixed(0.1 + 0.2, 2))              // 0.30
print(fmt_int(1234567))                     // 1,234,567
print(fmt_money_float(1234567.891, "$", 2)) // $1,234,567.89
print(fmt_bytes(1536))                      // 1.5 KB
print(fmt_duration(3661))                   // 1:01:01
```

`import format` pulls in this package's entry file (`src/main.nexa`).
There is no namespacing syntax — after the import you call the prefixed
actions directly, as above.

## API

Rounding is half away from zero on the absolute value
(`fmt_fixed(2.5, 0)` is `"3"`, `fmt_fixed(-2.5, 0)` is `"-3"`), and a
value that rounds to zero loses its minus sign
(`fmt_fixed(-0.001, 2)` is `"0.00"`, not `"-0.00"`). Every `decimals`
argument is clamped into `0..10`.

| Action | Notes |
| --- | --- |
| `fmt_int(n)` | Thousands separators: `1234567` → `"1,234,567"`, `-1234` → `"-1,234"` |
| `fmt_fixed(x, decimals)` | Float with exactly `decimals` fraction digits, no separators: `1234.567, 2` → `"1234.57"`, `1.0, 2` → `"1.00"` |
| `fmt_money(amount, symbol)` | Int amount, sign before symbol: `-1234, "¥"` → `"-¥1,234"` |
| `fmt_money_float(amount, symbol, decimals)` | Grouped integer part + fraction digits, carry included: `999.999, "$", 2` → `"$1,000.00"` |
| `fmt_bytes(n)` | 1024-based, one decimal: `512` → `"512 B"`, `1536` → `"1.5 KB"`, `1048576` → `"1.0 MB"`; units B/KB/MB/GB/TB/PB |
| `fmt_duration(seconds)` | Clock form: `45` → `"0:45"`, `125` → `"2:05"`, `3661` → `"1:01:01"` |
| `fmt_duration_short(seconds)` | Two largest units, truncated: `125` → `"2m 5s"`, `3661` → `"1h 1m"`, `90061` → `"1d 1h"`, `0` → `"0s"` |
| `fmt_percent(ratio, decimals)` | `0.1234, 1` → `"12.3%"`, `1.0, 0` → `"100%"` |
| `fmt_pad_zero(n, width)` | Zero-pad digits, sign outside: `7, 3` → `"007"`, `-7, 3` → `"-007"`, `1234, 2` → `"1234"` |
| `fmt_signed(n)` | `5` → `"+5"`, `-5` → `"-5"`, `0` → `"0"` |
| `fmt_self_check()` | Smoke test, returns `true` |

Negative inputs: `fmt_bytes(-1536)` is `"-1.5 KB"`,
`fmt_duration(-125)` is `"-2:05"`, `fmt_duration_short(-125)` is
`"-2m 5s"`. `fmt_duration` has no day field — hours keep counting
past 24 (`90061` → `"25:01:01"`). In `fmt_duration_short` a zero
second unit is omitted (`3600` → `"1h"`, `86400` → `"1d"`), so
smaller leftovers are truncated away (`3601` → `"1h"`).
`fmt_bytes` promotes a value that rounds up to `1024.0` of one unit
to `1.0` of the next (`1048575` → `"1.0 MB"`). `fmt_pad_zero` clamps
`width` into `0..100`.

## Failure behavior and honest limits

- **Rounding sees the stored binary Float, not the decimal you
  typed.** `1.005` is stored slightly below 1.005, so
  `fmt_fixed(1.005, 2)` is `"1.00"`, not `"1.01"`. This is the same
  behavior as printf in C; exact decimal rounding would need a
  decimal type NEXA does not have.
- **Large Floats lose exactness.** Results are exact while
  `|x| * 10^decimals` stays below about `9e15` (2^53) — so roughly
  `|x| < 9e15` at 0 decimals, `|x| < 9e13` at 2 decimals. Beyond
  that the last digits are whatever the binary value holds.
- **NaN and infinity are undefined** in `fmt_fixed`,
  `fmt_money_float`, and `fmt_percent`. Do not pass them.
- **`fmt_bytes` stops at PB.** Larger values just get bigger PB
  numbers (`1152921504606846975` → `"1024.0 PB"`). Byte counts above
  2^53 are also approximate, because the value passes through Float.
- **The most negative Int is undefined in `fmt_duration` /
  `fmt_duration_short`** (negating it overflows). `fmt_int`,
  `fmt_money`, `fmt_pad_zero`, and `fmt_signed` handle it, because
  they work from the digit string instead of negating.

## Development

```sh
ilico check   # type/syntax check of the library itself
ilico test    # assert-based tests in tests/test_format.nexa
```

Verified against NEXA 1.8.0 (x86_64 Linux, real execution). No dependencies.

## License

MIT — see [LICENSE](LICENSE).
