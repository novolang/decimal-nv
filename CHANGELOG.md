# Changelog

All notable changes to decimal-nv are recorded here. The format is
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
package follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
with the pre-1.0 rule that a breaking change bumps the MINOR number.

## [0.0.1] — 2026-09-17

**The interface, published before anyone implements it.** Every public
type and function carries its full signature, its effect row and its
doc comment; every body is `todo()`; the release is recorded
`implemented = false`.

### Added

- `deccontext` — the load-bearing interface. Every operation takes a
  `DecContext` as its first argument and answers a `DecOutcome`: the
  value and the eight condition flags it raised, together. The
  specification's context is mutable and accumulates flags; a `core`
  package may not mutate, so the flags ride out with each result and
  `merge_flags` is the accumulation. The same eight-boolean `DecFlags`
  is both the traps a context arms and the flags an operation raised,
  so a caller hands one straight to the other.
- `decnum` — the number as its three parts, with the coefficient a
  list of decimal digits rather than a `std.bigint`. The module
  comment carries the three measurements behind that: `std.bigint` has
  no multiply, divide or remainder; it is refused at
  `@tier(embedded)` and `@tier(wasm)` and runs on the LLVM backend
  only; and its limbs are binary, so every rounding, quantize and
  print would be a base conversion.
- `dectext` — `parse` is exact and takes no context, `parse_in` takes
  one and rounds, and they are two functions rather than one with a
  default argument. The three string forms are the specification's:
  scientific for storage, engineering for a reader, plain for a ledger
  line and for an interface that would reject `1E+2`.
- `decarith` — the arithmetic, including `fused_multiply_add` because
  `add(multiply(a, b), c)` is two roundings, and `quantize` because a
  price is a number at a scale rather than a number.
  `round_to_integral_value` and `round_to_integral_exact` differ only
  in whether they raise inexact, which is the difference that matters
  under a context that traps it.
- `deccompare` — two orders. `compare` is the arithmetic relation and
  answers a NaN, so it cannot sort; `compare_total` is the
  specification's total order, is defined on every pair, and
  distinguishes representations that `compare` calls equal.
- `decconv` — `from_float_exact` answers the exact decimal value of a
  binary float, which for `0.1` is 55 digits, and `is_float_exact` is
  the cheap check before an amount is handed to an interface that
  only speaks `Float`.
- `decfault` — twelve refusals, each carrying the numbers that
  produced it.

### Known

- `novo test` is red, and that is the release's expected state: every
  assertion in the API suite reaches `not implemented:
  decimal-nv.<module>.<fn>`.
- **No transcendental functions.** `exp`, `ln`, `log10` and a
  decimal-exponent `power` are optional in the specification and each
  needs a correctly rounded implementation of its own.
  `decarith.power_int` covers the integer exponent.
- **No interchange encodings.** decimal32, decimal64 and decimal128 as
  byte strings are a storage format rather than an arithmetic, and a
  later package can encode these numbers without a signature here
  moving.
