[한국어](현재-상태와-다음-작업)

The state on 22 December 2026. Change this page whenever the state changes.

## Where things are

| Place | Contents |
|---|---|
| PyPI | 0.2.0, published on 22 December 2026 |
| `main` | 0.2.0 |
| `phase-1` | 0.2.0 as it was released. The branch has done its work |
| `phase-2` | The working branch: 0.2.0, the first four tasks of phase 2 and two tasks of its second round, all merged on 22 December 2026 |
| Documentation site | The contents of `main`: 0.2.0 |

The last full check before the release passed: 1866 tests, every rule of the specification, the practice notebooks, the lowest supported versions and both documentation sites. The conformance check gave the same result as before for all 173 test models, 47 of them passing. CI passed all 14 jobs on the released commit: the tests on Linux, macOS and Windows, the calls to the data services and the check of outside links.

The working branch passed the same checks after the merges: 2536 tests, the 155 rules of specification 0.2, the types, the package layers and both documentation sites. The six practice notebooks ran in the JupyterLite site of the documentation, in a browser. The conformance check covers XMILE files as well since T12: of 283 test models 123 pass, 12 differ and 143 use what moniac does not read yet, mostly subscripts. CI passed all 14 jobs on `phase-2` at commit `25d0513`: the tests on Linux, macOS and Windows, the lowest supported versions, the notebooks, the calls to the data services and the links.

After the two merges of the second round the checks passed again: 3074 tests and the 190 rules of specification 0.2, of which 11 are provisional. In the conformance check 125 of the 283 test models pass, 13 differ and 140 use what moniac does not read yet. CI passed all 14 jobs on `phase-2` at commit `7d87261`, which holds both merges.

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

The first four tasks are merged. They started on 22 December 2026, each with a worker in a worktree and branch of its own, and were merged that day after the release, one at a time and with all checks after each merge. The branches start from the commit before the security review, and each changed files that the review's fixes changed too, so each merge kept the fixes: the tests in `tests/test_hardening.py`, `tests/test_data_sources.py` and `tests/spec/test_spec_semantics.py` fail if one is lost.

| Task | Merged as | What it brought |
|---|---|---|
| T05, split of the diagram code | `b2e81b4` | The diagram code as the package `viz/sketch` and the studio page as nine modules, with the same output |
| T12, XMILE and PySD | `93a0934` | `mn.read_xmile`, `m.to_xmile()`, a report of what an import left out or changed, `m.to_pysd()` |
| T50, practice in the browser | `d27d8fd` | The practice notebooks in a JupyterLite site inside the documentation, and a Colab link on each |
| T10, named dimensions | `ea1eaa7` | `mn.Dim`, variables over dimensions in Python and SD-Markdown, results by element, specification 0.2 |

The new code was read with the questions of the security review before it was merged. What that found is fixed on `phase-2`, each fix with a test. None of it is in a published version.

| Task | What was wrong | Now |
|---|---|---|
| T12 | An XMILE file in UTF-16 got a document type past the check that refuses one | The check reads the file as the XML reader does |
| T12 | In `read_xmile`, as in the old Vensim reader, whether a string was a path or text depended on which files exist | One rule for both readers: one line is a path, several lines are text, and `text=` reads text |
| T12 | With `to_pysd()`, PySD wrote a model's descriptions into the Python file that it generates and runs. PySD 3.15 does not escape them, so a description could carry code | PySD gets a copy of the model without descriptions, labels and title |
| T10 | A model with dimensions computed with NumPy's own types where the specification asks for doubles, as models without dimensions did before the review | The code generator for arrays follows SEM-VAL-1 and SEM-VAL-3. Of the 323 test cases for it, 190 failed on the branch as it came |
| T10 | The name of an element could hold a line break, a tab, a backslash or two blanks, so a saved model read back as another model, and Python read `"\x73eoul"` in a subscript as `seoul` | One rule for the name of an element (LANG-DIM-1) in Python, SD-Markdown and JSON. A name is what it is after NFKC, and the writer refuses a name that breaks the rule |
| T10 | `to_xmile()` and `to_pysd()` ended in a `TypeError` for a model with dimensions | A `ModelError` that says how to save the model |

The second round started on 22 December 2026, again with one worker for each task. The maintainer paused it that evening and resumed it an hour later, and the workers went on from the commits they had made for the pause. Two of its tasks are merged and on `phase-2`.

| Task | Merged as | What it brought |
|---|---|---|
| T18, more built-in functions | `3e89b1b` | 19 functions: a conveyor and a queue (`DELAY_CONVEYOR`, `QUEUE_FIFO`), `ACTIVE_INITIAL`, four functions that read a lookup forward, backward, inverted or as an area, `GET_DATA_AT_TIME`, seven random distributions, three vector functions and `ALLOCATE_BY_PRIORITY` |
| T11, modules and macros | `144631a` | `module` blocks with input and output ports, `module NAME from "ID"`, `macro` blocks, `mn.Module`, `Model.module` and `Model.macro`, names with dots such as `retailer.orders`, a module as one box in `m.diagram()`, and the library model `solow_population` |

Reading the two before their merges found three things. Each is fixed in its merge, with a test.

| Task | What was wrong | Now |
|---|---|---|
| T18 | `LOOKUP_AREA` between two equal bounds at infinity gave NaN | 0, as its rule says |
| T18 | The reader of IR documents took any value as the site of a call, which the compiler writes into the code it generates | The site is a whole number from 1, and a document with anything else is refused |
| T11 | The error for an argument that must name a lookup said "the first argument" for any place | It names the place of the argument |

A security review of the T11 merge followed. It found no code execution, no file access and no HTML injection, and it confirmed ten problems, each with a reproduction. They are not fixed yet, and none of it is in a published version. [The task file](https://github.com/voidmain443/moniac/blob/phase-2/docs/blueprint/tasks/T11-modules-macros.md) lists all ten.

| Kind | What the review found |
|---|---|
| Growth without a limit | A module that copies itself doubles with every line: thirteen lines give 8192 elements. The limit of a macro counts one call, so ten calls in a file of 5 KB expand to 512,011 hidden elements and take 625 MB |
| Wrong numbers without an error | A later block of a module made with `from` reads a variable outside the module where the copy brought one of that name, and it replaces a member of the copy without the error "defined twice". A lookup with the name of a built-in function takes the calls of that function in a macro and in a module made from a library model |
| Slow checks | Checking macros and reading the members of a module take time that grows with the square of their number: 39 s for 4000 macros, and 13 s for 20,000 members |
| IR documents | The trees of a macro are used unchecked: an unknown operator runs as `+`, and the end of a flow that is no name is written into saved text as an equation. A module `plant.line1` and a variable `plant__line1` are both accepted |

The rest of the second round is on branches that exist only on the computer where the work runs.

| Task | Branch | State |
|---|---|---|
| T11, the fixes of its review | `voidmain443/t11-modules` | In progress. "Waiting for a decision" below has the decisions for the fixes |
| T10 item 6, dimensions in the importers | `voidmain443/t10-subscripts` | Done on its branch, and under review before the merge. The Vensim and XMILE readers, the XMILE writer and the PySD bridge know dimensions, and 175 of the 283 test models pass there |
| T17, structure catalog | `voidmain443/t17-patterns` | Done on its branch: `moniac.patterns` with 19 structures as modules, and a generated catalog page for each in both languages. Its figures and five glossary entries are being finished before the merge |
| T11 item 5, Vensim's `:MACRO:` | none yet | Starts when T10 item 6 is merged, because both change the Vensim reader |

The [Roadmap](Roadmap) explains the order.

Open in phase 2 besides these tasks:

- The studio draws no chart and no slider for a variable with dimensions, and it draws the variables of a module one by one, without the module's box. Lookups and data variables cannot have dimensions.
- XMILE has no modules and macros: `to_xmile()` refuses such a model and says how to save it. The XMILE reader skips conveyor and queue stocks.
- Non-negative stocks of XMILE are not implemented, so a typical Stella file loads with entries marked "skipped" in its import report.
- The practice notebooks ran in the JupyterLite site with a browser on one computer. Nothing was run in Google Colab, and the `Lite` workflow runs for the first time when it reaches `main`.
- Phase 2 gets a security review of its own before 0.3 is released, as 0.2.0 did.

## Data services and API keys

`mn.data.fred`, `mn.data.ecos` and `mn.data.kosis` each need the user's own API key; all three are free, and moniac ships none (decision 23). The World Bank needs no key. [Get API keys for the data services](https://voidmain443.github.io/moniac/howto/data-keys/) says where each key comes from, how to set it on each system, what each error means and what moniac does with a key.

The FRED function was checked against the format that FRED documents and against the live service's answer to an unknown key. It has not run with a registered key yet: the tests that call FRED and KOSIS run only when `FRED_API_KEY` and `KOSIS_API_KEY` are set.

## Waiting for a decision

1. Whether CI may call FRED and KOSIS every week. It does so when the repository has secrets named `FRED_API_KEY` and `KOSIS_API_KEY`, each with the maintainer's own key (`gh secret set FRED_API_KEY`). Read FRED's terms of use first.
2. Whether the `pypi` environment on GitHub gets a required reviewer. Without one, the push of a `v*` tag publishes at once.
3. The decisions of phase 2 below. Each describes how the code on `phase-2` works now; a "no" means a change before 0.3.

From the merges:

- The name of an element takes letters, marks, numbers, punctuation and symbols, with one blank between words. It refuses characters that do not show, among them the zero-width joiners that some emoji and some Persian words use.
- `to_pysd()` gives PySD no descriptions, labels or title, so the Python file that PySD writes has none.
- `to_xmile()` and `to_pysd()` refuse a model with dimensions until the second round teaches XMILE arrays.
- An auxiliary or a flow takes a dictionary from element to number, as a constant does.
- In SD-Markdown a module comes from the library or from the same document and never from a file path, because nothing builds a path from model text. A program can still name a file (`m.module("labour", "labour.md")`).

T10, named dimensions:

- The public names: `mn.Dim`, `mn.DimensionError`, `Model.dim`, `Model.dims`, `Model.dims_of`, `Model.element_values`, `Model.constant_values`, `Variable.dims`, `Expr.sel`, `isel`, `sum`, `mean`, `min`, `max`, `prod`, `df.sd.get`, and keys such as `"mortality[65+]"` for changing a value in `m.run()`.
- Specification, language and IR are version 0.2.
- SD-Markdown is strict: a variable lists its dimensions. Python takes them from the equation when `dims=` is absent.
- In a model with a `dim` line, a bracket that touches the defined name is read as subscripts, so a unit there needs a blank before it. Models without dimensions read as before.
- An element that is not a name is written in quotes (`"0-14"`); the columns of a result are written without them (`population[seoul,0-14]`).
- A stock with `net=` and a dictionary of expressions as its initial value is refused.
- Random functions draw for every element from one stream, so their numbers differ from those of the same model written out element by element.
- `loops()` reports the loop between the regions of `regional_migration` as undetermined: the link from attractiveness to the share of movers is positive for a region's own element and negative for the other.

T12, XMILE and PySD:

- Non-negative stocks: implement them, or keep reporting them. Stella marks stocks this way by default.
- The import report has three actions (skipped, changed, ignored). `strict=True` fails on "skipped" only, and reading without it gives no warning.
- `INT` and `MOD` follow the XMILE standard where Vensim differs.
- Functions that XMILE lacks are written as `moniac.NAME(...)`, which other tools refuse.
- `PULSE`, `XIDZ`, `ZIDZ`, `LOG(x, base)` and `INTEGER` are written with `IF` and standard functions, so that other tools compute the same.
- A Vensim time setting that an equation computes is an error (it was ignored), and `GAME(x)` reads as `x`.
- The model's name comes from the file name. `read_xmile` is reachable as `mn.read_xmile` and, like `read_vensim`, is not in `__all__`.
- The extra `interop` is not part of `all`, because PySD brings twelve dependencies.

T50, practice in the browser:

- The install cell asks for `moniac[jupyter]>=<major.minor>`, so a notebook fails with a clear message where an old version would be installed without a word. The release steps make the notebooks again after a minor version.
- The Korean font (Nanum Gothic, 2 MB, SIL Open Font License) is in the repository under `lite/fonts/` and goes into the wheel of the Lite site only, not into the wheel on PyPI.
- The buttons open the Notebook interface, and the copies in the Lite site keep their saved outputs.

T18, more built-in functions:

- `DELAY_CONVEYOR(x, transit, init[, capacity])` and `QUEUE_FIFO(x, rate[, init])` return their outflow, as every delay of the library does, and conserve material: what does not fit on the belt or cannot pass waits, and nothing is lost. They are not Vensim's functions of the same names, which belong to its conveyor and queue variables. A conveyor of more than 10 ** 7 steps is an error.
- A random function clips a draw to its bounds, where Vensim draws from the truncated distribution. For an exponential draw with the mean 1 and the bounds 2 and 100, clipping gives the mean 2.14 and truncation 3. A parameter outside its range gives NaN.
- `VECTOR_SORT_ORDER` counts positions from 0, and `VECTOR_RANK` counts ranks from 1.
- `VECTOR_SELECT` takes its action as a number from 0 to 4 written in the call: the sum, the product, the smallest, the largest and the mean of the selected values. Vensim's function has eleven actions, of which 0 to 4 multiply every selected value by its selection and 6 to 10 are moniac's five; the two agree while every selection is 0 or 1. The choice is between keeping moniac's five and taking Vensim's numbering. Keeping them is recommended: the reader of T10 item 6 translates a Vensim file, and the page of differences says so.
- `ALLOCATE_BY_PRIORITY` uses a rectangular priority curve.
- The lookup functions and `GET_DATA_AT_TIME` take the name of a lookup or of a data variable where they read one, and anything else there is an error.

T11, modules and macros:

- A member of a module is named by a path with dots (`retailer.orders`) in the model, in the columns of a result and in the keys that change a value. Only generated code writes the path with two underscores, and a model cannot define two names that become one there.
- The IR stays version 0.2, which is not released, and gains modules and macros.
- A macro is written as a block. Its equations use its parameters, its own elements, built-in functions and other macros, and nothing else of the model. One call expands to at most 1000 copies and 20 levels. A parameter can stand for a lookup or a data variable.
- `module NAME from "ID"` takes a module that the document defines above the line before a library model of that id. A library model that becomes a module loses its settings, its title and its thought experiments, and keeps its labels.
- `m.diagram()` draws a module as one box with its ports, and `expand=` opens it.
- The writer refuses a model in which a nearer element of the same name hides the element that an equation means.
- The decisions for the fixes of the review, which are being built. A module cannot hold a copy of itself. The `from` lines of one document add at most 100,000 elements, and the macro calls of one model at most 100,000 hidden elements. A later block of a module made with `from` knows every member of the copy, and defining one of them again is the error "defined twice". A macro that calls a function whose name is a lookup of the model is an error, and so is a document in which a module made from a library model would find a lookup under the name of a function that the library model calls.

T05, split of the diagram code:

- The layout keeps its methods through two mixins. There are four Python modules and three JavaScript modules more than the task named, helpers that several modules use have public names, and `package.json` is in the wheel so that Node reads the page's files as modules.

## Small follow-ups

- import-linter 2.18 renamed the setting `ignore_imports` to `ignored_imports` and warns about the old name in `pyproject.toml`.
- CI can check the types of `src/moniac/ir` as strictly as `core`, since it has no errors.
- `ci.yml` and the other workflows name their actions by version; `release.yml` names them by commit.
- The weekly conformance workflow runs now that it is on `main`. Check its first run.
- `src/moniac/core/model.py` is longer than the 600 lines the code rules aim for.
- From the review, not done: a `frame-ancestors` rule in the studio's Content-Security-Policy (it needs testing in the notebook front ends), and `MoniacError`s for the malformed files that end in a plain Python error.
- Two faults of the studio from before T05: a double click on a slider does not restore the default value, and `/favicon.ico` answers 404.
- `DecisionGame.widget()` draws an empty axes above its chart.
- matplotlib reads a pair of `$` in a label or a unit as mathematics, and text that is no valid mathematics ends a chart in matplotlib's `ValueError`.
- A `DELAYN` of the order 10 ** 9, very deep brackets and an equation of megabytes end in Python's own errors or in no answer, where a `MoniacError` belongs.
- `ALLOCATE_BY_PRIORITY` needs memory that grows with the square of the number of requesters (129 MB for 2,000), and `DELAY_CONVEYOR` in an ensemble whose runs have belts of different lengths is about 30 times slower than `DELAY_FIXED`.
- The 19 functions of T18 have no method forms (`x.delay_conveyor(...)`), and the prompt of `mn.llm` mentions neither them nor modules and macros.
- `m.links()` takes 72 s for a model of 5000 variables and `m.diagram()` 85 s for one of 2000. Both are older than phase 2.
- A unit with an unbalanced parenthesis is written into saved text that does not read back.

## Questions to settle before 1.0

The specification marks eleven rules as provisional. They describe what moniac does now and will be checked against XMILE: what happens when the length of a run is not a whole number of steps, `MODULO` of negative numbers, how `ROUND` treats halves, random draws at their bounds, delays in `DELAY_FIXED` that are fractional, changing or zero, the transit time of `DELAY_CONVEYOR`, the discount factor of `NPV`, the end of `PULSE_TRAIN`, and time functions under RK4 and adaptive solvers. The [open questions](https://github.com/voidmain443/moniac/blob/main/docs/en/spec/open-questions.md) list the alternatives for each.

## Continuing on another computer

1. Set it up as the [development guide](Development-Guide) describes, switch to `phase-2` and run the tests once.
2. Open the repository in [Claude Code](https://code.claude.com/docs/en/setup). It reads `CLAUDE.md`, which points to the plan, the decisions and the rules.
3. Look at the tables under "In progress". The first four tasks of phase 2 and two tasks of the second round, T18 and T11, are on `phase-2`. The rest of the second round is in progress, and its branches exist only on the computer where it runs until they are merged. If the work was stopped there, ask Claude Code to continue the second round: it sends each worker a message that the work resumes. On another computer, start what is not merged again from `phase-2`, with the specifications under `docs/blueprint/tasks/`: the fixes of the T11 review, T10 item 6, T17 and the import of `:MACRO:`.
