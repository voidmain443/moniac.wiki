[한국어](결정-기록)

Design decisions so far. The Korean design document keeps them with more context in [section 10](https://github.com/voidmain443/moniac/blob/main/docs/blueprint/design-1.0.ko.md).

## Direction, 16 December 2026

| # | Decision | Reason or effect |
|---|---|---|
| 1 | NumPy stays the reference engine and JAX becomes an optional one. No core in Rust | Speed is not the bottleneck, and a Python core stays open to researchers who know only Python |
| 2 | xarray is optional | Inside moniac, dimensions are NumPy axes with names |
| 3 | pandas is the default result; `mn.options` switches to polars | Any tool that reads pandas can use the results directly |
| 4 | SD-Markdown is a modelling language equal to the Python API, with brackets for dimensions | Models are read and shared as documents |
| 5 | Economics, classic teaching models and system archetypes in the core; research models of other fields in extension packages | Each field can look after its own models |
| 6 | `seed` becomes `rng` before 1.0 | [SPEC 7](https://scientific-python.org/specs/spec-0007/) of Scientific Python |
| 7 | `.mdl` is import only, XMILE is the exchange format, and moniac's specification defines what a model means | Vensim is treated as the previous generation of tools |
| 8 | Documentation under CC BY 4.0; code and notebooks under MIT | With attribution, courses and papers can reuse the documentation |
| 9 | Narwhals does not become a required dependency | Tables of other libraries are converted with their own `to_pandas()` |

## End of phase 1, 17 December 2026

| # | Decision | Reason or effect |
|---|---|---|
| 10 | The standard Korean terms are 정상 상태, 타임스텝, 고유값 and 초기값; Korean messages use 합니다체 | One term for one concept across messages, docs and charts |
| 11 | A result's `model` is the model of its run; for a calibration, the copy with the fitted values | As in 0.1.0 |
| 12 | The polars option applies to the results your code receives; tables inside result objects stay pandas. `seed=None` gives fresh random numbers | Code inside moniac always gets pandas |
| 13 | Infinity is written `INF` in model files; NaN constants are refused | As in XMILE |
| 14 | `dt_test` refuses adaptive solvers, and `TableLike` stays in `moniac.core.frames` | An adaptive solver chooses its own steps, so a test that makes `dt` smaller does not fit it |
| 15 | The provisional rules of specification 0.1 stay in 0.2 and are settled against XMILE before 1.0 | The open questions in the specification list the alternatives |
| 16 | The grammar in the specification is the reference, and the parser follows it | Where the two differed, the parser was fixed |
| 17 | 0.2.0 follows the second round of fixes, and phase 2 follows 0.2.0 | Phase 2 starts from a released version |
| 18 | A syntax error is reported when the model is read, with its line in `EquationError.line` | Before, it appeared at the first run |
| 19 | `INF` is a reserved name. Lookup points, data and settings take numbers only, with `1e309` for infinity | A variable called INF needs another name |
| 20 | The parser refuses notation outside the grammar, such as hexadecimal numbers. The Vensim reader still drops the reference points that Vensim's graph editor keeps in a lookup's range | Files from Vensim read as before |
| 21 | Logarithms, `EXP`, powers and trigonometric functions may differ in the last digits from one platform to another | Each platform has its own math library |
| 22 | ruff's preview rule PLW1514 stops code that opens a file without naming its encoding | Such code breaks on Windows |
| 23 | A key for a data service belongs to each user, and moniac ships none. `mn.data.fred` reads FRED's API with the user's key, as ECOS and KOSIS work | FRED identifies every request by a key and asks that each user of a program has their own. The download address that was read without a key turned programs away on some days |
| 24 | The release of 0.2.0 is on hold, and phase 2 starts before it. 0.2.0 stays on the branch `phase-1`; phase 2 is collected on `phase-2` | The maintainer's choice on 22 December 2026. It replaces the order of decision 17 |
| 25 | Before 0.2.0 goes out, the whole package gets a security review and a check of how equations compute. 0.2.0 was released with the fixes on 22 December 2026, which ends the hold of decision 24. The branches of phase 2 are merged after the release and become 0.3 | The maintainer asked that what goes to PyPI is moniac's own code, working, and that each person connects outside services with their own key. What the review found is in 0.1.0 as well, so 0.1.0 users should upgrade |
| 26 | Phase 2 is released as version 0.3.0 on 23 December 2026, with the follow-up of T12 in it: non-negative stocks, modules and macros of XMILE. Before the release the work fixes what gives wrong numbers and what a security review finds, and the speed of large models is left for later | The maintainer's choice on 23 December 2026: wrong numbers come first, and the way to a release stays short. What was left is under "Small follow-ups" in the task overview |
