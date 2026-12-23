moniac is a Python library for system dynamics. A model is Python code, or a Markdown document that says the same thing; it runs as a NumPy ensemble and returns pandas or polars tables. The goal is the standard library for people who learn, teach and research system dynamics, with economics as the flagship field.

This wiki is about the project itself: where it is going, how it is built, and how to work on it and release it. To learn or use moniac, start with the [documentation](https://voidmain443.github.io/moniac/).

한국어 안내는 [홈](홈)에 있다.

## Where the project stands

As of 23 December 2026:

| State | Version |
|---|---|
| Published | [0.3.0](https://pypi.org/project/moniac/0.3.0/), on 23 December 2026: named dimensions, modules and macros, the structure catalog, more built-in functions, XMILE, the studio for dimensions and modules, practice in the browser. It carries the fixes of the security review of phase 2, so 0.2.0 users should upgrade |
| Before that | [0.2.0](https://pypi.org/project/moniac/0.2.0/), on 22 December 2026, and [0.1.0](https://pypi.org/project/moniac/0.1.0/), on 15 December 2026 |
| Next | 0.4, phase 3 of the [roadmap](Roadmap): loop dominance, a validation report, system archetypes, extension packages, an open course and more models. It has not started |

[Status and next steps](Status-and-Next-Steps) has the details.

## Pages

| Page | What it covers |
|---|---|
| [Vision and direction](Vision-and-Direction) | The goal, the principles behind the design, and what 1.0 means |
| [Roadmap](Roadmap) | The phases up to 1.0, and phase 2 task by task |
| [Architecture](Architecture) | The path of a model from text to results, and the package layers |
| [Decisions](Decisions) | The design decisions so far, with their reasons |
| [Development guide](Development-Guide) | Setting up a computer, the checks, CI, generated files and writing rules |
| [Releasing](Releasing) | How to release a version, and how the releases of 0.2.0 and 0.3.0 went |
| [Status and next steps](Status-and-Next-Steps) | What is done, what is in progress, what waits for a decision, and where to start |
