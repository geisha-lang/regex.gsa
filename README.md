# regex.gsa (`geisha-lang/regex.gsa`)

Pure-Geisha Thompson NFA / PikeVM regular expression engine with guaranteed $O(M \cdot N)$ worst-case matching time (zero catastrophic backtracking / ReDoS immunity). Portable across `native` (Linux / macOS / Windows), `wasm32`, and `js`.

## Supported Syntax

- **Literals & escapes**: `\d`, `\D`, `\w`, `\W`, `\s`, `\S`, `\n`, `\r`, `\t`, `\\`, and escaped metacharacters (`\.`, `\*`, `\+`, `\?`, `\(`, `\)`, `\[`, `\]`, `\{`, `\}`, `\|`, `\^`, `\$`)
- **Wildcard**: `.` (any byte except `\n`)
- **Character classes**: `[abc]`, `[a-z0-9_]`, negated `[^a-z]`, shorthands inside classes (`[\d\s]`)
- **Anchors**: `^` (start of input) and `$` (end of input)
- **Grouping & captures**: capturing `(...)` and non-capturing `(?:...)`
- **Alternation**: `a|b|c` (leftmost-first PikeVM semantics)
- **Quantifiers**: greedy `*`, `+`, `?`, `{m}`, `{m,}`, `{m,n}` and lazy `*?`, `+?`, `??`, `{m,n}?`

## API

- `compile(pattern: String): Result Regex String`
- `isMatch(re: Regex, input: String): Bool`
- `isFullMatch(re: Regex, input: String): Bool`
- `find(re: Regex, input: String): Option RegexMatch`
- `findFrom(re: Regex, input: String, startPos: Int): Option RegexMatch`
- `findAll(re: Regex, input: String): List RegexMatch`
- `matchGroup(m: RegexMatch, index: Int): Option String`
- `replace(re: Regex, input: String, replacement: String): String` (supports `$0`..`$9` and `$$`)
- `replaceAll(re: Regex, input: String, replacement: String): String`
- `split(re: Regex, input: String): List String`

## Usage

```toml
[deps]
regex = { git = "github.com/geisha-lang/regex.gsa", version = "0.1.1" }
```

```geisha
use regex.{compile, find, matchGroup, replaceAll}
use std.result.{Ok, Err}
use std.option.{Some, None}

def main(): Void = match compile("([a-z]+)=([0-9]+)") {
    Ok(re) -> printLn(replaceAll(re, "x=10, y=20", "$1:$2")),
    Err(e) -> printLn("regex error: " + e),
}
```
