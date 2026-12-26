# color

RGB / HSL / HSV color conversion for [NEXA](https://github.com/NEXA-New-Language/nexa):
convert, blend, grayscale, lighten / darken, invert.

Pure NEXA: no FFI, no C, no dependencies. Every action is prefixed
because imported action names share one global namespace in NEXA — the
prefix keeps this package from colliding with your own actions or other
packages.

## Usage

```sh
ilico add color
```

```nexa
import color

var steel = color_rgb(0.2, 0.4, 0.6)
var hsl = color_rgb_to_hsl(steel)
print(hsl.h)    // 210.0
print(color_lighten(steel, 0.1).r)
```

`import color` pulls in this package's entry file (`src/main.nexa`).
There is no namespacing syntax — after the import you call the prefixed
actions directly, as above.

## API

Structs: `Rgb { r, g, b }`, `Hsl { h, s, l }`, `Hsv { h, s, v }`.
Channels are Floats in [0.0, 1.0]; hue is degrees in [0.0, 360.0].

| Action | Notes |
| --- | --- |
| `color_rgb(r, g, b)` / `color_hsl(h, s, l)` / `color_hsv(h, s, v)` | Range-checked constructors |
| `color_rgb_to_hsl(c)` / `color_hsl_to_rgb(c)` | Conversions |
| `color_rgb_to_hsv(c)` / `color_hsv_to_rgb(c)` | Conversions |
| `color_lerp(a, b, t)` | t clamped to [0, 1] |
| `color_grayscale(c)` | Rec. 709 luma |
| `color_lighten(c, amount)` / `color_darken(c, amount)` | HSL lightness shift, clamped |
| `color_invert(c)` | 1 - channel |
| `color_approx_equal(a, b, eps)` | Per-channel |
| `color_self_check()` | Smoke test |
| `color_abs/clamp01/min_float/max_float` | Float helpers |
| `color_hue_degrees(...)`, `color_from_hue_chroma(h, c, m)` | Conversion helpers |

## Failure behavior and honest limits

- **No hex strings** (`"#336699"`): NEXA has no string parsing or
  number-to-string conversion yet. Colors are Float structs only.
- **Struct names `Rgb` / `Hsl` / `Hsv` are taken** by this package.
- Constructors abort (assert) on out-of-range channels.
- No alpha channel, no gamma correction: values are plain sRGB-space
  numbers, conversions are the standard HSL/HSV formulas.

## Development

```sh
ilico check   # type/syntax check of the library itself
ilico test    # assert-based tests in tests/test_color.nexa
```

Verified against NEXA 1.7.0 (x86_64 Linux, real execution). No dependencies.

## License

MIT — see [LICENSE](LICENSE).
