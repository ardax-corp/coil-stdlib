# Module catalog

`use path::*` is banned (`E0124`). List names explicitly.

IEEE float math is the userland `math` module, written in Coil rather than
host natives: `sin`/`cos`/`tan`/`sqrt`/`floor`/`ceil`/`exp`/`ln`,
`atan`/`atan2`/`asin`/`acos`, `log10`/`log2`/`cbrt`, and `sinh`/`cosh`/`tanh`
(`use math::{sin, sqrt};`). They used to be host natives auto-imported from
the compiler's `prelude::math`; calling one without the `use` is now a compile
error that names the import. `num` does not re-export them. Float power and
remainder are the `**` and `%` operators (`num` has no `pow`; overflow-aware
int powers are `arith`'s `checked_pow` and friends). Named float constants `PI`,
`E`, and `TAU` live on `num` as compile-time `const`s (not HostInvoke).

HTTP lives in the separate [coil-http](https://github.com/ardax-corp/coil-http)
package (`use http::client::{Client};`).
CSPRNG is `crypto::random_u64` / `random_bytes` on
[coil-crypto](https://github.com/ardax-corp/coil-crypto).

JSON lives in the separate [coil-json](https://github.com/ardax-corp/coil-json)
package (`use json::{Json, JsonValue, JsonError};`). There is no in-tree
`codec::json`. This package does not re-export it. See [JSON](codec.md).

| Module | Import | Role |
|--------|--------|------|
| `arith` | `use arith::{INT_MAX, INT_MIN, Checked, Wrapping, …};` | Explicit int overflow for add/sub/mul/neg/pow: `checked_*` (`Option`), `wrapping_*` (mod 2^64), `saturating_*`, `overflowing_*` (`(int, bool)`); plain `+ - *` panic on overflow. `checked_shl`/`shr`, `wrapping_shl`/`shr` (count `& 63`) and `overflowing_shl`/`shr` take a shift count outside `0..=63`, which `<<` / `>>` trap on |
| `cell` | `use cell::{Ref};` | `Ref<T>` shared mutable cell (`get` / `set` / `replace` / `update`); use it where a `use (x)` capture snapshot needs to see writes |
| `ascii` | `use ascii::{is_digit, is_alnum, …};` | ASCII classify / digit / case helpers |
| `conv` | `use conv::{parse_int, int_to_hex, …};` | `int_to_dec` / `parse_int` / `parse_float` / radix parse |
| `bytes` | `use bytes::{slice, concat, to_hex, …};` | `Vec<byte>` helpers; `Bytes` wrapper; hex encode/decode |
| `text` | `use text::{Searchable, Text, Joined, from_codepoints};` | String helpers via UTF-8 bytes (virtual `string` owns `format` / `to_bytes`). `Text` gives `string` plain-value methods: `s.trim()` / `trim_start` / `trim_end` / `to_lower` / `to_upper` (Latin, Greek, Cyrillic and Armenian as well as ASCII) / `chars` / `codepoints` / `char_len` / `char_at(i)` / `lines` / `repeat(n)` / `pad_left(width, fill)` / `pad_right` (an empty `fill` returns `s`), plus `s.slice(a, b)` / `split_at(i)`, which return `Err("utf8")` for an offset inside a character, and `s.rfind(needle)` (`Option<Span>` of the last match). `Joined` gives `Vec<string>` `parts.join(sep)`. `Searchable` gives `string` (and any `Show` type with an empty `impl`) pattern methods: `"foobar".contains(p)`, `starts_with` / `ends_with` / `find` / `find_all` / `split` / `split_once` / `replace_first` / `replace_all`, where `p` is a `string` or any `Pattern` (coil-regex's `Regex`) |
| `encoding` | `use encoding::{encode, decode};` | Standard Base64 encode/decode |
| `fmt` | `use fmt::{Buf, pad_left, …};` | Incremental string builder (`Buf`) and padding helpers |
| `collections` | `use collections::{sort, sort_by, reverse, …};` | Stable mergesort / `sort_by` (`T -> K` with `K: Ord`) / `reverse` / `collect_ints`; strings sort by UTF-8 bytes |
| `collections::vec` | `use collections::vec::{VecOps, VecEq, VecOrd, VecSum};` | `Vec<T>` methods: `VecOps` (any `T`): `map` / `filter` / `fold` / `enumerate` / `zip` / `any` / `all` / `count` / `take` / `skip` / `first` / `last` / `concat` / `chunks` / `windows` / `partition`; `VecEq` (`T: Eq`): `contains` / `index_of` / `dedup`; `VecOrd` (`T: Ord`): `min` / `max` / `binary_search`; `VecSum`: `sum` on `Vec<int>` / `Vec<float>` |
| `collections::map` | `use collections::map::{HashMap};` | Chaining hash map (`Eq`+`Hash`); `get(k) -> Option<V>`, `get_or(k, fallback)` |
| `collections::set` | `use collections::set::{HashSet};` | Unique-value set backed by `HashMap<T, bool>` |
| `collections::list` | `use collections::list::{List};` | Mutable deque (singly-linked); `peek_*` / `pop_*` → `Option` |
| `collections::deque` | `use collections::deque::{VecDeque};` | Ring-buffer deque over growable `Vec`; O(1) push/pop at both ends |
| `collections::ring` | `use collections::ring::{Ring};` | Fixed-size lock-free queue for one producer and one consumer thread (`int`, `float`, `byte`); `push` → `bool`, `pop` → `Option`, never waits or allocates |
| `collections::bitset` | `use collections::bitset::{BitSet};` | Dense bit set of non-negative `int` indices; 63 bits per `int` word |
| `collections::tree` | `use collections::tree::{TreeMap};` | Mutable BST map over `Ord`+`Eq`; remove / min / max / iter |
| `math` | `use math::{sin, cos, sqrt, exp, ln, atan2, …};` | IEEE-754 double functions in pure Coil (ports of FreeBSD msun / musl, ARM optimized-routines `exp`, CORE-MATH `cbrt`). `sqrt`, `floor`, `ceil` and `cbrt` are correctly rounded; the rest stay within 2 ulp of the host libm in `tests/math.coil`. Huge trig arguments use a Payne-Hanek reduction |
| `num` | `use num::{PI, E, TAU, abs, min, signum, gcd, …};` | Float constants `PI`/`E`/`TAU`; helpers: `abs`, `min`/`max`/`clamp` over `Ord`, `round`, `signum`, `gcd`/`lcm`, `trunc`/`fract`, NaN/inf checks, euclidean div/rem, `hypot` |
| `random` | `use random::{Rng};` | Seeded `Rng` PRNG (`from_entropy` seeds from the OS CSPRNG, `from_time` from the builtin `clock`) |
| `path` | `use path::{Path};` | `Path` value: join / normalize / components / FS + file I/O |
| `future` | `use future::{Promise, Group, all, try_all, race, first_ok, limit};` | Futures over tasks: `Promise<T>` (a one-shot value another task sets: `resolve` / `cancel` / `wait` / `wait_timeout` / `try_get`), `Group<T>` (a scope's children in completion order: `spawn` / `next` / `next_index` / `cancel_all`) and combinators over `Vec<unit -> T>` bodies: `all` and `limit(n, ..)` (results in input order), `try_all` (first `Err` cancels the rest), `race` (first finisher wins, the rest are cancelled) and `first_ok`. A `Task<R>` stays the future for work you start |
| `io::buffered` | `use io::buffered::{Reader, Writer};` | Buffered, deadline-aware streams over any `Stream`: `read_line` / `read_until` / `read_exact` / `peek` / `read_some` / `read_to_end` / `take_buffered`, buffered `write` / `flush`, `set_timeout(ms)` — [IO adapters](io.md) |
| `net` | `use net::{serve};` | `serve(listener, max, handler)`: one task per connection, at most `max` at once — [IO adapters](io.md) |
| `timer` | `use timer::{Interval, sleep_until};` | `Interval::new(ms).tick()` (no drift, skips missed periods) and `sleep_until(mono_nanos)` |
| `io::sync` | `use io::sync::{write_all, copy, …};` | Blocking adapters — [IO adapters](io.md) |
| `io::file` | `use io::file::{read_text, append_bytes, …};` | Whole-file read/write/append — [IO adapters](io.md) |

## Notes

- `s[i]` and `s.len()` are **bytes**: `"héllo"[1]` is the first byte of `é`. Use `s.chars()` / `s.char_len()` / `s.char_at(i)` for characters and `s.codepoints()` / `from_codepoints(cps)` for code points.
- Prefer **byte offsets** for `s.slice(a, b)` / `rfind` / `Span` offsets (mid-codepoint slices error on decode).
- Absent results are `Option`, never `-1`: `bytes::find` / `find_from` / `rfind`, `xs.index_of(x)`, `ascii::digit_val` / `hex_val`.
- Every collection's item count is `.len()` (`Vec`, `HashMap`, `HashSet`, `TreeMap`, `VecDeque`, `List`, `BitSet`).
- Byte constants use single-byte string literals (`"/"`, `"\n"`) under `byte` /
  `Vec<byte>` expected types; whole string literals coerce to `Vec<byte>` /
  `[byte; N]` too (`to_bytes(s)` for a string value).
- `num` is named so a project `math.coil` does not shadow it.
- Collections that are type-tied should be **methods** (`m.insert(k, v)`).
- `xs.fold(init, fn (A acc, T x) => …)` takes any accumulator type `A`.
- `for (i, x) in xs.enumerate()` walks indices and values together.
- `xs.chunks(n)` is the only name (no `chunk` alias). `windows` is overlapping
  exact-size slices; empty when `size <= 0` or `size > len`.
- `xs.partition(pred)` returns `Partitioned<T>` (`matched()` / `rest()`), a named pair
  rather than `Vec<Vec<T>>`, so buckets are not positional `[0]`/`[1]`.
- `sort_by<T, K: Ord>` uses the same `T -> K` / `K: Ord` story as `map` + `sort`.
- `BitSet::with_capacity` / `capacity` are in **bits**. Storage is `Vec<int>`
  with 63 usable bits per word (Coil `int` is signed 64-bit; sign bit unused).
- Lambda, `defer` and task `use (x)` captures copy the local, so assigning to
  it inside the closure is not seen outside. Capture a `cell::Ref` instead and
  call `set` / `update` on it.

What the **compiler** does *not* provide as builtins:
[not-builtins](https://github.com/ardax-corp/coil-website/blob/main/src/content/docs/language/not-builtins.md).
