# cl-time-series build plan

This is the implementation plan from [PITCH.md](PITCH.md), laid out as a
hierarchy three levels deep:

1. **Milestones** (`M1`, `M2`, ...): each becomes a GitHub milestone.
2. **Features** (`F1.1`, `F1.2`, ...): each becomes an issue in its milestone.
3. **Tasks** (the bullets under a feature): each becomes a sub-issue of
   that feature's issue. A feature with only one task stays a single issue,
   with no sub-issue.

Each milestone starts only after the maintainer approves it. It is built on
one pull request, and no other is open at the same time. Version numbers
follow SemVer 2. M7 to M10 are less certain than the rest, because they
depend on other libraries' progress.

Every feature's tests use cl-falsify. Every exported symbol is tested, branch
coverage is measured on SBCL with sb-cover, and each test is shown able to
fail. Every definition has a docstring. There are no custom definer macros and
no C sources.

## Open decisions

The approval of the pitch settled its own questions. These are the
maintainer's to make later, and this plan decides none of them.

- **D1, the fraction class** (before M7): cl-power-series plans rational
  functions of its own after its 0.2. Whether this library's class then gives
  way to them, or wraps them.
- **D2, snapshots across threads** (before M8): whether to promise anything
  about reading a snapshot in one thread while another appends, and at what
  cost to appending.
- **D3, order of the optional systems** (before M8): F8.1 to F8.4 are
  independent, and any of them can move up if something needs it.

## M1. The type (0.0.1)

### F1.1 System, packages and conditions

- Add `cl-time-series.asd` with the core system, which has no dependencies,
  Claude as `:author`, the maintainer as `:maintainer`, and the MIT licence.
- Define the packages, with no exported name that SERIES also exports, and a
  test that checks it.
- Define the condition hierarchy: unsorted times, tied times, incompatible
  units, missing values, and a past that isn't known.

### F1.2 Test harness and continuous integration

- Set up the test system on cl-falsify, with data from cl-isaac seeds, a
  runner that exits non-zero on failure, and the branch-coverage script.
- Add a GitHub Actions workflow on Linux for SBCL, CCL, ECL, ABCL, Clasp,
  CLISP and CMUCL, with only SBCL required to pass and every result visible.
  It runs only when Lisp source or the workflow itself changes.
- List each implementation, version and result in the README.

### F1.3 Time units

- Represent a unit with a name and its exact length in seconds as a rational,
  or no length for units such as the month.
- Convert ticks between units exactly, and signal an error otherwise.

### F1.4 Time indexes

- Regular: start, step and count, with the time of a row computed.
- Ticks: a sorted vector of integers, 64-bit where they fit.
- Ordinal: plain order.
- Look up a row by time in each, at, before or after a given time.
- Refuse tied times by default, and allow them on request.

### F1.5 Columns, observed bits and weights

- Hold columns as simple vectors, specialized for double floats and 64-bit
  integers, and general for everything else.
- Keep one bit vector for a column with missing values, and none otherwise.
- Keep an optional column of weights.

### F1.6 The time series class

- Write constructors that check lengths and order, and copy unless told not to.
- Add a predicate for each class, `print-object` and `describe-object`.
- Make slices by position and by time that share storage, and a function that
  copies one out.

## M2. Encodings and lags (0.0.2)

### F2.1 The interface

- Define the generic functions for a row's time, values, observed bits and
  weight, and for the number of rows and the columns' names.
- Define the block functions that fill a caller's vectors.
- Write one conformance test that any encoding can be run through.

### F2.2 Encodings

- Convert from vectors, lists, two-dimensional arrays and (time value) pairs.
- Add runs of equal values, decoded to rows or read as weights.

### F2.3 Appending

- Add the appender, on vectors that double when full.
- Take snapshots that share its storage, and test that later appends never
  change them.

### F2.4 Lags, differences and sums

- Lag and lead, by position or by time, with an error on uneven times when the
  caller doesn't say which.
- Differences, seasonal ones included, and cumulative sums.
- A filter given as numerator and denominator, applied by recursion.
- The three kinds of past: unknown, zero and given values.
- Test the laws in the pitch's section on modules over exact rationals.

## M3. Release 0.1.0

CL-CHANGEPOINT needs this version.

### F3.1 Benchmark

- Time constructing, slicing, decoding, appending, differences and filters, on
  regular and irregular data from fixed seeds.
- Measure pandas, xts and TimeSeries.jl on the same machine outside the
  repository. Record their figures and versions, link their sources, and
  explain in prose how to repeat it.

### F3.2 Documentation

- Write the quick start, a page for each class with its interface, and
  experiments to try.
- Explain gaps and the start of a series, with a Hasse diagram for sets of
  ticks under restriction.
- Write the change log, and notes for the maintainer on Quicklisp and
  Ultralisp.

## M4. Alignment (0.1.1)

### F4.1 Joins on equal times

- Inner, outer and left joins in one merging pass, for any mix of indexes.
- Convert units first, and refuse tied times.

### F4.2 As-of joins

- Backward and forward, with strict or equal times and an optional tolerance.
- Test all joins against their definitions by brute force, empty input
  included.

## M5. Windows and resampling (0.1.2)

### F5.1 Rolling windows

- Windows by rows and by time, over any associative operation, without
  subtracting.
- Means, counts, and any function of a window.
- Test that a very large value leaves no error behind once it has left the
  window.

### F5.2 Resampling

- Buckets of a fixed number of ticks, with a choice of closed side, label and
  origin.
- Mark empty buckets as not observed, with count zero.

## M6. Release 0.2.0

### F6.1 The full benchmark

- Add joins, windows and resampling from 10⁴ to 10⁷ rows, beside the same
  three libraries.
- Repeat every earlier measurement for this version.

### F6.2 Documentation

- Extend the manual and the change log to alignment, windows and resampling.

## M7. Operators (0.3.0)

Needs cl-power-series 0.2.

### F7.1 Operators as objects

- Add the optional system `cl-time-series/operators`, with fractions that hold
  numerator and denominator and are applied by recursion.
- Add, multiply, invert and expand them, and apply a product once.

### F7.2 Power series as operators

- Apply any power series to a series with a known past.
- Fractional differencing.
- Test that a fraction, its expansion and the core's functions agree exactly
  over the rationals, and within stated bounds in floats.

## M8. Neighbours (0.4.0)

### F8.1 local-time

- Convert timestamps to ticks and back, and make calendar buckets.

### F8.2 Lisp-Stat's data-frame

- Convert both ways, with its missing markers turned into observed bits.

### F8.3 SERIES

- Scan a time series as a series of times and one of values, and collect one.
- Try it on the original SERIES and on cl-power-series's kernel.

### F8.4 generalized-reference

- Add methods for its lookup by position and by time.

## M9. Several columns (0.5.0)

### F9.1 Matrices of operators

- Apply a matrix of operators to a series of several columns, as vector ARMA
  needs, with any linear algebra kept inside the repository.
- Add a roadmap line on moving that to the EigenLisp standard libraries.

### F9.2 Coefficients that change over time

- Design the noncommutative product of operators and values, and put the design
  to the maintainer before building it.

## M10. Review and 1.0.0

### F10.1 Full code review

- Review the whole library against this plan and the pitch.
- Fix what it finds, on pull requests of their own.

### F10.2 The frozen interface

- Put the list of exported names to the maintainer.
- Run the tests on LispWorks, with the maintainer's help.
- Release 1.0.0.
