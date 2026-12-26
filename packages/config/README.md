# config

`key = value` config text with `[section]` headers for
[NEXA](https://github.com/NEXA-New-Language/nexa): read values (typed,
with fallbacks), set/remove keys while preserving comments, and list
keys and sections.

Pure NEXA: no FFI, no C, no dependencies. Every action is prefixed
because imported action names share one global namespace in NEXA — the
prefix keeps this package from colliding with your own actions or other
packages.

This package works on config *text* only and never touches files.
Pair it with the `load_text` / `save_text` builtins to persist
settings:

```nexa
var text = load_text("settings.cfg")
text = cfg_set(text, "window", "width", "1024")
save_text("settings.cfg", text)
```

## Usage

```sh
ilico add config
```

```nexa
import config

var text = "# app settings\nname = nexa\n[window]\nwidth = 800\n"
print(cfg_get(text, "", "name"))                 // nexa
print(cfg_get_int(text, "window", "width", 640)) // 800
var updated = cfg_set(text, "window", "height", "600")
print(cfg_get(updated, "window", "height"))      // 600
```

`import config` pulls in this package's entry file (`src/main.nexa`).
There is no namespacing syntax — after the import you call the prefixed
actions directly, as above. The empty section `""` means the top
level, before any `[section]` header.

## Format

```ini
# whole-line comment ( ; works too )
name = nexa
note = a # b = c

[window]
width = 800
```

- Whitespace around keys, values, and section names is trimmed.
- Only whole-line comments exist: `#` inside a value is part of the
  value, and a value may contain `=` (everything after the first `=`
  is the value).
- Keys and section names are case-sensitive.
- A duplicated key reads as its **last** value.
- Lines that are neither comment, blank, header, nor `key = value`
  are ignored by readers and preserved verbatim by `cfg_set` /
  `cfg_remove`. CRLF text reads correctly.

## API

| Action | Notes |
| --- | --- |
| `cfg_get(text, section, key)` | Value as `String`, or `""` if absent |
| `cfg_get_or(text, section, key, fallback)` | Fallback only when absent; a present-but-empty value returns `""` |
| `cfg_has(text, section, key)` | `Bool`; true even for an empty value |
| `cfg_get_int(text, section, key, fallback)` | Strict integer (sign + digits) or fallback |
| `cfg_get_float(text, section, key, fallback)` | Strict decimal (`.5`, `5.`, `-2.5e2` ok) or fallback |
| `cfg_get_bool(text, section, key, fallback)` | `true/false`, `yes/no`, `on/off`, `1/0`, case-insensitive; else fallback |
| `cfg_set(text, section, key, value)` | New text; see below |
| `cfg_remove(text, section, key)` | New text without that key's lines; unchanged if absent |
| `cfg_keys(text, section)` | `[String]`, first-appearance order, duplicates listed once |
| `cfg_sections(text)` | `[String]`, first-appearance order, top level not included |
| `cfg_self_check()` | Smoke test, returns `true` |

`cfg_set` behavior:

- Key already in the section: its first line is replaced with
  `key = value` and duplicate lines for that key in the section are
  removed. Comments and other lines are preserved.
- Key absent, section present: the line is added at the end of the
  section, before the next header (and before the section's trailing
  blank lines). With duplicated section headers, the last block is
  used. A new top-level key goes before the first header.
- Section absent: `[section]` and the line are appended at the end,
  with a blank line before the header when the text already has
  content.
- Output always ends with a newline; extra trailing blank lines
  already present are kept. `cfg_remove` instead preserves the rest
  line-for-line and returns the original text untouched when the key
  is absent.

## Failure behavior and honest limits

- **No quoting or escaping.** Values cannot contain a newline, and
  leading/trailing spaces in a value are trimmed when read back. Keys
  cannot contain `=`; section names cannot contain `]` or a newline.
  There are no inline comments, arrays, or nested sections.
- **Typed getters are strict on purpose.** `cfg_get_int` rejects
  `12x`, `1.5`, and `1 2`; `cfg_get_float` rejects `nan`, `inf`, hex,
  and underscores — all of these return the fallback rather than a
  lenient parse. Very large integers are handed to `parse_int` as-is;
  overflow behavior is the builtin's.
- **`cfg_get` cannot distinguish absent from empty** (both `""`) —
  that is what `cfg_has` / `cfg_get_or` are for.
- **Byte-based strings.** `len`/`char_at` work on bytes, so trimming
  and case-folding only affect ASCII; UTF-8 keys and values pass
  through unchanged.
- Every call re-scans the whole text. Fine for settings files; not a
  database.

## Development

```sh
ilico check   # type/syntax check of the library itself
ilico test    # assert-based tests in tests/test_config.nexa
```

Verified against NEXA 1.8.0 (x86_64 Linux, real execution). No dependencies.

## License

MIT — see [LICENSE](LICENSE).
