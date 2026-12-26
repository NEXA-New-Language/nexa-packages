# validate

Form-input validation for [NEXA](https://github.com/NEXA-New-Language/nexa):
email and URL shape, integer/float strings, presence and length,
character classes, a simple password-strength score, numeric ranges,
hex colors and IPv4 addresses.

Pure NEXA: no FFI, no C, no dependencies. Every action is prefixed
because imported action names share one global namespace in NEXA — the
prefix keeps this package from colliding with your own actions or other
packages. The internal helpers are prefixed too.

These are shape checks for form input, not full RFC parsers — see
"Failure behavior and honest limits" for exactly what is and is not
checked.

## Usage

```sh
ilico add validate
```

```nexa
import validate

print(valid_email("user@example.com"))        // true
print(valid_email("user..name@example.com"))  // false
print(valid_url("https://example.com:8080/path")) // true
print(valid_is_float(".5"))                   // true
print(valid_password_strength("Abcdef1!"))    // 4
print(valid_is_ipv4("256.1.1.1"))             // false
```

`import validate` pulls in this package's entry file (`src/main.nexa`).
There is no namespacing syntax — after the import you call the prefixed
actions directly, as above.

## API

| Action | Notes |
| --- | --- |
| `valid_email(s)` | Exactly one `@`; local part letters/digits and `.` `_` `%` `+` `-` (no spaces), not starting/ending with a dot, no consecutive dots; domain letters/digits/dots/hyphens with at least one dot, not starting/ending with a dot, no consecutive dots, 2+ characters after the last dot |
| `valid_url(s)` | `http://` or `https://` only (ftp etc. are `false`, scheme is case-sensitive); no whitespace; host is letters/digits/dots/hyphens containing a dot, or exactly `localhost`; optional `:port` (digits only) and `/path` |
| `valid_is_int(s)` | Optional `+`/`-`, then digits only; `""`, `" 12"`, `"1.0"` are `false` |
| `valid_is_float(s)` | Optional sign, digits with at most one dot and at least one digit, optional `e`/`E` exponent; `"5."`, `".5"` and plain `"5"` are `true`, `"."` and `"1e"` are `false` |
| `valid_is_number(s)` | `valid_is_int(s)` or `valid_is_float(s)` |
| `valid_non_empty(s)` | Byte length > 0 (a string of spaces is `true`) |
| `valid_not_blank(s)` | `false` for `""` and for space/tab/newline/CR only |
| `valid_length_between(s, min, max)` | Byte length in `[min, max]`, inclusive |
| `valid_min_length(s, min)` / `valid_max_length(s, max)` | Byte length at least / at most the bound |
| `valid_is_alpha(s)` | ASCII letters only; `""` is `false` |
| `valid_is_digits(s)` | ASCII digits only; `""` is `false` |
| `valid_is_alnum(s)` | ASCII letters and digits only; `""` is `false` |
| `valid_has_digit(s)` / `valid_has_upper(s)` / `valid_has_lower(s)` | Contains at least one ASCII digit / upper-case / lower-case letter |
| `valid_has_symbol(s)` | Contains a byte that is not a letter, digit or blank |
| `valid_password_strength(s)` | `Int` 0..4: +1 byte length ≥ 8, +1 upper and lower case, +1 digit, +1 symbol |
| `valid_in_range_int(v, lo, hi)` | `Int` in `[lo, hi]`, inclusive |
| `valid_in_range_float(v, lo, hi)` | `Float` in `[lo, hi]`, inclusive; write `0.0`, not `0` |
| `valid_is_hex_color(s)` | `#RGB` or `#RRGGBB`, hex digits either case; `#` required |
| `valid_is_ipv4(s)` | Four dot-separated parts, each 1–3 digits, value 0..255; leading zeros allowed (`"01"` is fine) |
| `valid_self_check()` | Smoke test of every action, returns `true` |

## Failure behavior and honest limits

- **ASCII-oriented, byte-based.** NEXA strings are bytes: `len` counts
  bytes and `char_at` returns one byte. So lengths count a Japanese
  character as 3, and multi-byte text fails `valid_is_alpha` /
  `valid_is_alnum` / `valid_email` / `valid_url` (each byte is not an
  ASCII letter). Conversely, each byte of a multi-byte character counts
  as a "symbol" for `valid_has_symbol` and `valid_password_strength`,
  and toward the password length. If your form takes Japanese names,
  use `valid_not_blank` and byte-length limits you have chosen with
  that in mind — there is no Unicode-aware check here.
- **Email is a shape check, not RFC 5322.** Quoted local parts
  (`"a b"@example.com`), IP-literal domains (`user@[127.0.0.1]`) and
  non-ASCII addresses are rejected. Some invalid addresses pass: the
  part after the last dot only needs 2+ characters (digits allowed),
  and a domain label may start or end with a hyphen. A `true` result
  also does not mean the mailbox exists.
- **URL is a shape check.** Only `http://` / `https://`, lower-case.
  Userinfo (`http://user@example.com`) is rejected. The port only has
  to be digits — there is no 0..65535 range check. The host needs a
  dot or must be `localhost`, so intranet names like `http://printer`
  and IPv6 literals are `false`; an IPv4 host such as
  `http://192.168.0.1/` passes the host character rules. Anything
  except whitespace is allowed in the path.
- **Numbers are stricter than `parse_int` / `parse_float`.** No
  surrounding whitespace, no thousands separators, no hex, no
  `inf`/`nan`. `valid_is_float("5")` is `true` (a plain integer string
  is a valid float string). Neither check bounds the magnitude, so a
  100-digit integer string passes `valid_is_int` even though parsing
  it would overflow.
- **Password strength is a rough shape hint, not a security
  guarantee.** It knows nothing about dictionary words, repeats,
  keyboard patterns or leaked passwords; `"Password1!"` scores 4.
  Use it for a form meter, not as proof a password is safe.
- **Ranges with `lo > hi` are always `false`**, as is
  `valid_length_between` with `min > max`; the bounds are not swapped
  for you.
- **IPv4 only.** No IPv6. Leading zeros are accepted, which some other
  parsers read as octal — normalize before handing the string to them.

## Development

```sh
ilico check   # type/syntax check of the library itself
ilico test    # assert-based tests in tests/test_validate.nexa
```

Verified against NEXA 1.8.0 (x86_64 Linux, real execution). No dependencies.

## License

MIT — see [LICENSE](LICENSE).
