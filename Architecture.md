[한국어](구조)

## From a model to results

```mermaid
flowchart LR
  P[Python API] --> M[Model]
  S[SD-Markdown] --> M
  V[Vensim .mdl] --> M
  M --> IR[Model IR]
  IR --> C[Compiler passes]
  C --> E[NumPy engine]
  E --> R[Results]
  IR --> A[Analysis and experiments]
  R --> A
```

1. Python code, SD-Markdown and Vensim files all build a `Model`, which keeps its equations as text. A draft from a language model arrives as SD-Markdown.
2. `core/lowering.py` checks each equation against a whitelist and turns it into an expression tree. The result is the model IR: elements, units and settings, which can be saved as JSON, compared with `mn.diff` and read back.
3. `core/passes.py` resolves every name and suggests close matches for typos. Functions with memory, such as `SMOOTH` and `DELAY3`, become hidden stocks. The passes then put the equations in order and report algebraic loops.
4. `core/compiler.py` writes one Python function for the whole model, which NumPy evaluates for all runs at once. `m.source()` shows this code and `m.explain()` shows the plan behind it.
5. `core/integrator.py` steps the model with Euler, RK2, RK4 or one of SciPy's adaptive solvers. A single run comes back as a pandas DataFrame with a `.sd` accessor, and many runs as an `Ensemble`. Both convert to polars and xarray.

The [specification](https://github.com/voidmain443/moniac/blob/phase-1/docs/en/spec/index.md) defines each of these steps.

## Layers

A module imports only from its own layer and the layers below it.

| Layer | Packages | Contents |
|---|---|---|
| 1 | `cli`, `jupyter`, `llm` | The `moniac` command, notebook magics, drafting models with Claude |
| 2 | `viz` | Charts, diagrams, the studio |
| 3 | `dsl`, `io`, `data`, `library` | SD-Markdown, Vensim import, data connectors, the model library |
| 4 | `analysis`, `experiment` | Loops, equilibria, calibration, sensitivity; thought experiments and games |
| 5 | `core` | Model, compiler, integrators, results |
| 6 | `ir`, `terms` | The model IR and the glossary |
| 7 | `errors`, `i18n`, `_version` | Shared by every layer |

An object of an inner layer sometimes offers a method that belongs to an outer one, such as `m.diagram()`, which draws with `viz`. Such methods sit in the package's `_facade.py` and only pass the call on. import-linter checks the layers in CI.

## Where to look

| To change | Look in |
|---|---|
| How a model is written in Python | `core/model.py`, `core/elements.py`, `core/symbolic.py` |
| SD-Markdown | `dsl/parser.py`, `dsl/writer.py`, and the grammar `docs/en/spec/sd-markdown.lark` |
| What a built-in function computes | Its rule in the specification, `core/functions.py`, `core/stateful.py` |
| Results and tables | `core/results.py`, `core/frames.py`, `core/options.py` |
| Analyses | `analysis/` |
| Thought experiments, step-by-step runs, games | `experiment/` |
| Vensim import | `io/vensim.py` and the conformance suite |
| Charts, diagrams and the studio | `viz/` |
| Data sources | `data/sources.py` |
| Library models | `library/models/`, one Markdown file per model |
| Messages and terms | `i18n.py`, `glossary.yaml` |

## How quality is kept

| What | How it is checked |
|---|---|
| The meaning of a model | 134 numbered rules in the specification, each with at least one test |
| Other tools' models | The SDXorg test models, compared with their reference output every week |
| Package boundaries and types | import-linter and pyright in CI |
| Documentation | Python examples in the README and the docs run as tests, generated pages are compared with the code, links are checked |
| Both languages | The same pages exist in `docs/en` and `docs/ko`, and a test scans Korean text for terms to avoid |
| Coverage | At least 83% of the code and 50% of every module |
