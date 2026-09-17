# decimal-nv

Decimal arithmetic is arithmetic on numbers written in base ten, in
which every value a user types is representable and every result is
the one a person doing the same sum on paper would get. This package
implements the
[General Decimal Arithmetic Specification](https://speleotrove.com/decimal/decarith.html),
which is the arithmetic IEEE 754-2008 added to the standard as its
decimal formats, for novo-lang.

**Status: NOT IMPLEMENTED — interface only.** Every function is
declared with its full signature, but every body is a `todo()` that
panics when called. The package is published so its design can be
reviewed and depended on before it is implemented. Version 0.1.0 will
be the first working release.

## What it is

A **decimal number** is three things: a sign, an integer
**coefficient** of one or more decimal digits, and an integer
**exponent**. Its value is the coefficient multiplied by ten raised to
the exponent, with the sign applied. Beside the finite numbers there
are two infinities and two **NaNs** — "not a number", the value an
operation with no defined answer produces. A **quiet NaN** passes
through later operations unchanged; a **signalling NaN** makes the next
operation that touches it fail.

Two numbers with the same value can have different representations.
`1.20` is coefficient 120 at exponent -2, and `1.2` is coefficient 12
at exponent -1. The specification keeps them apart, and the difference
is not decoration: on a price it is how many cents the ledger tracks,
and on a measurement it is how many digits were actually measured. The
exponent is called the number's **quantum**, and bringing a value to a
chosen quantum is the operation called **quantize**.

Every operation takes a **context**: a value holding the number of
significant digits results are rounded to (the **precision**), the
**rounding mode**, the range of exponents a result may have, and which
of eight **conditions** stop the operation instead of being recorded.
The eight conditions are clamped, division-by-zero, inexact,
invalid-operation, overflow, rounded, subnormal and underflow. A
condition that is recorded sets a **flag**; a condition that stops the
operation is a **trap**.

An operation's result is therefore two things — the number, and the
flags the operation raised — and both come back together. `1 / 3` is
not merely `0.333333333`; it is `0.333333333` and inexact and rounded,
and a program that cannot see the second half cannot tell a rounded
total from an exact one.

A binary floating-point number, which is what `Float` is, is a sum of
powers of two. There is no such sum equal to one tenth, so a `Float`
written `0.1` actually holds
`0.1000000000000000055511151231257827021181583404541015625`. That is
why `0.1 + 0.2` is not `0.3` in binary floating point, why a total of a
column of prices drifts from the sum of the same prices on paper, and
why financial, tax and billing code is written in decimal arithmetic
wherever it is written correctly.

## Install

```
novo pkg add decimal-nv
```

## Example

```novo
use deccontext
use decarith
use dectext

fn main() [io]
    // The settings this calculation uses: two decimal places,
    // round-half-up, and an inexact result refused rather than
    // returned.
    let ctx = deccontext.money(2)

    // A price and a quantity, read from their text exactly.
    match dectext.parse("19.99")
        Err(e) => println(e.message())
        Ok(price) =>
            match dectext.parse("3")
                Err(e) => println(e.message())
                Ok(qty) =>
                    // The product keeps every digit of both operands,
                    // so it is exact and no flag is raised.
                    match decarith.multiply(ctx, price, qty)
                        Err(e) => println(e.message())
                        Ok(line) => println(dectext.to_sci_string(line.value))   // 59.97
```

Build and test with `novo pkg build` and `novo test`. Today `novo test`
fails on purpose: every test reaches a
`not implemented: decimal-nv.<module>.<fn>` panic. The tests are the
specification the implementation will have to satisfy.

## What the package contains

| Module | Contents |
| --- | --- |
| `decfault` | Every way an operation can be refused, and the numbers that refused it. |
| `deccontext` | The context, the eight conditions as a flag set, the rounding modes, and the result type that carries a value and its flags. |
| `decnum` | The number itself: its three parts, the infinities and the NaNs, and the predicates over them. |
| `dectext` | Reading a number from text and writing it back, in the specification's three string forms. |
| `decarith` | The arithmetic: the four operations, the remainders, the powers, the roots, quantize and rounding. |
| `deccompare` | The numerical comparison, the total order, and the minimum and maximum. |
| `decconv` | Conversion to and from `Int` and `Float`, with each kind of loss named. |

## How to choose an entry point

**Start at `dectext.parse`.** A decimal number almost always begins as
text — a form field, a column of a file, a line of an invoice — and
`parse` reads every digit of it with no context and no rounding. Use
`dectext.parse_in` only for text that may be longer than the precision
the program works at, such as a constant in a configuration file.

**Use `deccontext.money(places)` for amounts of currency.** It rounds
half-up, which is what most tax authorities require, and it traps
inexact, so an operation that cannot be represented at the ledger's
scale fails rather than quietly losing money. `deccontext.extended()`
is the context for a calculation that wants to inspect the flags
instead of being stopped, and `deccontext.basic()` is the one a
calculator uses.

**Use `decarith.quantize` at the end of a calculation, not in the
middle.** Multiplying first and quantizing once is the sequence that
matches what an accountant does; quantizing between steps rounds
repeatedly and accumulates the error that rounding exists to avoid.

**Sort with `deccompare.compare_total` and test with
`deccompare.compare`.** The first is defined on every pair of numbers;
the second is the arithmetic relation and answers a NaN when one of its
operands is one.

## The rules a user needs

1. **The trailing zeros are data.** `1.20` and `1.2` are different
   representations of the same value. Arithmetic preserves them —
   `1.10 * 1.10` is `1.2100` — and only `decarith.reduce` removes them.
   (Specification, "Introduction".)
2. **Every operation is one rounding.** The exact mathematical result
   is computed and then rounded once to the context's precision.
   `decarith.fused_multiply_add` exists because
   `add(multiply(a, b), c)` is two roundings and gives a different
   answer. (Specification, "Arithmetic operations".)
3. **The flags are half the result.** An operation answers a
   `DecOutcome` holding the value and the conditions it raised. A
   result whose `flags.inexact` is true is not the mathematical
   answer. (Specification, "Exceptional conditions".)
4. **A trapped condition is the `Err` arm.** Which conditions are
   trapped is a property of the context, so the same call can return a
   value under one context and a fault under another. Nothing about
   the operation changes. (Specification, "Context".)
5. **The exponent limits are about the ADJUSTED exponent**, which is
   `exponent + digits - 1`. A result overflows when its adjusted
   exponent is above the context's `emax` and is subnormal when it is
   below `emin`. (Specification, "Arithmetic operations".)
6. **Underflow needs both subnormal and inexact.** A subnormal result
   that is exact raises the subnormal flag and not the underflow flag.
   (Specification, "Exceptional conditions".)
7. **`compare` is not an order.** It answers a NaN when either operand
   is a NaN, so it cannot sort. `compare_total` is defined on every
   pair, orders `-0` before `+0`, orders equal values by exponent, and
   puts the NaNs outside everything else. (Specification,
   "compare-total".)
8. **A monetary amount must not travel through a `Float`.** Not as an
   intermediate, not for one multiplication, not through a JSON
   number. `decconv.is_float_exact` answers whether a given amount
   would survive the trip, and for `19.99` it is false.

## What is not included

- **A `Decimal` literal and operator overloading.** `1.20d + x` is not
  spellable; arithmetic is `decarith.add(ctx, a, b)`. The reason is
  that every operation needs a context, and an operator has nowhere to
  put one.
- **The transcendental functions** — `exp`, `ln`, `log10` and a
  decimal-exponent `power`. The specification makes them optional, and
  each needs a correctly rounded implementation of its own.
  `decarith.power_int` covers the integer exponent, which is the case
  with an exact answer.
- **The IEEE 754 interchange formats** — decimal32, decimal64 and
  decimal128 as byte strings, in either the binary-integer or the
  densely-packed-decimal encoding. Those are a storage format, and
  this package is the arithmetic; a later package can encode these
  numbers without any signature here moving.
- **Currency.** No type here knows that an amount is in euros, and
  nothing stops a program adding dollars to yen. A currency type
  belongs in the package that also holds the exchange rates.
- **A dependency on `std.bigint` for the coefficient.** The standard
  library's arbitrary-precision integer has no multiply, divide or
  remainder; it is refused at `@tier(embedded)` and `@tier(wasm)` and
  runs only on the LLVM backend; and its limbs are binary, so every
  rounding, quantize and print would be a base conversion. The
  coefficient is a list of decimal digits carried here instead. The
  day `std.bigint` grows multiplication and builds everywhere, it can
  sit underneath these signatures without one of them changing.

## Related packages

- **`std.bigint`** is arbitrary-precision integer arithmetic. Use it
  when the values are whole numbers that can exceed the `Int` range
  and no scale, rounding or exponent is involved.
- **`numfmt-nv`** renders numbers for people: thousands separators,
  currency symbols, locale conventions. It formats a value that is
  already correct; this package is what makes it correct.
- **`stats-nv` and `ndarray-nv`** work in binary floating point, which
  is the right choice for measurements and for anything that feeds a
  matrix multiply. They are not for money.

## Tests

The suite is written against the signatures and is red by
construction: every assertion reaches a `todo()`. Its reference values
are the General Decimal Arithmetic Specification's own worked examples,
section by section — `to-number`, `to-scientific-string`,
`to-engineering-string`, `compare-total`, `same-quantum`, `quantize`
and the arithmetic operations — plus the three cases the package exists
for: `0.1 + 0.2` is exactly `0.3`, `1.10 * 1.10` is `1.2100` with the
scale intact, and the binary64 value nearest `0.1` is a 55-digit
decimal.

## Implementation status

| Module | Declared | Implemented |
| --- | --- | --- |
| `decfault` | 12 variants, `message` | no |
| `deccontext` | 17 functions | no |
| `decnum` | 20 functions | no |
| `dectext` | 6 functions | no |
| `decarith` | 22 functions | no |
| `deccompare` | 9 functions | no |
| `decconv` | 7 functions | no |

## Licence

Apache-2.0. See [LICENSE](LICENSE).
