# easing

Animation easing functions for [NEXA](https://github.com/NEXA-New-Language/nexa):
linear, quad, cubic, sine, back, and bounce, each in / out / in-out.

Pure NEXA: no FFI, no C, no dependencies. Every action is prefixed
because imported action names share one global namespace in NEXA — the
prefix keeps this package from colliding with your own actions or other
packages.

## Usage

```sh
ilico add easing
```

```nexa
import easing

print(ease_cubic_out(0.5))    // 0.875
print(ease_bounce_out(0.5))   // 0.765625
// in a UI animation: value = start + (end - start) * ease_quad_in_out(t)
```

`import easing` pulls in this package's entry file (`src/main.nexa`).
There is no namespacing syntax — after the import you call the prefixed
actions directly, as above.

## API

Every action takes progress `t`, clamps it into [0.0, 1.0], and
returns eased progress. All families map 0 → 0 and 1 → 1.

| Family | Actions |
| --- | --- |
| Linear | `ease_linear(t)` |
| Quad | `ease_quad_in/out/in_out(t)` |
| Cubic | `ease_cubic_in/out/in_out(t)` |
| Sine | `ease_sine_in/out/in_out(t)` (Taylor cosine, ~1e-9) |
| Back | `ease_back_in/out/in_out(t)` (overshoots, by design) |
| Bounce | `ease_bounce_in/out/in_out(t)` |

Helpers: `ease_clamp01(t)`, `ease_cos_approx(x)` for x in [0, pi],
`ease_approx_equal(a, b)`, `ease_self_check()`.

## Failure behavior and honest limits

- **Back overshoots** outside [0.0, 1.0] in its output; clamp the
  result yourself if your animation cannot overshoot.
- **No elastic family**: it needs sin and a Float exponent, neither of
  which NEXA has yet. Sine uses a Taylor approximation instead.
- Input `t` outside [0.0, 1.0] is clamped, never an error.

## Development

```sh
ilico check   # type/syntax check of the library itself
ilico test    # assert-based tests in tests/test_easing.nexa
```

Verified against NEXA 1.7.0 (x86_64 Linux, real execution). No dependencies.

## License

MIT — see [LICENSE](LICENSE).
