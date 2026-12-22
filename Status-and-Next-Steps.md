[한국어](현재-상태와-다음-작업)

The state on 22 December 2026. Change this page whenever the state changes.

## Where things are

| Place | Contents |
|---|---|
| PyPI | 0.2.0, published on 22 December 2026 |
| `main` | 0.2.0 |
| `phase-1` | 0.2.0 as it was released. The branch has done its work |
| `phase-2` | The working branch: 0.2.0, then the tasks of phase 2 as they are merged |
| Documentation site | The contents of `main`: 0.2.0 |

The last full check before the release passed: 1866 tests, every rule of the specification, the practice notebooks, the lowest supported versions and both documentation sites. The conformance check gave the same result as before for all 173 test models, 47 of them passing. CI passed all 14 jobs on the released commit: the tests on Linux, macOS and Windows, the calls to the data services and the check of outside links.

## What 0.2.0 adds

- The model IR: `m.to_ir()`, models as JSON, `mn.diff` and `m.explain()`
- Specification 0.1: SD-Markdown with its grammar, the IR with its JSON Schema, the simulation and the built-in functions, in 134 rules
- Tests for every built-in function and a conformance suite that runs the SDXorg test models
- polars results with `mn.options`, xarray export, and any dataframe library as input
- `rng` arguments, grid sweeps, method forms such as `demand.smooth(4)`, and `m.with_params()`
- A glossary of 141 terms in English and Korean, how-to guides and explanation pages
- `mn.data.fred` reads FRED through its API with each person's own key, and a guide says where each key comes from
- The fixes of a security review of the whole package, and equations that compute as the specification says

The [changelog](https://github.com/voidmain443/moniac/blob/main/CHANGELOG.md) has the full list, with what behaves differently for someone who comes from 0.1.0.

## The security review of 22 December 2026

The review looked at three things: how model text becomes Python, what the package shows in a notebook and serves in the studio, and what happens to an API key on the way to a data service. The whitelist for equations, the contents of the published files and the studio's server held. What was found is fixed in 0.2.0, each fix with a test, and all of it is in 0.1.0 as well, so 0.1.0 users should upgrade (decision 25).

| Area | What was wrong | Now |
|---|---|---|
| API keys | A failed request kept the key in the error underneath the message and in local variables, which a traceback with variables prints. A redirect took the key to another host | An error leaves with one frame of moniac and no key; the key is masked in any form a service writes it back; no redirect to another host or to HTTP |
| Diagrams in a notebook | A label with a line break and backticks closed the code block around a Mermaid diagram and put HTML into the notebook | Labels are written on one line with Mermaid's character codes, and a code block ends with a longer fence than anything inside |
| Replies of a language model | `GenerationResult` showed the reply as Markdown, in which HTML runs | The reply and the problems are shown as code |
| Studio | "Save layout" wrote through a link named `<model>.layout.json` to another file | The layout goes into a new file, which then takes the name. A link with that name is left as it is, and the studio says so |
| Vensim reader | Whether a string was a path or text depended on which files exist | One line is a path, several lines are text, and `text=` reads text |
| Library | `mn.library.read("../../README")` reached a file outside the library | Only the names of the library are taken |
| Writer | A line break in a unit, note or title became a line of the model | They are written on one line |
| Model IR | Two names that differ only in form (`a` and a full-width `ａ`) both passed | They are one name defined twice |

A check of how equations compute came with the review. Every value is now an IEEE double, as rules SEM-VAL-1 and SEM-VAL-3 say. Before, `(a > 1) + (b > 1)` gave 1 with both conditions true, `ABS(-3) ** 50` wrapped around, and `1 / MAX(0, x)` stopped the run where the rule gives an infinity. 123 new test cases cover it, for one run and for an ensemble.

Known and not changed: a model can ask for more work than a computer finishes (a run of 10 ** 12 steps), so models from people you do not know should run with a time limit, and some malformed files end in a plain Python error where a `MoniacError` belongs.

## In progress: phase 2

Four tasks started on 22 December 2026, each with a worker in a worktree and branch of its own. All four workers have finished; none of the branches is merged or pushed yet.

| Task | Branch | State |
|---|---|---|
| T05, split of the diagram code | `voidmain443/t05-split-viz` | Finished, 4 commits, not merged |
| T12, XMILE and PySD | `voidmain443/t12-xmile` | Finished, 5 commits, not merged |
| T50, practice in the browser | `voidmain443/t50-browser` | Finished, 4 commits, not merged |
| T10, named dimensions | `voidmain443/t10-subscripts` | Finished except the Vensim import of subscripts, 12 commits, not merged |

The branches start from the commit before the security review, and each changed files that the review's fixes changed too: the diagram code (T05), the Vensim reader (T12), the data functions (T50) and the compiler (T10). They are merged into the working branch one at a time, in that order, with all checks after each merge, and each merge keeps the fixes: the tests in `tests/test_hardening.py`, `tests/test_data_sources.py` and `tests/spec/test_spec_semantics.py` fail if one is lost. T11 (modules) and T18 (more built-in functions) start when T10 is merged, and T17 (structure catalog) after T11. The [Roadmap](Roadmap) explains the order.

## Data services and API keys

`mn.data.fred`, `mn.data.ecos` and `mn.data.kosis` each need the user's own API key; all three are free, and moniac ships none (decision 23). The World Bank needs no key. [Get API keys for the data services](https://voidmain443.github.io/moniac/howto/data-keys/) says where each key comes from, how to set it on each system, what each error means and what moniac does with a key.

The FRED function was checked against the format that FRED documents and against the live service's answer to an unknown key. It has not run with a registered key yet: the tests that call FRED and KOSIS run only when `FRED_API_KEY` and `KOSIS_API_KEY` are set.

## Waiting for a decision

1. Whether CI may call FRED and KOSIS every week. It does so when the repository has secrets named `FRED_API_KEY` and `KOSIS_API_KEY`, each with the maintainer's own key (`gh secret set FRED_API_KEY`). Read FRED's terms of use first.
2. The decisions that the workers of phase 2 left for the maintainer: five in T05, nine in T12, five in T50 and eight in T10. They are listed when each branch is merged.
3. Whether the `pypi` environment on GitHub gets a required reviewer. Without one, the push of a `v*` tag publishes at once.

## Small follow-ups

- import-linter 2.18 renamed the setting `ignore_imports` to `ignored_imports` and warns about the old name in `pyproject.toml`.
- CI can check the types of `src/moniac/ir` as strictly as `core`, since it has no errors.
- `ci.yml` and the other workflows name their actions by version; `release.yml` names them by commit.
- The weekly conformance workflow runs now that it is on `main`. Check its first run.
- `src/moniac/core/model.py` is longer than the 600 lines the code rules aim for.
- From the review, not done: a `frame-ancestors` rule in the studio's Content-Security-Policy (it needs testing in the notebook front ends), and `MoniacError`s for the malformed files that end in a plain Python error.

## Questions to settle before 1.0

Specification 0.1 marks ten rules as provisional. They describe what moniac does now and will be checked against XMILE: what happens when the length of a run is not a whole number of steps, `MODULO` of negative numbers, how `ROUND` treats halves, `RANDOM_NORMAL` at its bounds, delays in `DELAY_FIXED` that are fractional, changing or zero, the discount factor of `NPV`, the end of `PULSE_TRAIN`, and time functions under RK4 and adaptive solvers. The [open questions](https://github.com/voidmain443/moniac/blob/main/docs/en/spec/open-questions.md) list the alternatives for each.

## Continuing on another computer

1. Set it up as the [development guide](Development-Guide) describes, switch to `phase-2` and run the tests once.
2. Open the repository in [Claude Code](https://code.claude.com/docs/en/setup). It reads `CLAUDE.md`, which points to the plan, the decisions and the rules.
3. Look at the table under "In progress". A task that is not merged exists only on the computer where its worker ran: continue there, or start the task again from `phase-2` with its specification.
