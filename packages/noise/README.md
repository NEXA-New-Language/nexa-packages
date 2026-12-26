# noise

Deterministic value noise for [NEXA](https://github.com/NEXA-New-Language/nexa):
1D / 2D value noise and fbm, seeded, smoothstep-interpolated, in [0.0, 1.0).

Pure NEXA: no FFI, no C, no dependencies. Every action is prefixed
because imported action names share one global namespace in NEXA — the
prefix keeps this package from colliding with your own actions or other
packages.

## Usage

```sh
ilico add noise
```

```nexa
import noise

print(noise_value2(42, 1.5, 2.5))          // same every run
print(noise_fbm2(42, 0.35, 0.85, 4))       // terrain-style, 4 octaves
```

`import noise` pulls in this package's entry file (`src/main.nexa`).
There is no namespacing syntax — after the import you call the prefixed
actions directly, as above.

## API

Same seed + same coordinates → same value, on every platform.
Scale coordinates down for larger features
(`noise_fbm2(seed, x * 0.01, y * 0.01, 4)`).

| Action | Notes |
| --- | --- |
| `noise_value1(seed, x)` | 1D value noise, [0.0, 1.0) |
| `noise_value2(seed, x, y)` | 2D value noise, [0.0, 1.0) |
| `noise_fbm1(seed, x, octaves)` | Octaves 1..8, normalized |
| `noise_fbm2(seed, x, y, octaves)` | Octaves 1..8, normalized |
| `noise_hash1(seed, xi)` / `noise_hash2(seed, xi, yi)` | Lattice hash, [0.0, 1.0) |
| `noise_floor_to_int(x)`, `noise_int_to_float(n)` | Conversion helpers |
| `noise_self_check()` | Smoke test |
| `noise_smoothstep(t)`, `noise_lerp(a, b, t)` | Interpolation helpers |
| `noise_floor_mod(a, b)`, `noise_mix_state(h)` | Hash helpers |

## Failure behavior and honest limits

- **Value noise, not Perlin/simplex**: slightly blobbier, much
  simpler, and honest about it. No gradient noise yet.
- Coordinates must satisfy |x|, |y| < 1e9 (asserted). Lattice
  coordinates are reduced mod 1000003 in the hash, so the pattern
  repeats with that period in lattice space.
- The hash is modular arithmetic (NEXA has no bitwise operators);
  it is a visual hash, not a cryptographic one.
- fbm lacunarity (2.0) and gain (0.5) are fixed.

## Development

```sh
ilico check   # type/syntax check of the library itself
ilico test    # assert-based tests in tests/test_noise.nexa
```

Verified against NEXA 1.7.0 (x86_64 Linux, real execution). No dependencies.

## License

MIT — see [LICENSE](LICENSE).
