[한국어](비전과-방향)

## The goal

moniac should be the tool a student opens when they first learn system dynamics, and the one they still use when they replicate a paper's model and test it against data. Each group of users needs something different from it:

| For | moniac should offer |
|---|---|
| Learners | A first model within minutes, practice in the browser with nothing installed, thought experiments that show why a system behaves as it does, and one glossary in English and Korean |
| Teachers | Teaching models, practice notebooks, decision games, and an open course whose exercises check the answers |
| Researchers | Models as text that can be versioned, compared and cited; calibration, sensitivity and policy analysis; a specification that fixes what a model means |

## Among the tools for system dynamics

Vensim and Stella are commercial desktop programs built around a graphical editor, and most published models are in their formats. moniac treats them as the previous generation of tools. It imports their models, so that textbook and paper models can move over, and it does not follow their features or numerical habits. moniac's own specification defines what a model means, and an appendix of the specification records where Vensim and Stella differ.

[PySD](https://github.com/SDXorg/pysd) already translates Vensim and XMILE models into Python and runs them well. moniac plans to connect to PySD (task T12) rather than compete with it on translation.

moniac's own ground is modelling in the style of NumPy, economic models with official statistics (FRED, the World Bank, the Bank of Korea's ECOS and KOSIS), thought experiments as the way to learn, and documentation in English and Korean.

## Principles

1. Models are Python. Variables are objects, equations are expressions with operators and NumPy functions, and loops and functions build structure.
2. Models are also documents. SD-Markdown is an equal way to write the same model, as a Markdown file that reads like a paper and shows clean differences in git.
3. The specification decides. What a model means is written down as numbered rules, and a test checks each rule. Where the code and a rule disagree, the code is wrong.
4. Every model takes one path. Python, SD-Markdown, Vensim files and drafts from a language model become the same intermediate representation (IR), so checking and code generation exist once.
5. The PyData stack, with few requirements. NumPy stays the reference engine and pandas tables are the default result. polars, xarray and a future JAX engine are optional. Only NumPy, pandas, SciPy, matplotlib and PyYAML are required.
6. Thought experiments at the centre. Model files carry their own questions and experiments, and the practice notebooks are built around them.
7. A core for common ground, extensions for fields. Economics, classic teaching models and system archetypes belong in moniac. Research models of other fields go into extension packages that register themselves through entry points.
8. Two languages. Everything a user reads exists in English and Korean, and English is the primary edition.
9. A model from someone else is untrusted input. Equations pass a whitelist, and the text of a model is never run as Python.

## Becoming a standard

A standard tool has to be easy to start with, ready to teach from, and precise enough for other tools to refer to. The table compares version 0.3.0 with the direction of each area; the numbers are tasks on the [roadmap](Roadmap).

| Area | In 0.3.0 | Direction |
|---|---|---|
| First steps | Installation with pip or uv, a getting-started page, three practice notebooks that also run in the browser, each with a Colab link | Practice guides 4–8 |
| Teaching | How-to guides, decision games for a class, a glossary of 146 terms | An open course with exercises that check the answers and solutions for teachers (T53), classic teaching models (T54), system archetypes (T19) |
| Model language | Variables, equations and functions with memory, named dimensions, modules and macros, in Python and SD-Markdown; a catalog of nineteen standard structures | Dimensions for lookups and data variables, subranges and mappings between dimensions |
| Analysis | Feedback loops, equilibria, sensitivity, calibration, policy optimisation, extreme-condition tests | Loop dominance (T25), one validation report (T19), calibration with gradients and Bayesian methods on JAX (T29) |
| Economics | Models such as Solow, Goodwin, Keen and Godley-Lavoie, with data from four statistical services | Business cycles and growth (T20), stock-flow consistent models (T21), finance (T22), Korean population, pensions and household debt (T23) |
| Exchange | Vensim `.mdl` import with subscripts and macros, XMILE in both directions, a bridge to PySD | Conveyor and queue stocks and arrayed graphical functions of XMILE |
| Specification | Version 0.2 with 202 rules, and a conformance suite | Version 1.0, which other tools can implement |
| Other fields | Models in one's own files | Extension packages that register models, structures and functions (T28) |
| Recognition | PyPI and the documentation site | conda-forge, a pyOpenSci review and a JOSS paper (T40), talks at system dynamics and SciPy conferences, pilot classes |

Dimensions, modules and practice in the browser came before the JAX engine: courses and textbooks need them, and speed is not the bottleneck today.

## What 1.0 means

Version 1.0 is planned for the end of 2027. It is ready when:

- the public API is stable: from 1.0 on, a change warns for one minor version and takes effect in the next major version;
- specification 1.0 has settled the provisional rules of version 0.1 against XMILE;
- named dimensions, modules and a catalog of standard structures cover what system dynamics textbooks use;
- moniac installs from conda-forge as well as PyPI;
- it has passed a pyOpenSci review, and a paper in the *Journal of Open Source Software* describes it;
- students can practise in the browser and follow an open course.

## Limits

- moniac does not copy Vensim feature by feature. `.mdl` files can only be imported, and XMILE is the format for exchange.
- The core stays in Python. Running a model with 35 variables 1,000 times takes 46 ms, so speed is not the bottleneck today. An optional JAX engine will serve large models with dimensions and Bayesian calibration.
- No new required dependencies.
- The package does not collect research models from every field. People in a field maintain its models better in an extension package.
