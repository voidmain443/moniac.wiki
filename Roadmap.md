[한국어](로드맵)

The dates are targets and move with the number of contributors. The [roadmap in the documentation](https://voidmain443.github.io/moniac/roadmap/) also lists the models planned for the library.

| Phase | Version | Contents | State |
|---|---|---|---|
| 0 | 0.1.0 | Public repository, CI, PyPI release, documentation site | Released on 15 December 2026 |
| 1 | 0.2.0 | Model IR and `m.explain()`, tests for every built-in function, conformance suite, specification 0.1, polars and xarray results, `rng` arguments, method forms, glossary | Released on 22 December 2026 |
| 2 | 0.3, mid 2027 | Named dimensions, modules and macros, structure catalog, more built-in functions, XMILE, practice in the browser | Every task merged by 23 December 2026. A security review of the whole ran that day, and its fixes are merged. The open items of the status page and the release remain |
| 3 | 0.4, late 2027 | Loop dominance, validation report, system archetypes, extension packages, experimental JAX engine, open course, teaching models, more economic models and data sources | Planned |
| 4 | 1.0, end of 2027 | Stable API, specification 1.0, conda-forge, pyOpenSci review, JOSS paper | Planned |

Multiplayer games, oTree export, more LLM features and practice guides 4–8 follow phase 2 on a separate track.

## Phase 2

Named dimensions come first. Modules build on them, the structure catalog builds on modules, and the array functions need dimensions too. They also matter most for importing models: before the readers knew dimensions, 102 of the 143 test models that the conformance suite could not run used subscripts or arrays. Now 85 are left.

```mermaid
flowchart LR
  T10["T10<br/>named dimensions"] --> T11["T11<br/>modules and macros"]
  T11 --> T17["T17<br/>structure catalog"]
  T10 --> T18["T18<br/>more built-in functions"]
  T12["T12<br/>XMILE and PySD"]
  T50["T50<br/>practice in the browser"]
  T05["T05<br/>split the diagram code"]
```

T12, T50 and T05 depend only on finished work, so they ran beside T10. These four started on 22 December 2026 and were merged that day, after the release of 0.2.0. T11, T18, T17 and the rest of T10, which is dimensions in the Vensim and XMILE readers, followed. These later four were merged by 23 December 2026, T11 and T10 with the fixes of their security reviews.

A second follow-up of T10, for what a second review of the readers found, was merged on 23 December 2026 as well. The last piece followed that day: the import of Vensim macros in T11, with the fixes of its review. What remains before 0.3 is listed under "Open in phase 2" on the [status page](Status-and-Next-Steps): four limits of the merged work. The security review of phase 2 as a whole ran on 23 December 2026, and its fixes were merged that day. When the release comes is the maintainer's decision.

| Task | What it adds |
|---|---|
| T10 | Named dimensions such as `mn.Dim("region", [...])`: one definition for a family of variables, axes matched by name as in xarray, brackets in SD-Markdown |
| T11 | `mn.Module` with inputs and outputs, so that one structure can be added several times without name clashes; macros with their own stocks |
| T12 | XMILE import and export, a report of what an import skipped, a bridge to PySD |
| T17 | `moniac.patterns`: growth, adjustment, delays, aging chains, stock management, diffusion and other recurring structures, each with an explanation, a thought experiment and a test against a known result |
| T18 | Conveyor and queue delays, allocation by priority, inverse lookups, more random distributions, array functions |
| T50 | The practice notebooks in JupyterLite on the documentation site, and a Colab link on each of them |
| T05 | The diagram and studio code in small modules, with the same output |

T10, T11, T17 and T18 are large tasks; the other three are medium.

Phase 2 is done when the four stages of the beer game are four copies of one module and a student can run practice 1 in the browser.

## Phases 3 and 4

Phase 3 turns moniac from a modelling tool into one that explains and checks models. Loop dominance shows which feedback loop drives the behaviour at each moment, and `m.validate()` gathers the unit, extreme-condition, time-step and fit tests in one report. Entry points and `moniac.testing` let other packages add models, structures, functions and engines. An open course and teaching models from several fields go beside them, and an experimental JAX engine must give the same results as NumPy.

Phase 4 makes the API stable, completes specification 1.0 and publishes version 1.0. [Vision and direction](Vision-and-Direction) lists what it needs.

Every task has a specification with its scope, files, acceptance criteria and checks in [`docs/blueprint/tasks`](https://github.com/voidmain443/moniac/tree/phase-2/docs/blueprint/tasks). The [1.0 design](https://github.com/voidmain443/moniac/blob/phase-2/docs/blueprint/design-1.0.ko.md), in Korean, explains the reasons behind the phases.
