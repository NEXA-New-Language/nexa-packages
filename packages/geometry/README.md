# geometry

2D geometry for [NEXA](https://github.com/NEXA-New-Language/nexa):
points, axis-aligned rectangles, and circles — distance, containment,
overlap, intersection area, and clamping.

Pure NEXA: no FFI, no C, no dependencies. Every action is prefixed
because imported action names share one global namespace in NEXA — the
prefix keeps this package from colliding with your own actions or other
packages.

## Usage

```sh
ilico add geometry
```

```nexa
import geometry

var a = geo_point(0.0, 0.0)
var b = geo_point(3.0, 4.0)
print(geo_distance(a, b))                // 5.0
print(geo_point_in_rect(b, geo_rect(0.0, 0.0, 3.0, 4.0)))  // true (corner counts as inside)
print(geo_rect_intersection_area(geo_rect(0.0, 0.0, 4.0, 4.0), geo_rect(2.0, 2.0, 4.0, 4.0)))  // 4.0
```

`import geometry` pulls in this package's entry file (`src/main.nexa`).
There is no namespacing syntax — after the import you call the prefixed
actions directly, as above.

## API

Shapes are structs: `GeoPoint { x: Float, y: Float }`,
`GeoRect { x: Float, y: Float, w: Float, h: Float }` (`x, y` is one
corner, `w, h` extend from it), and
`GeoCircle { cx: Float, cy: Float, r: Float }`. Coordinates must be
Float literals (`3.0`, not `3`) — NEXA has no Int → Float conversion.
Operations return new structs and never mutate their inputs.

| Action | Notes |
| --- | --- |
| `geo_point(x, y)` / `geo_rect(x, y, w, h)` / `geo_circle(cx, cy, r)` | Constructors |
| `geo_pi()` | `3.141592653589793` |
| `geo_distance(a, b)` / `geo_distance_squared(a, b)` | Euclidean; squared skips the sqrt |
| `geo_manhattan(a, b)` | `\|dx\| + \|dy\|` |
| `geo_midpoint(a, b)` | New `GeoPoint` |
| `geo_lerp_point(a, b, t)` | t not clamped; extrapolates (same as `vec2_lerp`) |
| `geo_point_in_rect(p, r)` | Boundary counts as inside |
| `geo_point_in_circle(p, c)` | Boundary counts as inside |
| `geo_rects_overlap(a, b)` | Touching along an edge/corner counts as overlapping |
| `geo_rect_intersection_area(a, b)` | Overlap area; `0.0` if separate or only touching |
| `geo_rect_area(r)` / `geo_rect_perimeter(r)` | Never negative |
| `geo_rect_center(r)` | New `GeoPoint` |
| `geo_rect_contains_rect(outer, inner)` | Boundary included; a rect contains itself |
| `geo_clamp_point_to_rect(p, r)` | Nearest point inside `r`, as a new `GeoPoint` |
| `geo_circles_overlap(a, b)` | Touching counts; one inside the other also counts |
| `geo_circle_area(c)` / `geo_circle_circumference(c)` | `pi * r^2` / `2 * pi * r` |
| `geo_circle_contains_circle(outer, inner)` | Boundary included; internal tangency counts |
| `geo_rect_circle_overlap(r, c)` | Nearest-point (clamp) test; touching counts |
| `geo_sqrt(x)`, `geo_abs(x)`, `geo_min(a, b)`, `geo_max(a, b)` | Float helpers |
| `geo_self_check()` | Smoke test, returns `true` |

## Failure behavior and honest limits

- **Negative `w` / `h` are normalized**, not rejected:
  `geo_rect(10.0, 10.0, -4.0, -2.0)` is the same region as
  `geo_rect(6.0, 8.0, 4.0, 2.0)` in every action. Likewise a negative
  radius is used as its absolute value everywhere, circumference
  included. If negative sizes mean a bug in your code, this package
  will not catch it.
- **Boundaries are inclusive everywhere** (see the table). Note the one
  asymmetry: two rects that only touch *overlap* (`true`) but their
  intersection *area* is `0.0`.
- **No epsilon.** Boundary tests compare computed Floats directly, so a
  point that is mathematically on a circle but arrived there through
  rounding can land just outside. Keep your own margin if that matters.
- **Struct names `GeoPoint` / `GeoRect` / `GeoCircle` are taken** by
  this package; do not declare your own with those names in the same
  program.
- **Structs alias**: `let b = a` shares the block, so writing `b.x`
  changes `a.x`. Package operations never mutate their inputs.
- `geo_sqrt` of a negative number aborts (failed assert) instead of
  returning a made-up value.
- Axis-aligned rects only. No rotated rects, lines/segments, polygons,
  angles, or trig — NEXA has no trig builtins to build them on yet.
- Squared distances overflow for extremely large coordinates (Float
  range); game/UI-scale coordinates are fine.

## Development

```sh
ilico check   # type/syntax check of the library itself
ilico test    # assert-based tests in tests/test_geometry.nexa
```

Verified against NEXA 1.8.0 (x86_64 Linux, real execution). No dependencies.

## License

MIT — see [LICENSE](LICENSE).
