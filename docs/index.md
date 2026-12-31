# cl-time-series documentation

cl-time-series is to be a portable time series data type for Common Lisp. A series has
an exact time index, typed columns, and a record of which values were observed, so a gap
is never confused with a zero.

**It is planned, and has no code yet.** Its core depends on no other library, so it
doesn't have to wait for one. Only the optional lag operators, planned for 0.3.0, need
[CL-POWER-SERIES](https://github.com/thephoeron/cl-power-series) 0.2.0. Until there is a
manual, these documents in the repository describe the library:

| Document | What it holds |
| --- | --- |
| [README](https://github.com/thephoeron/cl-time-series/blob/main/README.md) | What the library is to do, and where it stands |
| [Pitch](https://github.com/thephoeron/cl-time-series/blob/main/PITCH.md) | The approved design, and its sources |
| [Build plan](https://github.com/thephoeron/cl-time-series/blob/main/BUILD-PLAN.md) | The ten milestones to 1.0.0 |
| [Survey](https://github.com/thephoeron/cl-time-series/blob/main/SURVEY.md) | What there already is, in Common Lisp and in other languages |
