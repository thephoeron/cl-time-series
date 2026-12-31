# Pitch: CL-TIME-SERIES — a time series data type with exact time, honest gaps and lag operators, in portable Common Lisp

Date: 2026-12-31 · Status: **approved by Colin 2026-12-31 (repository thephoeron/cl-time-series), with every pick below and its core standing alone; pitch only, on demand; novelty survey done: partly novel (prior art note: CLML, in Quicklisp, has a `time-series-dataset` class with lag, difference, moving averages and merging, for evenly spaced double-float data only; no Common Lisp library was found with irregular times, as-of joins or lag operators as objects); its own library, not a fold-in**
Author: Claude (generated on request) · Orchestrator: "the Phoeron" Colin J.E. Lupton <thephoeron@protonmail.com>

## In short

- **What:** a time series type with an exact time index, typed columns and a record of what is missing, behind an interface that other encodings plug into.
- **The algebra:** lags, differences and filters act on it as power series, in an optional system on cl-power-series.
- **Main choice, now settled:** the core doesn't depend on cl-power-series, so it and CL-CHANGEPOINT can start before that library exists.
- **What the trial changed:** a filter such as an ARMA model must stay a fraction. Expanded into a power series, it took about 1500 times as long on 10,000 points.

## How this idea was chosen

Colin asked how CL-CHANGEPOINT would represent a time series, then proposed that time series become a library of their own, as an algebraic data type built on cl-power-series. So no unrelated candidates were generated and the variety rule wasn't applied. The alternatives below are designs within the idea.

The starting design is the representation section of the CL-CHANGEPOINT pitch of the same day. That pitch is revised to build on this one.

Earlier documents read: the CL-CHANGEPOINT and CL-POWER-SERIES pitches and surveys of 2026-12-31, in full. The CL-CHANGEPOINT run searched every earlier pitch and survey for "time series" and found nothing that bears on this. The nearest pool entries, as that pitch records them, are forecasting and Gorilla compression.

Open standards: none applies, so this sits outside EigenLisp Open Standards.

## Is a time series a module over power series?

**Not quite: it is an element of one, and only when nothing is missing.** Write z for the lag, so (zx)ₜ = xₜ₋₁, and K for the field of values (ℚ in the checks). Which ring acts depends on the data:

| Data | Ring that acts | Notes |
|---|---|---|
| n points, evenly spaced, zero before the start | K[[z]]/(zⁿ), so every power series acts | Exact, with no convergence question. The data is a free module of rank 1 for each column. f is invertible exactly when f(0) is a unit |
| n points, and nothing known before them | None on the whole window | A polynomial of degree d still gives values at the last n − d points. An infinite f gives none |
| Data with earlier values given | Zero past, plus a correction | For φy = θx: y = (θx + c)/φ, where the polynomial c comes from the earlier values |
| Two-sided, zero far enough back | K((z)) | Laurent series |
| Two-sided and unbounded | K[z, z⁻¹] only | 1/(1 − φz) has no unique value, because φᵗ is in the kernel of 1 − φz. On bounded real or complex data, f with Σ\|fₖ\| < ∞ acts |
| Uneven times, or gaps | No ring | See below |

**The start of a finite series** is therefore a choice that no algebra makes. With zero past, the first difference starts with x₀ itself, which is rarely what is meant. With an unknown past, it starts one step later. In 200 random ARMA cases with given past values, taking the past as zero changed the answer every time.

**Lead isn't lag's inverse.** z isn't a unit in K[[z]]/(zⁿ), so a lead is a separate operation that loses the last points. One-sided data under the shift the other way is a different module, over polynomials only. That is the shift module of algebraic systems theory (Yekutieli 2004).

### Gaps

Take a series as a partial function on integer ticks, and let sums exist only where both sides do. For one fixed set of ticks this is a vector space. Across different sets it isn't even a group: x − x is zero on the ticks of x and nothing elsewhere, so there is no single zero. It is a union of groups indexed by the sets of ticks.

What survives is an inequality. For polynomials f and g:

- **f(gx) is a restriction of (fg)x.** Both agree wherever the first is defined. The proof is one line: the lags fg reads are among the sums of a lag of f and a lag of g.
- **So multiply operators before touching the data.** With f = 1 + z, g = 1 − z and one point in ten missing, the trial kept 16,025 points applying fg and 14,372 applying g then f.
- **An infinite filter doesn't survive a gap.** Its recursion needs its own last value, so every later value is unknown until it is restarted with given ones.
- **Reading a gap as zero** restores the module and spoils the data. In the same trial it invented a first difference at 19% of the steps.

### Uneven times

Two different things are called a lag, and they agree only on even spacing:

- **By time:** move every point δ ticks later. It is always defined and changes only the index. But x minus its own lag exists only at ticks where both have a point, which may be nowhere.
- **By position:** take the value k rows back, however long ago that was. It is always defined after the first k rows, but it isn't a shift in time, and an ARMA model applied to it ignores the times.

The library asks which one is meant when the times are uneven, and signals an error if it isn't told.

### Seasonal lags, and the pointwise algebra

- **Seasonal differencing** is 1 − zˢ, and it commutes with 1 − z. Seasons of unequal length, such as months counted in days, aren't a power of z. Counting in months makes them one.
- **Pointwise products** make the values a ring on which z acts as an endomorphism: z(xy) = (zx)(zy). Other operators don't respect the product: (1 − z)(xy) = ((1 − z)x)y + (zx)((1 − z)y).
- **Coefficients that change over time** need z·a = (za)·z, so operators and values together form a noncommutative ring of skew polynomials. cl-power-series doesn't cover that, and it is a later item here.
- **Downsampling** by k commutes with filters only in the form ↓ₖ f(zᵏ) = f(z) ↓ₖ.

### Where this earns its place

| Part of the interface | Does the algebra do work there? |
|---|---|
| Combining filters before applying them | Yes: one pass, and more points survive gaps |
| Undoing a filter | Yes: it says when an inverse exists |
| The start of the series | Yes: it separates the three cases, so the caller states one |
| Fractional differencing, (1 − z)^d for non-integer d | Yes: it is a power series and not a fraction |
| Tests | Yes: the laws above are the properties to check |
| Rolling sums | In part: (1 − zᵏ)/(1 − z) is right exactly and dangerous in floats, as shown below |
| Rolling maxima and medians, joins, resampling | Description only, or nothing |

So the module view shapes the operators, and the data type itself stands without it.

## The gap in Common Lisp

Other ecosystems treat this type as basic equipment: pandas in Python, zoo, xts and tsibble in R, TimeSeries.jl in Julia. Common Lisp has pieces:

- **CLML** has the only full type found. It takes a frequency and a start, converts every value to a double float, and marks missing values with NaN. It has no irregular times, and it comes with CLML's datasets and licence (LLGPL).
- **SAPA** (1993) has filters and spectral estimates on plain vectors, for even spacing. It is in neither dist.
- **Data frames** (Lisp-Stat's data-frame, vellum, teddy, cl-arrowframe) have columns but no time index. cl-arrowframe groups nanosecond timestamps into fixed bins.
- **Dates and periods** (local-time, periods) handle time and not data.

Nothing found has an as-of join, a stated rule for gaps, or a filter as an object.

## The idea

### 1. The type

A time series is a time index, columns of values, and a record of which values were observed. Weights are optional.

- **Time index,** one of three classes:
  - `regular-index`: a start, a step and a count. The time of a row is computed.
  - `tick-index`: a sorted vector of integer ticks, 64-bit where they fit.
  - `ordinal-index`: plain order, as for commits. Lags by position only.
- **Time unit:** a name and its exact length in seconds as a rational number, such as 1/44100. A unit like the month has no fixed length. Converting between units is exact or signals an error.
- **Columns:** simple vectors, specialized for double floats and 64-bit integers, and general for rationals and big integers. Several columns share one index.
- **Observed or not:** one bit vector for each column with anything missing, and none otherwise. Apache Arrow does the same. So a regular series with a gap stays regular, and a gap is never confused with zero, NIL or NaN.
- **Weights:** a column saying how many observations a row stands for.
- **Tied times:** an error by default. They can be allowed when the series is made, and then joins that need one row for each tick refuse them.

**Is it an algebraic data type?** Partly, in the strict sense. The index is a sum of three variants and the series is a product, but both carry conditions that a free constructor can't: sorted ticks, equal lengths. Two encodings of the same data should also count as equal. So these are CLOS classes with constructors that check, a predicate for each variant, `print-object`, `describe-object` and docstrings. That is what BAPHOMET needs to add a compatibility layer from outside. There are no custom definers.

### 2. Encodings behind one interface

Bytes are for one column with 64-bit ticks and double floats. Figures marked † come from the trial, in SBCL.

| Encoding | Read a row | Append | Bytes per point | Precision | Suits |
|---|---|---|---|---|---|
| Columns, regular index | Constant | Copy | 8 | Exact | Prefix sums, segmentation, filters, windows |
| Columns with ticks | Constant by row, log n by time | Copy | 16 | Exact | The same, on uneven times; joins |
| Runs of equal values | log r for r runs | Constant | 24 a run: 4.0† on a gauge that rarely moves, 24† on noise | Exact if ticks in a run are even | Status signals; costs that take weights |
| Event list, (time . value) | Linear | Constant | 48† | Any Lisp object | Collecting, merging, small data |
| Compressed blocks, like Gorilla | Read the block from its start | Constant | 0.55† on the gauge, 8.1† on noise | Lossless | Storage and transport, not algorithms |
| Append-only column | Constant | Constant on average | 8 or 16, up to twice that | Exact | Live data, online detectors |

No row wins, so none is made the single encoding:

- **Columns are the working form.** Every algorithm in scope reads them, and slices of them cost nothing.
- **Everything else decodes into them,** a block at a time. One generic call for each element took 17 ms over a million doubles, one for each block of 1024 took 1.7 ms, and a typed column 1.3 ms.
- **The interface:** `point-count`, `column-names`, `time-at`, `position-at`, `value-at`, `observed-p`, `weight-at`, and the block functions `fill-times`, `fill-values`, `fill-observed` and `fill-weights`. A new encoding needs a class and these methods.
- **In 0.1:** columns, runs, append-only columns, and conversion from vectors, lists, two-dimensional arrays and (time value) pairs.
- **Compressed blocks stay with the Gorilla entry in the project's idea pool.** The trial's encoder and decoder round-tripped 200,000 points, so an encoding class for them is feasible later. For comparison, the Gorilla paper's average is 1.37 bytes a point, and a point can take up to 145 bits, both as Redis reports them.

### 3. Slices, sharing and appending

- **A series is immutable by contract.** Common Lisp can't enforce that on vectors, so constructors copy unless told not to.
- **Slices** by position or by time are a start and an end on shared columns. Reading one costs the same as the whole column. A displaced array took twice as long. A small slice keeps its large parent alive, so there is a function to copy it out.
- **Appending** goes through a separate mutable object, `time-series-appender`, on vectors that double when full. A million appends took 6 ms. A snapshot is a slice of the current vector, so it costs nothing, and later appends write past its end.
- **One writer.** 0.1 makes no promise about reading a snapshot in another thread while the first keeps appending.

### 4. Lag, difference and cumulative sum

These are in the core, on plain vectors, with no algebra library.

- **Positive lags look back:** the lag by 1 at time t is the value at t − 1. pandas, xts and TimeSeries.jl agree. R's `lag` and zoo go the other way, and so does CLML.
- **The past is an argument:** unknown (the default), zero, or given values.
- **With an unknown past,** the result keeps the index and marks the first points as not observed, so it still lines up with the original.
- **An operator with an infinite expansion** signals an error when the past is unknown.
- **A filter given as two coefficient vectors,** numerator and denominator, is applied by direct recursion.

### 5. Alignment, windows and resampling

- **Joins:** inner, outer and left on equal ticks, by one merging pass. **As-of** joins take the last row at or before each time, or the next one after it, with an optional tolerance. The trial's as-of and outer joins matched their definitions on 300 random pairs, and joining a million points to a million took 12 and 44 ms.
- **Different units** are converted exactly first, or the join signals an error.
- **Rolling windows** by rows or by time, for sums, means, extremes, counts or any function.
- **No prefix differences for float sums.** After one value of 10¹⁶ had left the window, rolling sums over values between 1 and 2 were still wrong by up to 51% by that method. Sums built from block prefixes and suffixes, which only add, stayed within 7 × 10⁻¹⁶ and cost 8.7 ms against 3.7 (errors checked on the first 5000 windows). They need only an associative operation, so extremes use the same code.
- **Resampling** into buckets of a fixed number of ticks, closed on the left and labelled by their start unless told otherwise. An empty bucket is marked as not observed, with count zero.

### 6. Operators, in an optional system

`cl-time-series/operators` depends on cl-power-series 0.2 and makes operators objects: add them, multiply them, invert them, expand them, then apply the result once.

- **Fractions stay fractions.** A class holds numerator and denominator and applies them by recursion.

| ARMA(1,1), double floats | Recursion | Expanded series |
|---|---|---|
| 1000 points | 0.005 ms | 0.59 ms |
| 10,000 points | 0.052 ms | 80 ms |

- **Expansion is for the rest:** fractional differencing, impulse responses, and exact checks. With d = ½, applying (1 − z)^½ twice gave the first difference exactly over ℚ. The usual way takes time growing with n², and Jensen and Nielsen (2014) reduce it to n log n. cl-power-series chooses the naive product for floats, so long float series stay slow at first.
- **cl-power-series has no rational functions before its 0.4,** so the fraction class lives here until then.
- **Several columns** need matrices of operators, as in vector ARMA. That comes later.

### 7. Neighbours

- **Lisp-Stat's data-frame:** conversion both ways in an optional system. It marks missing values with keywords such as `:na`, which become the observed bits. The core doesn't build on it: it has no time index, its columns are arbitrary vectors, and its licence is MS-PL.
- **SERIES:** an optional system scans a time series as a series of times and one of values, and collects one back. With the modernized kernel, a time series could be scanned directly. Joins read their inputs at different rates, so they won't fuse. The replacement that moves existing SERIES code onto that kernel is to be a library of its own, and nothing here depends on it.
- **local-time:** an optional system converts timestamps to ticks and makes calendar buckets. The core never parses dates and knows no time zones.
- **generalized-reference:** methods for its lookup in an optional system, because it depends on SERIES, which doesn't compile on Clasp's nightly.
- **CL-CHANGEPOINT:** the first user.

## Should the core depend on cl-power-series?

Colin's proposal was a library built on it. There were three ways to do that, and the trial bore on the choice. Colin approved A on 2026-12-31.

| | What it gives | What it costs |
|---|---|---|
| **A. Core alone, operators optional** (approved) | Work can start now. CL-CHANGEPOINT waits for one small library. People who want only the data type load nothing else | The algebra arrives third, in 0.3. Lag, difference and cumulative sum exist twice, here on vectors and there as power series, and tests must keep them equal |
| **B. Core on cl-power-series** | One picture from the start, and every filter an object from the first release | Nothing before cl-power-series 0.2, which follows its whole kernel. Every user loads the whole algebra. Applying filters still needs the recursion here, for speed |
| **C. Core on the SERIES kernel only** | Its growing vectors could hold the columns. Lag, difference and sum could fuse without storing what lies between | Nothing before that kernel. Joins don't fuse. Unboxed storage in those vectors is planned and untried |

A leads to B or C later without breaking anything: both only add systems. Going from B back to A would break users.

## Out of scope

- Forecasting and fitting models (another idea in the project's pool), seasonal decomposition, spectral estimates.
- Plotting, and what a data frame does: grouping by other columns, joins on other keys.
- Storage engines and clients for time series databases. cl-influxdb covers InfluxDB.
- Filling gaps by estimation. Carrying the last value forward is an as-of join.

## Who benefits

- **CL-CHANGEPOINT,** and any later library for forecasting or decomposition.
- **Services** that record metrics and compare streams with different clocks.
- **Benchmark histories,** Colin's libraries included: ordinal index, one row for each commit.
- **Finance, sensors and physics runs,** where times are uneven and rounding them loses data.

## Portability

- Portable Common Lisp and ASDF. The core has no dependencies.
- No C sources, no CFFI, no CL-GNRM. The core needs no linear algebra. If matrix operators do, a small solver goes in the repository, with a roadmap line to move it to the EigenLisp standard libraries.
- 64-bit ticks and doubles are stored unboxed where a Lisp has such arrays, and correctly everywhere else.
- No name clashes with SERIES's exports. Its `subseries` was the one clash among the 51 names tried, so slices are `slice-by-position` and `slice-by-time`.
- CI on the usual seven Lisps, only SBCL required. The systems that need SERIES skip Clasp for now.
- MIT licence, strict SemVer 2, a docstring on every definition. A Hasse diagram for sets of ticks under restriction, where gaps are explained.

## Tests

In cl-falsify, with data from cl-isaac seeds so that every trial replays anywhere:

- **Encodings:** every encoding of the same data gives the same rows, times, observed bits and weights, whole and in blocks of any size.
- **Slices:** a slice equals the copied-out part, and appending never changes an earlier snapshot.
- **Joins and windows:** equal to their definitions by brute force, at the ends and with empty input too.
- **Lags:** the laws of the module section over rationals: zero past against direct recursion, given past against the correction formula, difference then sum, seasonal operators commuting.
- **Gaps:** f(gx) is a restriction of (fg)x, and nothing is ever read from an unobserved value.
- **Operators (0.3):** the fraction, its expansion and the core's functions agree exactly over ℚ, and within stated bounds in floats.
- **Exactness:** nanosecond ticks round-trip, and unit conversion is exact or an error.
- Branch coverage with sb-cover, and deliberate breaks that the suite must catch.

## Benchmark

In the repository, Lisp only: as-of and outer joins, rolling mean and maximum, resampling, difference, and an ARMA filter, at 10⁴ to 10⁷ rows, regular and irregular, from fixed seeds. Beside our figures stand those of pandas, xts and TimeSeries.jl, measured on the same machine outside the repository, with links to their sources and prose instructions for repeating them. pandas and xts have C cores, so the comparison shows how far off we are and not a win.

## Premises checked

| Premise | From | Result |
|---|---|---|
| Time series deserve a library of their own | Colin | Supported: the type is useful without change points, and no Common Lisp library offers it for uneven times |
| It should be an algebraic data type | Colin | Partly: the index is one; the series needs checked constructors |
| It should be built on cl-power-series | Colin | Partly: the operators should be. The data type gains nothing from it, and would wait for it |
| A time series is a module over power series | Claude, while planning | Corrected: it is an element of one, only with a zero past and no gaps |
| ARMA operators are the power series that act | Claude, while planning | Corrected in practice: they are fractions, and must stay so for speed |
| A gap isn't a zero | Claude, while planning | Verified, with counts |
| The core doesn't need the algebra | Claude, while planning | Verified for everything planned in 0.1 and 0.2 |
| The SERIES kernel could be a middle way | Claude, while planning | Partly: for storage and fused filters, not for joins |
| Columns are the one encoding to settle on | Claude, while planning | Corrected: the working form, with the others kept behind an interface |

## Implementation plan

The implementation plan is in [BUILD-PLAN.md](BUILD-PLAN.md), as milestones, the features in each and the tasks in each feature. Each milestone waits for the maintainer's approval. In outline:

- **0.1.0:** the type, its encodings, slices and lags (M1 to M3). CL-CHANGEPOINT needs this version.
- **0.2.0:** alignment, windows and resampling (M4 to M6).

### Roadmap after 0.2

- **0.3, operators:** `cl-time-series/operators`, once cl-power-series 0.2 is out. Fractional differencing.
- **0.4, neighbours:** the optional systems for local-time with calendar buckets, data-frame, SERIES and generalized-reference. Any of them can move up if something needs it.
- **0.5, several columns:** matrices of operators, and coefficients that change over time.
- **Later:** compressed blocks, if the pool's Gorilla entry is built. Any linear algebra moves to the EigenLisp standard libraries.
- **Before 1.0.0:** a full code review of the whole library, then the exported interface is frozen.

## Decisions

The approval on 2026-12-31 took my pick on each of these. Any of them can still change.

1. **Dependency.** The core stands alone, with operators in an optional system on cl-power-series. The alternatives were a core on cl-power-series, or on its SERIES kernel.
2. **Name.** `cl-time-series`. No system in either dist has it. CLML's `clml.time-series` and the package `sigma/time-series` are different names, so nothing clashes.
3. **Scope of 0.1.** The type, encodings, slices and lags, with joins, windows and resampling in 0.2, because that lets CL-CHANGEPOINT start soonest. The alternative was all of it in 0.1.
4. **Start of a series.** An unknown past by default, with the affected points marked as not observed. The alternatives were a zero past, or shorter results as zoo and TimeSeries.jl give.
5. **Gaps.** Observed bits beside each column. A marker such as NIL inside it would force every column to be a general vector.
6. **Element types.** Double floats, 64-bit integers, and a general vector for rationals and everything else, from 0.1.
7. **Runs in 0.1.** Yes, because CL-CHANGEPOINT uses them.
8. **Compressed blocks.** Left to the pool's Gorilla entry, and not on this roadmap until that is built.
9. **Classes.** Ordinary CLOS classes. A metaclass of their own through closer-mop has no use yet, and it would be the core's only dependency.

## Alternatives considered

Designs within the idea, ranked by novelty, the gap filled, usefulness and fit:

1. **A type of its own, with optional operators:** this pitch.
2. **The same type inside CL-CHANGEPOINT:** the version of that pitch before today's revision. Less work for that library alone, and no help to any other.
3. **An index on Lisp-Stat's data-frame:** joins an existing community and gets summaries and file reading at once. It would inherit MS-PL and untyped columns, and every algorithm would have to check for missing markers.
4. **A time series as a power series object:** the closest to the original idea. It has no place for gaps, uneven times or a start other than zero, so all of them would sit beside it anyway.
5. **Reviving CLML's module:** it has the most methods, exponential smoothing and state-space models among them. It is tied to CLML's datasets, to even spacing and to LLGPL.
6. **Arrow's memory format:** exchange with other languages without copying. It needs foreign memory, and so CFFI. The columns and observed bits here are close enough to convert.

The idea had no entry in the project's [idea pool](https://github.com/thephoeron/random-lisp-libraries/blob/main/pool/candidates.md).

## Prior art

Full list in [SURVEY.md](SURVEY.md). The closest:

- **CLML, `clml.time-series`** (Quicklisp; LLGPL): `time-series-dataset` with a frequency, start and end, points holding double-float vectors and a display label; lag, difference, ratio, moving average, autocorrelation, merging and subtracting two series over their common span, autoregressive and state-space models, exponential smoothing. Even spacing only.
- **SAPA** (Percival 1993; free to use, copy and change): filtering, tapers, autocovariance, AR models and spectral estimates on vectors.
- **cl-arrowframe** (Ultralisp; MIT): columnar tables with fixed time bins and grouping.
- **vellum** (Quicklisp; BSD), **data-frame** (Quicklisp; MS-PL), **teddy** (Quicklisp; Unlicense): data frames. vellum has hash joins on equal keys.
- **sigma, `sigma/time-series`** (GitHub; BSD): a time series is a list, or a list of arrays.
- **bknr.timeseries** (GitHub; BSD): entries in a persistent store, found by range of timestamps.
- **periods** with `periods-series` (Quicklisp; BSD): groups a SERIES object by calendar periods.

**What would be new in Common Lisp:** exact irregular time indexes, observed bits, as-of joins, several encodings behind one interface, a stated rule for the start of a series, and lag operators as objects.

## Fold-in verdict

Its own library. Of the seven existing libraries, cl-falsify is the closest, and only because it would test this one. CL-CHANGEPOINT could hold the type, but forecasting, metrics and joins would then depend on a segmentation library. Folding it into cl-power-series would make people load algebra to store data.

## Uncertainties

- **The module and gap statements are my own reasoning,** checked by exact arithmetic on random cases in the trial. The laws for zero past and for gaps have short proofs. I haven't found a source that states the gap inequality, and I didn't look hard. The two-sided row of the table is standard theory from memory.
- **Yekutieli's paper was read through a tool's summary.** arXiv lists two versions, the last of May 2004, and no journal reference. Whether it was published, and how a published text differs, I couldn't determine.
- **Timings and sizes are for SBCL 2.7.0** on a shared cloud machine: medians of five runs, good for ratios of two or more. Other Lisps, above all CLISP and ABCL, may box or dispatch very differently.
- **The compression figures depend on the data.** Mine are two made-up signals. The Gorilla paper wasn't read, because its site is refused here. Its figure and the 145-bit limit come from Redis's article.
- **Block prefixes and suffixes for windows** are a known method for running maxima. I tested sums by rows only, not extremes or windows by time.
- **The speed ratio for filters** is for one ARMA(1,1) with the naive product. A fast product would narrow it, but cl-power-series avoids those for floats.
- **What cl-power-series offers, and in which version,** is only its pitch's plan, as revised on the same day.
- **Prior art was read, not run.** Statements about CLML's lag direction come from its source.
- **pandas, xts, zoo, tsibble and TimeSeries.jl** were read as summaries of their documentation or papers. For zoo, the arXiv text names the journal version (Journal of Statistical Software 14(6), 2005). For tsibble, arXiv version 2 lists no journal reference. I compared neither with a published text.
- **Snapshots across threads** weren't tried.

## Trial

Three throwaway scripts in SBCL 2.7.0, kept in the run's notes and in no repository:

- **The algebra,** over ℚ: 200 random filters with zero past and 200 with given past against direct recursion; differences, sums, seasonal and fractional differencing; downsampling; the pointwise product; 50 series with gaps.
- **Encodings:** a Gorilla-style encoder and decoder, sizes, reading, slicing and appending.
- **Joins, windows and filters:** checked against brute force, then timed.

Every check passed. A fourth script compared the proposed names with the exports of SERIES, alexandria and the standard.

## Sources

Read in source: CLML's `ts-read-data`, `ts-stat` and `ts-util` files, and Lisp-Stat's data-frame, from the Quicklisp release of 2026-12-26; vellum's README; cl-arrowframe, teddy and periods in the parts used; SAPA in a GitHub copy; sigma; bknr.timeseries. Links are in the survey.

Read as summaries of the page:

- Apache Arrow columnar format 1.5: https://arrow.apache.org/docs/format/Columnar.html
- pandas 3.1: https://pandas.pydata.org/docs/reference/api/pandas.merge_asof.html, https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.shift.html and https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.resample.html
- xts, lags and differences: https://search.r-project.org/CRAN/refmans/xts/html/diff.xts.html
- A. Zeileis and G. Grothendieck, "zoo: S3 Infrastructure for Regular and Irregular Time Series": https://arxiv.org/abs/math/0505527
- E. Wang, D. Cook and R. J. Hyndman, "A new tidy data structure to support exploration and modeling of temporal data": https://arxiv.org/abs/1901.10257
- TimeSeries.jl: https://juliastats.org/TimeSeries.jl/dev/api/
- A. Yekutieli, "On the Structure of Behaviors": https://arxiv.org/abs/math/0401109
- A. N. Jensen and M. Ø. Nielsen, "A Fast Fractional Difference Algorithm", J. Time Series Analysis 35 (2014) 428–436, abstract: https://ideas.repec.org/a/bla/jtsera/v35y2014i5p428-436.html
- Redis on Gorilla compression: https://redis.io/blog/redistimeseries-version-1-2-is-here/
- J. O. Smith, multirate noble identities: https://ccrma.stanford.edu/~jos/sasp/Multirate_Noble_Identities.html

Not read: T. Pelkonen and others, "Gorilla: A Fast, Scalable, In-Memory Time Series Database", PVLDB 8(12), 2015.
