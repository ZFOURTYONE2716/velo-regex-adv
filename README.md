# regex-adv

Advanced regular expressions for Velocodex: a backtracking engine with
capture groups, lazy quantifiers, lookaround and backreferences, in pure
Velo.

`std:regex` covers the common cases with a linear-time NFA. This package is
for patterns that need state a finite automaton cannot express - captures,
backreferences, lookarounds - and pays for it with backtracking, bounded by
a step budget.

## Syntax

| feature | example |
|---|---|
| literals, `.`, classes | `[a-z0-9_]+`, `[^abc]`, `\d \D \w \W \s \S` |
| anchors and boundaries | `^`, `$`, `\b`, `\B` |
| groups | `( ... )`, `(?: ... )`, `(?<name> ... )` |
| lookaround | `(?= ... )`, `(?! ... )`, `(?<= ... )`, `(?<! ... )` |
| backreferences | `\1`, `\k<name>` |
| quantifiers | `* + ? {n} {n,} {n,m}`, each with a lazy `?` form |
| flags | `(?i)` case-insensitive from that point on |

## Installation

```toml
# your project's velo.toml
[dependencies]
regex-adv = "github:ZFOURTYONE2716/velo-regex-adv"
```

## Quick start

```velo
import "pkg:regex-adv" as ra

var m = ra.adv_match("(\\w+)@(\\w+)", "mail budi@example")
if m.ok:
    println(ra.adv_group_text(m, 1))        // "budi"
    println(ra.adv_group_text(m, 2))        // "example"

var m2 = ra.adv_match("(?<user>[a-z]+)-(?<num>[0-9]+)", "id abc-123")
println(ra.adv_group_text(m2, 2))           // "123"

println(ra.adv_replace("([0-9]+)", "a1b22", "<$1>"))    // a<1>b<22>
println(ra.adv_replace("(?<n>[0-9]+)", "a1b22", "[${n}]"))
```

## API

- `adv_match(pat, s)` / `adv_match_at(pat, s, from)` - leftmost match, as an
  `AdvMatch` (`ok`, `start`, `end`, `caps`, `names`, `src`).
- `adv_group_text(m, n)` - the text of capture group `n` (0 is the whole
  match, `""` when unset).
- `adv_find_all(pat, s)` - every non-overlapping match as flat start,end
  pairs.
- `adv_replace(pat, s, repl)` - replaces every match; `$0`..`$9` and
  `${name}` expand to groups, `$$` is a literal dollar.
- `adv_compile(pat)` and the lower-level pieces are public too.

## Backtracking and safety

The search is recursive backtracking, so a pattern like `(a+)+$` can blow up
exponentially on adversarial input. Every match runs with a step budget
(`AdVM_STEPS`, 400000 steps per attempt) and stops when it is exhausted: the
result is a miss, never a hang. Use `std:regex` when you only need matching
without captures - it is linear time.

## Requirements

Velocodex with the standard library.

## Testing

```sh
velocodex run tests/regex_adv_smoke.velo
```

The smoke test covers spans, captures, replacement, greedy and lazy
quantifiers, lookbehind, backreferences and case-insensitive matching; the
results were checked against Python's `re` module.
