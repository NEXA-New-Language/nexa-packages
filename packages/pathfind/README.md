# pathfind

Grid pathfinding for [NEXA](https://github.com/NEXA-New-Language/nexa):
breadth-first search (BFS) shortest paths over ASCII maps, for roguelikes,
tile games, and maze-like levels.

Pure NEXA: no FFI, no C, no dependencies. Every action is prefixed
because imported action names share one global namespace in NEXA — the
prefix keeps this package from colliding with your own actions or other
packages.

## Usage

```sh
ilico add pathfind
```

```nexa
import pathfind

var grid = ["S..", "##.", "G.."]
print(path_length(grid))        // 6
print(path_reachable(grid))     // true
print(len(path_find(grid)))     // 14 (7 points, flattened [x, y, x, y, ...])
```

`import pathfind` pulls in this package's entry file (`src/main.nexa`).
There is no namespacing syntax — after the import you call the prefixed
actions directly, as above.

## Grid format

A grid is a `[String]` of rows. Coordinates are `x` = column, `y` = row,
with `(0, 0)` at the top-left. Movement is 4-directional (no diagonals)
and every step costs 1, so BFS gives a shortest path in steps.

| Character | Meaning |
| --- | --- |
| `#` | Wall |
| `.` or ` ` (space) | Free |
| `S` | Start (also free to walk on) |
| `G` | Goal (also free to walk on) |

Only `#` blocks: any other character is free too. Paths come back as a
flat `[Int]` array `[x0, y0, x1, y1, ...]` including both endpoints, so
point `i` is `path[i * 2]`, `path[i * 2 + 1]`.

## API

| Action | Notes |
| --- | --- |
| `path_width(grid)` | Longest row length; `0` for an empty grid |
| `path_height(grid)` | Row count |
| `path_is_wall(grid, x, y)` | `#`, past a short row's end, or outside the grid |
| `path_is_free(grid, x, y)` | Inside the grid and not a wall |
| `path_find(grid)` | Flat path from first `S` to first `G`; empty array if none |
| `path_length(grid)` | Steps (edges) `S`→`G`; adjacent is `1`, no path is `-1` |
| `path_reachable(grid)` | `Bool` |
| `path_find_between(grid, sx, sy, gx, gy)` | Coordinate version; start == goal gives `[sx, sy]` |
| `path_distance_between(grid, sx, sy, gx, gy)` | Steps; same cell is `0`, no path is `-1` |
| `path_self_check()` | Smoke test, returns `true` |

## Failure behavior and honest limits

- **No path is a value, not an error**: empty array from the `find`
  actions, `-1` from the length actions, `false` from
  `path_reachable`. Missing `S`/`G`, a wall or out-of-bounds endpoint,
  and a sealed-off goal all behave this way.
- **ASCII only.** Cells are bytes (`char_at` / `len` are byte-based in
  NEXA), so a multi-byte character occupies several cells and will not
  behave as one tile.
- **Ragged rows**: cells past the end of a short row count as walls, as
  does everything outside the grid. Internal arrays are sized
  `width × height` using the longest row, so very ragged grids waste
  some memory.
- **Multiple `S` / `G`**: the first in reading order (top row first,
  left to right) wins; the rest are ordinary free cells.
- **Any non-`#` character is free**, including typos. A stray letter in
  your map is a floor tile, not an error.
- **No diagonals, no terrain costs.** Every step is 4-directional and
  costs 1; there is no weighted search (Dijkstra/A*) in this package.
- **Which shortest path you get is not guaranteed** when several exist
  — only its length is. Do not depend on the exact route between equal
  options.
- Each call runs a fresh BFS. If you need both the path and its length,
  call `path_find` once and derive steps from `len(path)` instead of
  also calling `path_length`. Time and memory are linear in
  `width × height`.

## Development

```sh
ilico check   # type/syntax check of the library itself
ilico test    # assert-based tests in tests/test_pathfind.nexa
```

Verified against NEXA 1.8.0 (x86_64 Linux, real execution). No dependencies.

## License

MIT — see [LICENSE](LICENSE).
