[한국어](현재-상태와-다음-작업)

The state on 22 December 2026. Change this page whenever the state changes.

## Where things are

| Place | Contents |
|---|---|
| PyPI | 0.1.0, published on 15 December 2026 |
| `main` | 0.1.0 and the plan for 1.0 |
| `phase-1` | 0.2.0, finished. Its release is on hold, and the branch takes nothing but fixes for the release |
| `phase-2` | The working branch: 0.2.0 and the tasks of phase 2 as they are merged |
| Documentation site | The contents of `main`, so it still describes 0.1.0 |

The last full check of `phase-1` passed: 1594 tests, every rule of the specification, 47 conformance models with no regression, the practice notebooks, the lowest supported versions and both documentation sites. All 14 jobs of CI passed, on Linux, macOS and Windows, with the jobs that call the data services and fetch the outside links.

## What 0.2.0 adds

- The model IR: `m.to_ir()`, models as JSON, `mn.diff` and `m.explain()`
- Specification 0.1: SD-Markdown with its grammar, the IR with its JSON Schema, the simulation and the built-in functions, in 134 rules
- Tests for every built-in function and a conformance suite that runs the SDXorg test models
- polars results with `mn.options`, xarray export, and any dataframe library as input
- `rng` arguments, grid sweeps, method forms such as `demand.smooth(4)`, and `m.with_params()`
- A glossary of 141 terms in English and Korean, how-to guides and explanation pages
- `mn.data.fred` reads FRED through its API with each person's own key

The [changelog](https://github.com/voidmain443/moniac/blob/phase-2/CHANGELOG.md) has the full list.

## In progress: phase 2

Four tasks started on 22 December 2026, each with a worker in a worktree and branch of its own:

| Task | Branch | State |
|---|---|---|
| T10, named dimensions | `voidmain443/t10-subscripts` | Started |
| T12, XMILE and PySD | `voidmain443/t12-xmile` | Started |
| T50, practice in the browser | `voidmain443/t50-browser` | Started |
| T05, split of the diagram code | `voidmain443/t05-split-viz` | Started |

A finished branch is merged into the working branch, one at a time and with all checks after each merge, and the result is pushed to `phase-2`. T11 (modules) and T18 (more built-in functions) start when T10 is merged, and T17 (structure catalog) after T11. The [Roadmap](Roadmap) explains the order.

## Data services and API keys

`mn.data.fred` needs an API key in 0.2.0, as ECOS and KOSIS do: FRED identifies every request by a key and asks that each user of a program has their own. The key is free, and moniac ships none (decision 23). The World Bank needs no key. The [calibration guide](https://github.com/voidmain443/moniac/blob/phase-2/docs/en/howto/calibrate.md) explains how to set the keys. In 0.1.0 the function reads the download address of the FRED site without a key, which turned programs away on 19 December 2026.

The new function was checked against the format that FRED documents and against the live service's answer to an unknown key. It has not run with a registered key yet: the tests that call FRED and KOSIS run only when `FRED_API_KEY` and `KOSIS_API_KEY` are set.

## Waiting for a decision

1. The release of 0.2.0. The maintainer put it on hold on 22 December 2026; [Releasing](Releasing) has the steps for the day it goes ahead. Until then `pip install moniac` installs 0.1.0.
2. Whether CI may call FRED and KOSIS every week. It does so when the repository has secrets named `FRED_API_KEY` and `KOSIS_API_KEY`, each with the maintainer's own key (`gh secret set FRED_API_KEY`). Read FRED's terms of use first.

## Small follow-ups

- import-linter 2.18 renamed the setting `ignore_imports` to `ignored_imports` and warns about the old name in `pyproject.toml`.
- CI can check the types of `src/moniac/ir` as strictly as `core`, since it has no errors.
- The GitHub release notes are generated from pull requests, so they are almost empty. The changelog section would serve better.
- The weekly conformance workflow runs once it is on `main`. Check its first run.
- `src/moniac/core/model.py` is longer than the 600 lines the code rules aim for.

## Questions to settle before 1.0

Specification 0.1 marks ten rules as provisional. They describe what moniac does now and will be checked against XMILE: what happens when the length of a run is not a whole number of steps, `MODULO` of negative numbers, how `ROUND` treats halves, `RANDOM_NORMAL` at its bounds, delays in `DELAY_FIXED` that are fractional, changing or zero, the discount factor of `NPV`, the end of `PULSE_TRAIN`, and time functions under RK4 and adaptive solvers. The [open questions](https://github.com/voidmain443/moniac/blob/phase-2/docs/en/spec/open-questions.md) list the alternatives for each.

## Continuing on another computer

1. Set it up as the [development guide](Development-Guide) describes, switch to `phase-2` and run the tests once.
2. Open the repository in [Claude Code](https://code.claude.com/docs/en/setup). It reads `CLAUDE.md`, which points to the plan, the decisions and the rules.
3. Look at the table under "In progress". A task that is not merged exists only on the computer where its worker ran: continue there, or start the task again from `phase-2` with its specification.
