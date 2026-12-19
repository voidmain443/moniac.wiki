[한국어](현재-상태와-다음-작업)

The state on 19 December 2026. Change this page whenever the state changes.

## Where things are

| Place | Contents |
|---|---|
| PyPI | 0.1.0, published on 15 December 2026 |
| `main` | 0.1.0 and the plan for 1.0 |
| `phase-1` | 0.2.0: the ten tasks of phase 1, two rounds of fixes, the release preparation and this round of documentation |
| Documentation site | The contents of `main`, so it still describes 0.1.0 |

The last full check of `phase-1` passed: 1576 tests with 94% coverage, every rule of the specification, 47 conformance models with no regression, the practice notebooks, the lowest supported versions and both documentation sites. CI passed on Linux, macOS and Windows, except for the job that downloads data from outside services.

## Known problem: data services

On 19 December 2026 FRED refused some downloads by programs with 403 (Access Denied): every time on the computer where this version was prepared, and in two of four runs on GitHub's servers. In the other two runs the World Bank did not answer. The cause is not in moniac: the same code passed two days earlier, and FRED refuses `curl` as well.

`mn.data.fred` then raises `DataSourceError`, in 0.1.0 as well as in 0.2.0. Try again later, or download the series with a browser and read the file with pandas, as the [calibration guide](https://github.com/voidmain443/moniac/blob/phase-1/docs/en/howto/calibrate.md) explains. If FRED still refuses when 0.2.0 is due, move `mn.data.fred` to FRED's official API, which needs a free key, and correct the pages that say FRED needs no key.

## What 0.2.0 adds

- The model IR: `m.to_ir()`, models as JSON, `mn.diff` and `m.explain()`
- Specification 0.1: SD-Markdown with its grammar, the IR with its JSON Schema, the simulation and the built-in functions, in 134 rules
- Tests for every built-in function and a conformance suite that runs the SDXorg test models
- polars results with `mn.options`, xarray export, and any dataframe library as input
- `rng` arguments, grid sweeps, method forms such as `demand.smooth(4)`, and `m.with_params()`
- A glossary of 141 terms in English and Korean, how-to guides and explanation pages

The [changelog](https://github.com/voidmain443/moniac/blob/phase-1/CHANGELOG.md) has the full list.

## Waiting for a decision

1. The release of 0.2.0. [Releasing](Releasing) has the steps; check first whether FRED answers again. Until then `pip install moniac` installs 0.1.0.
2. The start of phase 2. T10 (named dimensions), T12 (XMILE), T50 (practice in the browser) and T05 (diagram code) can start side by side. The [Roadmap](Roadmap) explains the order.

## Small follow-ups

- The weekly link check fails when `kosis.kr` does not answer GitHub's servers in time, although the link works. Try such an address once more, and report a second timeout as a warning.
- import-linter 2.18 renamed the setting `ignore_imports` to `ignored_imports` and warns about the old name in `pyproject.toml`.
- CI can check the types of `src/moniac/ir` as strictly as `core`, since it has no errors.
- The GitHub release notes are generated from pull requests, so they are almost empty. The changelog section would serve better.
- `src/moniac/core/model.py` is longer than the 600 lines the code rules aim for.

## Questions to settle before 1.0

Specification 0.1 marks ten rules as provisional. They describe what moniac does now and will be checked against XMILE: what happens when the length of a run is not a whole number of steps, `MODULO` of negative numbers, how `ROUND` treats halves, `RANDOM_NORMAL` at its bounds, delays in `DELAY_FIXED` that are fractional, changing or zero, the discount factor of `NPV`, the end of `PULSE_TRAIN`, and time functions under RK4 and adaptive solvers. The [open questions](https://github.com/voidmain443/moniac/blob/phase-1/docs/en/spec/open-questions.md) list the alternatives for each.

## Continuing on another computer

1. Set it up as the [development guide](Development-Guide) describes, switch to `phase-1` and run the tests once.
2. Open the repository in [Claude Code](https://code.claude.com/docs/en/setup). It reads `CLAUDE.md`, which points to the plan, the decisions and the rules.
3. Start with the first item under "Waiting for a decision", and update this page when it is done.
