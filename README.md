# cl-time-series

A planned portable time series data type for Common Lisp. A series has an
exact time index (regular, irregular or plain order), typed columns, and a
record of which values were observed, so a gap is never confused with a zero.
Other encodings, such as runs of equal values, plug in behind one interface.
Later versions add joins, rolling windows and resampling, and lag operators as
objects through cl-power-series, in an optional system. The core depends on
no other library.

**Status: pitch only. No code yet.** It will be built from the build plan, one
milestone at a time, each after the maintainer approves it.

- [PITCH.md](PITCH.md): the approved pitch, with the design, scope,
  portability approach, decisions and the sources checked.
- [BUILD-PLAN.md](BUILD-PLAN.md): the implementation plan as milestones,
  features and tasks, with the decisions still open.
- [SURVEY.md](SURVEY.md): the novelty survey (metadata only) of prior art in
  Common Lisp and other languages.

## About this library

The pitch, survey and build plan were written by Claude (Anthropic).
"the Phoeron" Colin J.E. Lupton <thephoeron@protonmail.com> proposed and
approved the idea, and orchestrates and maintains the project.

## License

MIT. See [LICENSE](LICENSE).
