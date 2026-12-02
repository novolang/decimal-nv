# Changelog

All notable changes to decimal-nv are recorded here. The format is
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
package follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
with the pre-1.0 rule that a breaking change bumps the MINOR number.

## 0.1.1 — 2026-12-02

### Changed

- Internal: the scanner of `Infinity` and `NaN` calls `ascii.lower` in place of the private `dt_fold`. No public signature and no answer changed.

This release requires novo 0.26.10 or later.

## [0.1.0] — 2026-10-11

**The implementation.** 0.0.1 published the signatures with `todo()`
bodies; every one of them is a body now. The coefficient is the list
of decimal digits the package carries itself, the context is still a
value, and `dc_finalize` is the single rounding engine that
`decarith`, `deccompare`, `decconv` and `dectext` all end in, which is
what keeps the three halves of a result — the value, the exponent and
the flags — consistent between them. The manifest moves to
`0.1.0`/`experimental`, the `novo` floor to the `>= 0.20.2` this was
built and verified against, and the README's `NOT IMPLEMENTED` block
and status table are gone.

### Added

- `tests/decimal_edge_tests.nv` — the supplementary suite, and the
  one the rounding modes were written for. `2.5`, `-2.5` and the tie
  whose whole coefficient is fractional, `0.5`, go through all eight
  modes on both of the code paths that settle one — the shared engine
  behind `decarith.quantize` and the count-inside `decconv.to_int_rounded`
  does for itself — and the suite asserts the value each mode answers
  as well as the flags a tie raises. Its expected values were
  cross-checked against an independent implementation of the same
  specification.
- `tests/decimal_special_tests.nv` — the sibling suite, for the
  inputs the arithmetic suites do not reach: a NaN of each kind, an
  infinity of each sign and a zero of every exponent through every
  operation; each refusal beside the flag its untrapped twin reports;
  the exponent range of a zero and of a clamped value; and, in its
  last test, the private helpers whose one unreachable branch a public
  call cannot enter. Between this suite and the edge suite every
  instrumented line under `src/` is covered, so the release publishes
  no `cov: skip` marker.

### Changed

- `decarith.remainder_near` chooses its quotient by comparing twice
  the residue against the divisor, and the first body doubled with a
  base-ten shift — `decnum.dn_shift(r, 1)` appends a zero, it does
  not multiply by two — so the operation took the quotient one
  further out whenever the residue was larger than a tenth of the
  divisor. `remainder_near(10, 3)` answered `-2` where the doc block
  says `1`, and half the ties went the wrong way; `remainder_near(7, 2)`
  and `remainder_near(5, 2)` are both exactly halfway and must not
  answer the same thing. Fixed to compare the doubled residue, which
  makes the doc block's two examples true and sends each tie to the
  even quotient: `7 rem 2` is `-1` through quotient 4 and `5 rem 2` is
  `1` through quotient 2. `tests/decimal_special_tests.nv` pins both
  directions.
- `decnum` gained and then lost a private `dn_from_int`: the first
  draft of the integer fast paths converted an `Int` to a coefficient
  with it, and the final bodies take the digits from the standard
  library's `str.from_int` instead, which the interface release's
  `decconv` prose already named as the way an integer becomes
  coefficient text. The helper had no caller left when the bodies
  landed, and a private function nothing calls is not a shape to
  publish.
- `decconv.to_float`'s doc block: the sentence claiming that "the
  outcome's `flags` say so" was false of the shipped signature, which
  answers a bare `Result<Float, DecFault>` and has no outcome to carry
  a flag. It now says what is true: a `Float` carries no flag, and the
  context's traps are what refuse the loss. This is the only line of
  the interface's doc blocks that changed.

### Known

- **Every cross-module call is spelled with its module name in
  front**, e.g. `decnum.dn_trim(...)` rather than `dn_trim(...)`. The
  bare spelling of a call to a sibling module's function whose answer
  is a heap value — a list, or a struct holding one — builds, runs and
  passes its suite, and then strands the call's result: `novo test`
  prints every verdict green and `the run leaked`, exit 23. Filed as
  `bugs/memory-perceus/closed/a-bare-call-to-a-sibling-modules-function-leaks-a-heap-result.md`.
  The qualified spelling is the specification's own (§ 9.1/§ 9.4), so
  the workaround costs nothing.
- **No `DecSubnormal`.** The subnormal condition exists as a flag, but
  the fault set has no variant for it: a context that traps subnormal
  and not underflow is refused with `DecUnderflow`, whose message
  names the wrong condition. There are twelve refusals and none is a
  subnormal.
- **`deccompare`'s total order reverses the published specification in
  two places, deliberately**: within one sign a quiet NaN sorts BELOW
  a signalling NaN (specification: above), and two equal values order
  with the LARGER exponent first for a positive pair (specification:
  the larger exponent later). The module's prose states both rules;
  code that sorts with `compare_total` and compares NaNs against
  another implementation will see the difference.
- **A text exponent past 10^18 saturates.** `dectext.parse` is exact
  and takes no context, so a text exponent is bounded only by the
  machine's integer; a run of digits above a million million million
  is clipped at 10^18 rather than wrapping. The value is far outside
  every context either way, but two absurd exponents compare equal
  afterwards.
- **`to_eng_string` writes a one-digit coefficient at adjusted
  exponent three out in full** — `1E+3` renders `1000`, not `1E+3`.
  Deliberate, and what the interface's own `123E+6` example asks for;
  the specification's `[0,7,1] -> "70"` is the small end of the same
  rule.
- **`power_int` caps its exact path at 2048 digits** (or the context's
  precision plus 64, whichever is larger): each partial product is
  truncated in its low places, which are counted into the exponent.
  Under a context that keeps fewer digits than that the tail is beyond
  anything the result can show, but a caller keeping more than 2048
  significant digits should not rely on `power_int`'s exactness.
- **`to_float` and `to_int_rounded` report their loss only through the
  context's traps.** Both answer a bare `Float`/`Int` that has nowhere
  to put a flag, so the reading here is that the traps are the channel:
  under a context that traps inexact the loss is the `Err` arm, and
  under one that does not the value comes back with nothing recorded.
  `deccontext.money(places)` is the context that refuses it;
  `extended()` is the one that does not.
- **`to_float`'s overflow and underflow name the binary format's own
  bounds**, 308 and -324, not the context's — the loss is the binary
  format's, so the limit in the message is too. The fault still prints
  them under the field names `emax`/`emin`.
- **An invalid-operation NaN is a fresh quiet NaN.** `compare_signal`
  on a quiet NaN, and every other invalid operation, answers
  `decnum.quiet_nan()`; the diagnostic payload the operand carried does
  not survive the refusal.
- **`money(places)` keeps nine significant digits**, `places + 7`,
  which is the two default contexts' nine and reaches 9,999,999.99 at
  two places. A ledger whose amounts are wider must say so with
  `with_precision`; `places` moves the precision and not the exponent
  range.
- **`round_to_integral_value` raises no flag at all**, not even
  `rounded`. The specification withholds `inexact` from it, and the
  reading here is that it withholds `rounded` too — an operation that
  does not report a loss should not report half of one.
  `round_to_integral_exact` is the form that raises both.

This release requires novo 0.23.0 or later.

## 0.0.2 — 2026-10-25

A file that names a sibling module's type, function or constant now has the `use` line for that module (E2033, E2003).  No signature and no behaviour changed.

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
