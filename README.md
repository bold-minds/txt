# txt

Outcome-named string formatting and manipulation for Go: `{}` templates, named format verbs, and one-call helpers for the string operations the standard library leaves to multi-line idioms.

[![tests](https://github.com/bold-minds/txt/actions/workflows/test.yaml/badge.svg?branch=main)](https://github.com/bold-minds/txt/actions/workflows/test.yaml)
[![coverage](https://img.shields.io/endpoint?url=https://gist.githubusercontent.com/clairevnext/5cd623d2af99c954a868dc9eb3a59706/raw/coverage.json)](https://github.com/bold-minds/txt/actions/workflows/test.yaml)
[![Go Reference](https://pkg.go.dev/badge/github.com/bold-minds/txt.svg)](https://pkg.go.dev/github.com/bold-minds/txt)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

## Why

`fmt` speaks in verbs (`%x`, `%.2f`) and `strings` needs a few lines for common jobs: text between two delimiters, collapsed whitespace, a substring that cannot panic, a truncation with a suffix. `txt` gives each of those one call with a name that says what it produces, plus `crypto/rand`-backed random strings. It is one file of 24 functions and 12 format values, using only the standard library.

## Install

```bash
go get github.com/bold-minds/txt
```

Requires Go 1.21 or later.

## Quick start

```go
package main

import (
	"fmt"

	"github.com/bold-minds/txt"
)

func main() {
	// {} placeholders instead of %d / %s / %v
	fmt.Println(txt.Format("user {} connected from {}:{}", 42, "192.168.0.1", 8080))

	// Named format verbs instead of %x, %b, %.2f
	fmt.Println(txt.FormatAs(txt.Hex, 255))
	fmt.Println(txt.FormatAs(txt.Binary, 42))
	fmt.Println(txt.FormatAs(txt.Float.Precision(2), 3.14159))

	// Text between two delimiters
	fmt.Println(txt.Between("GET /api/users/42/profile HTTP/1.1", "/users/", "/"))

	// Collapse whitespace runs and trim
	fmt.Println(txt.Squish("  the   quick\tbrown\n\nfox"))

	// Substring by runes, with negative start
	fmt.Println(txt.Substring("héllo world", 1, 4))
	fmt.Println(txt.Substring("hello", -3, 3))

	// Truncate to a byte budget; the second result is what was cut
	short, _ := txt.Truncate("The quick brown fox", 12, "...")
	fmt.Println(short)

	// Several steps as one pipeline
	fmt.Println(txt.Mutate("  [ the   quick   brown fox jumps ]  ",
		txt.Squish, txt.BetweenOp("[ ", " ]"), txt.TruncateOp(12, "...")))
}
```

Output:

```
user 42 connected from 192.168.0.1:8080
ff
101010
3.14
42
the quick brown fox
éllo
llo
The quick...
the quick...
```

## API

### Formatting

| Function | What it does |
|---|---|
| `Format(template string, args ...any) string` | Replaces each `{}` with the next argument: integers as decimals, floats with `%g`, errors as `Error: <msg>`, `nil` as `<nil>`, anything else with `%v`. Extra arguments are ignored; placeholders without an argument stay as `{}`. |
| `FormatAs(f FmtType, values ...any) string` | Formats each value with the verb `f` wraps; several values are joined with a space. |
| `(f FmtType) Precision(p int) FmtType` | A copy of `f` with precision `p` (decimal places for `Float`/`Scientific`, characters for `Quoted`/`Hex`). Negative `p` counts as 0. Never changes the exported values. |
| `Print(args ...any)` | Prints to stdout with a newline, in one of three modes (below). |

`FmtType` is an opaque struct. The exported values:

| Value | Verb | Value | Verb |
|---|---|---|---|
| `Binary` | `%b` | `Scientific` | `%e` |
| `Octal` | `%o` | `ScientificUpper` | `%E` |
| `Hex` | `%x` | `Quoted` | `%q` |
| `HexUpper` | `%X` | `Unicode` | `%U` |
| `Char` | `%c` | `Type` | `%T` |
| `Float` | `%f` | `Pointer` | `%p` |

`Print` picks its mode from the arguments, checked in this order:

1. **Map mode**: exactly two arguments, a string and a `map[string]any`. Each `{key}` in the string is replaced from the map.
2. **Format mode**: the first argument is a string containing `{}`. The rest fill the placeholders, as with `Format`.
3. **Multi-line mode**: anything else. Each argument is printed on its own line.

```go
txt.Print("Hello {name}, you are {age}", map[string]any{"name": "Alice", "age": 30}) // Hello Alice, you are 30
txt.Print("user {} logged in", 42)                                                   // user 42 logged in
txt.Print("line 1", "line 2")                                                        // two lines
```

### String helpers

| Function | What it does |
|---|---|
| `Between(s, start, end string) string` | The text between the first `start` and the next `end` after it; `""` if either is missing. An empty `start` means the beginning of `s`, an empty `end` the end. |
| `Squish(s string) string` | Every whitespace run becomes one space, and the ends are trimmed. Same as `strings.Join(strings.Fields(s), " ")`. |
| `Substring(s string, start, length int) string` | `length` runes from rune index `start`. Negative `start` counts from the end; out-of-range values clamp; `length <= 0` gives `""`. |
| `Truncate(s string, maxLen int, suffix string) (kept, removed string)` | If `s` is longer than `maxLen` bytes, `kept` is a prefix plus `suffix`, at most `maxLen` bytes in all, and `removed` is the part of `s` that was dropped. If `maxLen <= len(suffix)`, `kept` is the first `maxLen` bytes of `suffix` and `removed` is all of `s`. |

```go
kept, removed := txt.Truncate("Hello world", 8, "...") // "Hello...", " world"
kept, removed = txt.Truncate("short", 20, "...")       // "short", ""
kept, removed = txt.Truncate("abcdef", 2, "...")       // "..", "abcdef"
kept, removed = txt.Truncate("anything", -1, "...")    // "", "anything"
```

`Truncate` counts bytes, so it can split a multibyte UTF-8 character. For non-ASCII text, bound the length with `Substring` first.

### `Mutate`: composable pipelines

`Mutate` runs a string through a list of steps in order. A step is a `MutateOption`, which is just `func(string) string`, so `txt.Squish` and functions such as `strings.ToUpper` work as steps directly. The `*Op` constructors turn the helpers that take parameters into steps.

| Identifier | What it is |
|---|---|
| `Mutate(s string, opts ...MutateOption) string` | Applies `opts` to `s` in order. No options: returns `s`. |
| `type MutateOption func(string) string` | One step. |
| `BetweenOp(start, end string) MutateOption` | `Between` as a step. |
| `SubstringOp(start, length int) MutateOption` | `Substring` as a step. |
| `TruncateOp(maxLen int, suffix string) MutateOption` | `Truncate` as a step; keeps `kept` and discards `removed`. |

```go
package main

import (
	"fmt"
	"strings"

	"github.com/bold-minds/txt"
)

func main() {
	clean := txt.Mutate("  [ the   quick   brown fox jumps ]  ",
		txt.Squish,                // "[ the quick brown fox jumps ]"
		txt.BetweenOp("[ ", " ]"), // "the quick brown fox jumps"
		txt.TruncateOp(12, "..."), // "the quick..."
		strings.ToUpper,           // "THE QUICK..."
	)
	fmt.Println(clean)
	fmt.Println(txt.Mutate("héllo wörld", txt.SubstringOp(-5, 5)))
}
```

Output:

```
THE QUICK...
wörld
```

### Random strings

| Function | What it does |
|---|---|
| `Random(maxLen int, opts ...RandomOption) string` | `maxLen` characters drawn with `crypto/rand` (rejection sampling, so no modulo bias) from the charset the options build. Default charset: letters, digits and the `Symbols()` set. Returns `""` if the charset ends up empty. |
| `type RandomOption interface{ ... }` | An option for `Random`; build one with the functions below. |

| Charset | Characters | Modifier | Effect |
|---|---|---|---|
| `All()` | letters, digits and symbols (default) | `Include(chars ...byte)` | Adds characters. |
| `AlphaNum()` | letters and digits | `Exclude(chars ...byte)` | Removes characters, after `Include`. |
| `Letters()` | `A`–`Z`, `a`–`z` | `AlphaStart()` | The first character is a letter (ignored if the charset has none). |
| `Lowercase()` | `a`–`z` | `RandomLength()` | Length is random in `[1, maxLen]` instead of exactly `maxLen`. |
| `Uppercase()` | `A`–`Z` | | |
| `Numbers()` | `0`–`9` | | |
| `Symbols()` | `!@#$%^&*()_+-=[]{}\|;:,.<>?` | | |
| `Chars(chars ...byte)` | exactly these (duplicates removed) | | |

```go
code := txt.Random(8, txt.AlphaNum(), txt.AlphaStart())                       // e.g. "K3x9aB2p"
token := txt.Random(16, txt.AlphaNum(), txt.Exclude('0', 'O', 'I', 'l', '1')) // no look-alike characters
pin := txt.Random(6, txt.Numbers())                                           // e.g. "517941"
```

`Random` suits invite codes, correlation IDs and test fixtures. It is not a key-derivation function; use `crypto/rand` directly for keys. It panics only if `crypto/rand.Read` fails.

## Benchmarks

`go test -bench . -benchmem -run '^$' -count 1` on an Intel Core Ultra 9 275HX, Go 1.26.0, linux/amd64:

```
BenchmarkFormat_NoArgs-24                	1000000000	         0.6819 ns/op	       0 B/op	       0 allocs/op
BenchmarkFormat_SingleArg-24             	33029094	        37.32 ns/op	      24 B/op	       1 allocs/op
BenchmarkFormat_MultipleArgs-24          	23463585	        47.08 ns/op	      20 B/op	       2 allocs/op
BenchmarkFormatAs_Hex-24                 	28184571	        44.15 ns/op	       8 B/op	       1 allocs/op
BenchmarkFormatAs_FloatPrecision-24      	 9584355	       127.1 ns/op	      24 B/op	       3 allocs/op
BenchmarkBetween-24                      	207884743	         6.054 ns/op	       0 B/op	       0 allocs/op
BenchmarkSquish-24                       	11601303	       104.1 ns/op	     128 B/op	       2 allocs/op
BenchmarkSubstring_ASCII-24              	12044893	        94.18 ns/op	     176 B/op	       1 allocs/op
BenchmarkSubstring_Unicode-24            	15976262	        78.15 ns/op	       0 B/op	       0 allocs/op
BenchmarkTruncate_Under-24               	1000000000	         0.1294 ns/op	       0 B/op	       0 allocs/op
BenchmarkTruncate_Over-24                	170426866	         7.521 ns/op	       0 B/op	       0 allocs/op
Benchmark_Mutate_SquishTruncate-24       	 6275673	       191.0 ns/op	     216 B/op	       3 allocs/op
BenchmarkRandom_Default16-24             	 2023196	       594.9 ns/op	      80 B/op	       2 allocs/op
BenchmarkRandom_AlphaNum32-24            	  962481	      1179 ns/op	      96 B/op	       2 allocs/op
BenchmarkRandom_LettersAlphaStart8-24    	 2728746	       457.7 ns/op	     192 B/op	       6 allocs/op
```

Formatting, `Between`, `Substring` and `Truncate` run under 100 ns; `Squish` and precision formatting take 100–130 ns. `Random` is dominated by `crypto/rand`.

## Non-goals

- **No locale or display-width handling.** `Substring` counts runes, `Truncate` counts bytes; neither knows about grapheme clusters or wide characters.
- **No full template language.** `Format` fills `{}` in order and `Print` fills `{key}` from a map; use `text/template` for anything more.
- **`FormatAs` is a thin layer over `fmt.Sprintf`.** Use `fmt` directly for flags, widths and verbs not listed above.

## Related bold-minds packages

- [`bold-minds/each`](https://github.com/bold-minds/each): slice operations (`Find`, `Filter`, `GroupBy`, `KeyBy`, `Partition`, `Count`, `Every`).
- [`bold-minds/list`](https://github.com/bold-minds/list): set algebra and positional, sampling and sorting helpers for slices.
- [`bold-minds/to`](https://github.com/bold-minds/to): safe value conversion, for building messages from untyped config.
- [`bold-minds/dig`](https://github.com/bold-minds/dig): nested data navigation.

## License

MIT, see [LICENSE](LICENSE).
