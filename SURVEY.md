# Novelty survey: CL-TIME-SERIES

Date: 2026-12-31 · Written with the pitch ([PITCH.md](PITCH.md))
Author: Claude (generated on request) · Orchestrator: "the Phoeron" Colin J.E. Lupton <thephoeron@protonmail.com>

## Summary

This is a **metadata survey**: it searched names, descriptions, exported symbols, the dists' system indexes and code-search hits, then read the closest candidates. Name and description matching can miss a feature buried inside a larger library.

**Verdict: partly novel.** One full time series type exists in Common Lisp, in CLML, and it handles evenly spaced double-float data only.

- **Closest:** `clml.time-series` in CLML (Quicklisp, LLGPL).
- **Closest for the methods on even spacing:** SAPA, Percival's spectral analysis code of 1993, on plain vectors.
- **Closest for tables:** cl-arrowframe, which groups nanosecond timestamps into fixed bins.

**Not found in any Common Lisp code searched:** an irregular time index on a series type, as-of joins, a gap record beside typed columns, lag operators as objects, or several encodings behind one interface.

## What was searched

- **Quickdocs:** time-series, timeseries, time, series, resample, rolling, window, lag, tsdb, gorilla, ohlc, candlestick, data-frame, dataframe, temporal, moving-average, arima, calendar, interval, autocorrelation, forecast. Hits that matter: periods, local-time, local-time-duration, cl-interval, time-interval, temporal-functions, series, data-frame. CLML didn't come up under these words, so the site misses features inside larger libraries.
- **Ultralisp:** timeseries, resample, rolling, tsdb, gorilla, ohlc, candlestick, dataframe, lagged, moving-average, arima, autocorrelation, forecast, downsample, asof, tick-data, influxdb. Hits that matter: teddy (a plotting function for time series), cl-arrowframe, cl-mathstats (autocorrelation).
- **Dist indexes:** Quicklisp 2026-12-26 and Ultralisp 20261231012000, system names searched for time, series, tsdb, influx, frame, period, interval, finance, candle, signal, calendar and similar.
- **GitHub code search,** language Common Lisp, first 30 to 40 hits of each: "time-series" (193), timeseries (151), "moving average" lag (15), "defclass time-series" (6), "asof join" or "as-of join" (0), resample interval timestamp (25, none relevant), ohlc candle (24), gorilla compression xor timestamp (22, none relevant after the filter for word lists), "lag operator" or backshift (0), "rolling mean" or "moving-average" (0). The last two zeros look doubtful, because CLML and SAPA describe such functions, so a zero there proves little.
- **Web:** four searches for Common Lisp time series code and for `cl-time-series` as a name.
- **GitHub repository search failed** (HTTP 502 on every try). A repository of this kind with no code-search hit isn't ruled out.

## Closest candidates read

Read in source, never loaded. Quicklisp archives were checked against the index's MD5.

| Candidate | Where and licence | What it has | Overlap |
|---|---|---|---|
| CLML, `clml.time-series` | Quicklisp, clml-20261129-git; LLGPL | `time-series-dataset`: frequency, start and end as a pair of period and position, points with a double-float vector and a label. `lag`, `diff`, `ts-ratio`, `ma`, `acf`, `ccf`, `sub-ts`, `merge-ts`, `ts-`, AR and state-space models, exponential smoothing, burst and anomaly detection. Missing values become NaN | Large for even spacing. No irregular times: its author's tutorial says a series has a regular frequency. `lag` with a positive argument moves the series earlier, as R's does. `merge-ts` keeps the common span of two series of equal frequency |
| SAPA 1.0 | CMU AI Repository; copies on GitHub (read in MBcode/LispUtils) and in Lisp-Stat/xls-archive; copyright Percival 1993, use, copying and changes permitted | Filtering directly and by FFT, exponential smoothing, running medians, tapers, autocovariance, variograms, AR models, spectral estimates | Methods, not a type. Vectors with even spacing |
| cl-arrowframe | Ultralisp; github.com/gwangjinkim/cl-arrowframe; MIT | Columnar tables, filter, select, group, summarise; `tumble` puts integer nanosecond timestamps into fixed bins; Parquet and CSV through DuckDB | Resampling by fixed bins. No joins, index, lags or windows |
| data-frame | Quicklisp, data-frame-20261129-git; MS-PL | Named columns of any vectors, summaries, missing markers such as `:na` | Columns only. No time index, lags or joins found in its source |
| vellum | Quicklisp, vellum-20261129-git; BSD | Data frames with typed columns and nulls, hash joins (inner and left) on equal keys. A sliding window comes from another library it uses | Joins on equal keys. README and API files searched |
| teddy | Quicklisp, 2026-12-26; Unlicense | Data frames, a plot function for a time axis | Little |
| sigma, `time-series.lisp` | github.com/cgore/sigma; BSD | A time series is a non-empty list; several dimensions are a list of arrays | A convention, with accessors and rasterizing |
| bknr.timeseries | github.com/denzuko/bknr.timeseries; BSD | Entries in a bknr datastore, unique timestamps, search by range | Storage and lookup. Its README rules out more |
| periods, `periods-series` | Quicklisp, periods-20260101-git; BSD | Scans calendar periods as SERIES objects and groups a series by period | Calendar buckets over a stream |

**Looked at and set aside:**

- cl-influxdb and cl-rrd: clients of other programs.
- numcl: arrays. No difference or cumulative sum turned up by name.
- candlesticks (github.com/cgore/candlesticks): price bars in PostgreSQL. Its README was read.
- TheodorVonAlpenbach/utils: turning points in a list.
- the-cost-of-nothing: a private class named `time-series` that holds a list of measurements.
- CLIP: `time-series` there means a kind of instrumentation.
- cl-interval, time-interval, temporal-functions and local-time-duration: their descriptions only. They concern intervals and clocks.

## Outside Common Lisp

Read as summaries of documentation or papers:

- **pandas 3.1** (Python): `shift` moves the data by rows, or the index by time when given a frequency; `merge_asof` with direction and tolerance; `resample` with choices for the closed side and the label.
- **zoo** (R; Journal of Statistical Software 14(6), 2005): an index of almost any ordered class, regular or not; merging by union or intersection.
- **xts** (R): positive lags look back, the opposite of zoo and base R, and its manual warns about it.
- **tsibble** (R): each index value appears once for each key, and gaps with no row are told apart from rows with a missing value.
- **TimeSeries.jl** (Julia): sorted timestamps, lag, lead, moving windows, collapsing to longer periods, four kinds of join.
- **Apache Arrow 1.5:** a validity bitmap that may be left out when nothing is null; run-end encoding with random access in log time.
- **Gorilla:** second differences of times and XOR of values, from summaries only.

## Name

No system named `cl-time-series`, `cl-timeseries` or `time-series` is in either dist, and one web search found no project by those names. Related names in use: the system `clml.time-series`, the package `sigma/time-series`, and the class `time-series` inside the-cost-of-nothing. Repository search couldn't be run.

## Refused sites and failed searches

- **Refused by the workspace's network settings:** www.vldb.org (the Gorilla paper) and api.crossref.org (citation checks).
- **Failed:** GitHub repository search (HTTP 502).
