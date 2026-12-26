# vec

2D and 3D vector math for [NEXA](https://github.com/NEXA-New-Language/nexa):
add / sub / scale / dot / cross / length / normalize / distance / lerp.

Pure NEXA: no FFI, no C, no dependencies. Every action is prefixed
because imported action names share one global namespace in NEXA — the
prefix keeps this package from colliding with your own actions or other
packages.

## Usage

```sh
ilico add vec
```

```nexa
import vec

var a = vec2_new(3.0, 4.0)
print(vec2_length(a))                    // 5.0
var u = vec2_normalize(a)                // (0.6, 0.8)
print(vec3_cross(vec3_new(1.0, 0.0, 0.0), vec3_new(0.0, 1.0, 0.0)).z)  // 1.0
```

`import vec` pulls in this package's entry file (`src/main.nexa`).
There is no namespacing syntax — after the import you call the prefixed
actions directly, as above.

## API

Vectors are structs: `Vec2 { x: Float, y: Float }` and
`Vec3 { x: Float, y: Float, z: Float }`. Components must be Float
literals (`3.0`, not `3`) — NEXA has no Int → Float conversion.

| Action | Notes |
| --- | --- |
| `vec2_new(x, y)` / `vec3_new(x, y, z)` | Constructors |
| `vec2_add/sub/scale/negate` (+`vec3_`) | Return new vectors; inputs unchanged |
| `vec2_dot(a, b)` / `vec3_dot(a, b)` | Float |
| `vec3_cross(a, b)` | Right-handed cross product |
| `vec2_length` / `vec2_length_squared` (+`vec3_`) | Newton sqrt |
| `vec2_normalize(a)` (+`vec3_`) | Unit vector; zero vector aborts |
| `vec2_distance(a, b)` (+`vec3_`) | Float |
| `vec2_lerp(a, b, t)` (+`vec3_`) | t not clamped; extrapolates |
| `vec2_approx_equal(a, b, eps)` (+`vec3_`) | Component-wise |
| `vec_sqrt(x)`, `vec_abs(x)`, `vec_self_check()` | Helpers |

## Failure behavior and honest limits

- **Struct names `Vec2` / `Vec3` are taken** by this package; do not
  declare your own with those names in the same program.
- **Structs alias**: `let b = a` shares the block, so writing `b.x`
  changes `a.x`. Package operations never mutate their inputs.
- Normalizing the zero vector aborts (assert) instead of returning a
  made-up direction.
- No Int components, no matrices, no rotation (needs trig).

## Development

```sh
ilico check   # type/syntax check of the library itself
ilico test    # assert-based tests in tests/test_vec.nexa
```

Verified against NEXA 1.7.0 (x86_64 Linux, real execution). No dependencies.

## License

MIT — see [LICENSE](LICENSE).
