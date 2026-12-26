# stats

Descriptive statistics for [NEXA](https://github.com/NEXA-New-Language/nexa):
mean / median / mode, variance and standard deviation,
percentiles and quartiles, Pearson correlation, and simple linear
regression.

Pure NEXA: no FFI, no C, no dependencies. Every action is prefixed
because imported action names share one global namespace in NEXA — the
prefix keeps this package from colliding with your own actions or other
packages.

## Usage

```sh
ilico add stats
```

```nexa
import stats

print(stats_mean([1.0, 2.0, 3.0, 4.0]))                        // 2.5
print(stats_median([3.0, 1.0, 2.0]))                           // 2.0
print(stats_stddev([2.0, 4.0, 4.0, 4.0, 5.0, 5.0, 7.0, 9.0]))  // 2.0
print(stats_predict([1.0, 2.0, 3.0], [3.0, 5.0, 7.0], 10.0))   // 21.0
```

`import stats` pulls in this package's entry file (`src/main.nexa`).
There is no namespacing syntax — after the import you call the prefixed
actions directly, as above.

Inputs are `[Float]`, except `stats_mean_int`, which takes `[Int]` and
returns a `Float`. Input arrays are never mutated: actions that need
sorted data sort a copy.

## API

| Action | Notes |
| --- | --- |
| `stats_sum(xs)` / `stats_mean(xs)` | |
| `stats_mean_int(xs)` | `[Int]` in, `Float` out (see limits) |
| `stats_min(xs)` / `stats_max(xs)` / `stats_range(xs)` | Range is max − min |
| `stats_median(xs)` | 50th percentile; even counts average the middle two |
| `stats_mode(xs)` | Most frequent; ties go to the smaller value |
| `stats_variance(xs)` / `stats_stddev(xs)` | Population (divide by n) |
| `stats_variance_sample(xs)` / `stats_stddev_sample(xs)` | Sample (divide by n − 1); needs n ≥ 2 |
| `stats_percentile(xs, p)` | p clamped to [0, 100]; linear interpolation, numpy default method |
| `stats_q1(xs)` / `stats_q3(xs)` / `stats_iqr(xs)` | 25th / 75th percentile; IQR is q3 − q1 |
| `stats_correlation(xs, ys)` | Pearson r in [−1, 1]; constant side returns 0.0 |
| `stats_regression_slope(xs, ys)` | Least squares; constant xs returns 0.0 |
| `stats_regression_intercept(xs, ys)` | mean(ys) − slope · mean(xs); constant xs gives mean(ys) |
| `stats_predict(xs, ys, x)` | Fitted y at x; extrapolation allowed |
| `stats_sqrt(x)` | Newton's method (no sqrt builtin yet); negative aborts |
| `stats_close(a, b, eps)` | `\|a − b\| <= eps`, for comparing computed Floats |
| `stats_self_check()` | Smoke test, returns `true` |

Percentiles use `rank = p / 100 * (n - 1)` over the sorted copy with
linear interpolation between the neighboring values (the numpy
default), so p=0 is the min, p=100 is the max, and p=50 is exactly
`stats_median`.

## Failure behavior and honest limits

- **Empty input aborts** (failed assert) for every action, including
  `stats_sum` — there is no honest mean of nothing, and a made-up 0
  would hide bugs. Sample variance/stddev also abort below n = 2, and
  correlation below 2 pairs or on length mismatch (regression aborts
  on length mismatch too, but accepts a single pair).
- **Undefined cases return a documented value, not an abort:**
  correlation with a constant side is 0.0; regression with constant
  xs has slope 0.0 and intercept/predict equal to mean(ys).
- **Float equality is exact in `stats_mode`.** Values that differ by
  rounding count as different values, so mode is meant for data with
  genuinely repeated values. Computed results in general carry normal
  Float rounding — compare with `stats_close`, not `==`.
- **`stats_mean_int` converts via `parse_float(to_string(n))`**
  (NEXA has no Int→Float builtin yet). Exact below 2^53; beyond that
  the nearest Float is used.
- **O(n^2) sort and mode.** Fine for UI-sized arrays; not a
  large-data library. There is no streaming/online variant, no
  weighted statistics, and no distribution functions.

## Development

```sh
ilico check   # type/syntax check of the library itself
ilico test    # assert-based tests in tests/test_stats.nexa
```

Verified against NEXA 1.8.0 (x86_64 Linux, real execution). No dependencies.

## License

MIT — see [LICENSE](LICENSE).
