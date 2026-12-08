<h1 align="center">fmt.mq</h1>

Python-style format specs and string templates, implemented as an [mq](https://github.com/harehare/mq) module.

## Installation

### `mq module add` (recommended)

Downloads the module and pins it in `mq.lock`. Saved modules are imported by name and need no `--allow-http-import`.

```sh
mq module add github.com/harehare/fmt.mq           # ./vendor/fmt.mq
mq module add --global github.com/harehare/fmt.mq # ~/.config/mq/fmt.mq
```

Pin to a specific release with `@vX.Y.Z`, then use `mq module update` to move to the latest tag.

```sh
mq module add github.com/harehare/fmt.mq@v0.1.0
```

After a fresh clone, restore pinned modules with `mq module install`.

### HTTP Import (no local installation needed)

HTTP imports are disabled by default; pass `--allow-http-import` to import directly from GitHub:

```sh
mq --allow-http-import -I null 'import "github.com/harehare/fmt.mq" | fmt::spec(3.14159, ">8.2f")'
```

### Manual

Copy `fmt.mq` to your mq module directory, or place it anywhere and reference it with `-L`.

```sh
cp fmt.mq ~/.config/mq/
```

## Usage

```mq
import "fmt"
| fmt::spec(3.14159, ">8.2f")                              # "    3.14"
| fmt::spec(255, "#06x")                                   # "0x00ff"
| fmt::format("{:>6.2f}|{:05d}", [3.14159, 42])            # "  3.14|00042"
| fmt::format("{name}: {n:,}", {"name": "x", "n": 1234567}) # "x: 1,234,567"
```

## API

### `spec(value, spec)`

Formats one value with a format spec, like Python's `format(value, spec)`.

```
[[fill]align][sign][#][0][width][,|_][.precision][type]
```

| Part | Values |
|---|---|
| fill | any single character |
| align | `<` `>` `^` `=` (`=` pads between sign and digits) |
| sign | `+` `-` ` ` |
| `#` | `0x` `0o` `0b` prefix |
| `0` | zero padding |
| grouping | `,` (decimal) or `_` (decimal groups of 3, `x` `o` `b` groups of 4) |
| precision | decimals for `f` `e` `%`, truncation for strings |
| type | `s` `d` `f` `F` `e` `E` `x` `X` `o` `b` `%` |

With no type, strings are used as is and other values go through `to_string`.
Invalid specs and type mismatches (for example `d` with a string or a non-integer) raise an error.

### `format(template, args)`

Expands `{}`, `{0}` and `{name}` fields, each with an optional `:spec`. `{{` and `}}` are literal braces.
`args` is an array for positional fields or a dict for named fields.

## Differences from Python

- `f`, `e` and `%` round half away from zero (`2.675` gives `2.68`).
- Zero padding is applied after grouping, so `{:010,d}` has no commas in the padding.
- Width counts graphemes, not display columns.
- Integers beyond 2^53 lose precision.
- `g`, `n`, `c`, `!r`, attribute access and nested fields (`{:{w}}`) are not supported.
- Mixing `{}` and `{0}` is not checked, and stray braces are left as is.

## Testing

```sh
mq-test fmt_tests.mq
```
