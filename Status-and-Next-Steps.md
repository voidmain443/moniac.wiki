[한국어](현재-상태와-다음-작업)

The state on 23 December 2026. Change this page whenever the state changes.

## Where things are

| Place | Contents |
|---|---|
| PyPI | 0.2.0, published on 22 December 2026 |
| `main` | 0.2.0 |
| `phase-1` | 0.2.0 as it was released. The branch has done its work |
| `phase-2` | The working branch: 0.2.0 and every task of phase 2, which are the first four, the four of its second round and the import of Vensim's macros. The fixes of their reviews, of the second review of the importers and of the review of the macro reader are in it. The last merge was on 23 December 2026 |
| Documentation site | The contents of `main`: 0.2.0 |

The last full check before the release passed: 1866 tests, every rule of the specification, the practice notebooks, the lowest supported versions and both documentation sites. The conformance check gave the same result as before for all 173 test models, 47 of them passing. CI passed all 14 jobs on the released commit: the tests on Linux, macOS and Windows, the calls to the data services and the check of outside links.

The working branch passed the same checks after the merges: 2536 tests, the 155 rules of specification 0.2, the types, the package layers and both documentation sites. The six practice notebooks ran in the JupyterLite site of the documentation, in a browser. The conformance check covers XMILE files as well since T12: of 283 test models 123 pass, 12 differ and 143 use what moniac does not read yet, mostly subscripts. CI passed all 14 jobs on `phase-2` at commit `25d0513`: the tests on Linux, macOS and Windows, the lowest supported versions, the notebooks, the calls to the data services and the links.

After the merges of the second round the checks passed again: 3251 tests and the 192 rules of specification 0.2, of which 11 are provisional, under Python 3.11, 3.12, 3.13 and 3.14. In the conformance check 125 of the 283 test models pass, 13 differ and 140 use what moniac does not read yet. CI passed all 14 jobs on `phase-2` at commit `5aaec7a`, which holds the three merges and the fixes of the T11 review. The run at `e294028` had failed on its two Python 3.11 jobs, for the diagram that the table below names.

After the merges of 23 December 2026 the checks passed once more: 3798 tests and the 198 rules of specification 0.2, of which 11 are provisional, under Python 3.11, 3.12, 3.13 and 3.14 and with the lowest supported versions. In the conformance check 175 of the 283 test models pass, 15 differ and 85 use what moniac does not read yet. CI passed all 14 jobs on `phase-2` at commit `ee92b1c`.

The second follow-up of T10 was merged later that day, and the checks passed again under the same versions: 3881 tests, and 369 tests that name the 198 rules. The conformance check gave the same numbers. CI passed all 14 jobs on `phase-2` at commit `3740ea8`.

The import of Vensim's macros was merged after that, as the last task of the round, and the checks passed again under the same versions: 4071 tests, and 371 tests that name the 198 rules. In the conformance check 181 of the 283 test models pass, 15 differ and 79 use what moniac does not read yet. CI passed all 14 jobs on `phase-2` at commit `6902fba`.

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

The second round started on 22 December 2026, again with one worker for each task. The maintainer paused it that evening and resumed it an hour later, and the workers went on from the commits they had made for the pause. Its tasks are all merged and on `phase-2`. T18, T11 and T17 came first.

| Task | Merged as | What it brought |
|---|---|---|
| T18, more built-in functions | `3e89b1b` | 19 functions: a conveyor and a queue (`DELAY_CONVEYOR`, `QUEUE_FIFO`), `ACTIVE_INITIAL`, four functions that read a lookup forward, backward, inverted or as an area, `GET_DATA_AT_TIME`, seven random distributions, three vector functions and `ALLOCATE_BY_PRIORITY` |
| T11, modules and macros | `144631a` | `module` blocks with input and output ports, `module NAME from "ID"`, `macro` blocks, `mn.Module`, `Model.module` and `Model.macro`, names with dots such as `retailer.orders`, a module as one box in `m.diagram()`, and the library model `solow_population` |
| T17, structure catalog | `e294028` | `moniac.patterns` with 19 structures as modules, from exponential growth and the delays to stock management, Bass diffusion, SIR and debt dynamics, and a catalog with a generated page for each in both languages: both diagrams, the behaviour, the equations, a thought experiment and the sources |

Reading each of them before its merge found what follows. Each is fixed in its merge, with a test.

| Task | What was wrong | Now |
|---|---|---|
| T18 | `LOOKUP_AREA` between two equal bounds at infinity gave NaN | 0, as its rule says |
| T18 | The reader of IR documents took any value as the site of a call, which the compiler writes into the code it generates | The site is a whole number from 1, and a document with anything else is refused |
| T11 | The error for an argument that must name a lookup said "the first argument" for any place | It names the place of the argument |
| T17 | The causal loop diagram on the catalog page of `stock_management` drew all four stages of the beer game, too large to read | The diagram of a page shows the module of the page and what stands around it |
| T17 | With Korean as the language, a causal loop diagram of a model showed English names where the stock-and-flow diagram shows Korean labels. This is older than T17 | A causal loop diagram of a model shows labels in the language of the diagram |
| T17 | One loop marker in one diagram of the catalog stood in another place under Python 3.11 than under Python 3.12 and later, whose built-in `sum` rounds floats in another way. CI failed on its two Python 3.11 jobs | The layout sums with `math.fsum` (`caa163b`), and a diagram is the same under every supported Python |

A security review of the T11 merge followed. It found no code execution, no file access and no HTML injection, and it confirmed ten problems, each with a reproduction. All ten are fixed on `phase-2` (`5aaec7a`), each with a rule and tests, and none of it was in a published version. [The task file](https://github.com/voidmain443/moniac/blob/phase-2/docs/blueprint/tasks/T11-modules-macros.md) lists all ten and what happens now.

| Kind | What the review found | Now |
|---|---|---|
| Growth without a limit | A module that copies itself doubles with every line: thirteen lines give 8192 elements. The limit of a macro counts one call, so ten calls in a file of 5 KB expand to 512,011 hidden elements and take 625 MB | A module cannot hold a copy of itself. The `from` lines of one document add at most 100,000 elements and modules, and the macro calls of one model copy at most 100,000 elements. Each is an error that names the line, before the memory is taken |
| Wrong numbers without an error | A later block of a module made with `from` reads a variable outside the module where the copy brought one of that name, and it replaces a member of the copy without the error "defined twice". A lookup with the name of a built-in function takes the calls of that function in a macro and in a module made from a library model | A later block knows every member that the copy brought, and defining one of them again is the error "defined twice". A lookup under the name of a function that a macro or a library module calls is an error |
| Slow checks | Checking macros and reading the members of a module take time that grows with the square of their number: 39 s for 4000 macros, and 13 s for 20,000 members | 0.03 s for 2000 macros and 0.8 s for 20,000 members |
| IR documents | The trees of a macro are used unchecked: an unknown operator runs as `+`, and the end of a flow that is no name is written into saved text as an equation. A module `plant.line1` and a variable `plant__line1` are both accepted | An IR document is checked when it is read: operators, comparisons, points and every name. Whatever it holds, the error is `ModelError`, and the two names together are refused |

Probing the merged fixes found more growth without a limit. The merge closed what follows, with a rule and tests.

| What was wrong | Now |
|---|---|
| The limit of copies counted elements only. Two modules that hold nothing but modules, each given a copy of the other in turn, made 2,692,538 modules from 60 lines, and four more pairs of lines took 18 GB | The limit counts modules too |
| The path of a module stands in the path of everything inside it and in every name that an equation there writes. A module with a name of 10,000 characters took 318 MB for 10,000 members, and 122 s and 407 MB for one equation of 8000 names, from a document of 58 KB | The path of a module has at most 200 characters, and modules nest at most 20 deep, in a document, in a program and in an IR document |
| A copy writes the name of every element again: ten levels of two copies of an element with a name of 10,000 characters took 90 MB to read, from a document of 10.6 KB | The paths of what the `from` lines of a document add have at most 5,000,000 characters in all |
| The fixes were tested under Python 3.14 only. Under Python 3.11 and 3.12 a long sum still ended in Python's `RecursionError` | `EquationError` under every supported Python |

What was still open then is closed. A follow-up on the branch of T11 made the limits count what comes with a copy, and it was merged on 23 December 2026 (`7e43f74`).

| What was wrong | Now |
|---|---|
| The limits counted elements, modules and the characters of paths, and not the equations that a copy brings. Ten levels of two copies of a module with one equation of 2000 terms made 4094 elements from a document of 12.6 KB: 556 s to read, 541 s to compile and 999 MB | The `from` lines of a document bring equations of at most 300,000 nodes, counted before a copy is made, and that document is an error after 0.05 s |
| A copy read the text of every equation through the whitelist again | An element remembers the checked tree of its equation, and a copy gives that tree other names. Five levels of the document above take 0.6 s to read and 0.4 s to compile, where they took 12.6 s and 12.3 s |
| One call of a macro copies the equations of the macro and the names of its elements: 4000 copies of an element with a name of 10,000 characters took 94 MB from a document of 21 KB | The macro calls of a model copy equations of at most 300,000 nodes and names of at most 5,000,000 characters |
| Probing the follow-up found counts that fell short of what the copies hold. A module that a copy brought counted as empty when a later line copied it, a name counted as the line spells it and not with its path, and subscripts, units and descriptions did not count. Seven levels of two such copies took 10.7 s to read from 12.5 KB, each level twice the one before | A test sets each of the three limits to what the copies of nine documents hold, counted from the model node by node, and one less is an error |

A security review of T10 item 6 followed on its branch, before the merge. It found no code execution and no access to files or to the network, and it confirmed ten groups of problems, each with a reproduction: six in the new code, and four that were there before and that a hostile file reaches. A follow-up fixed all ten on the branch, and item 6 was merged with the fixes on 23 December 2026 (`b90afca`). Some of the older ones are in version 0.2.0: see "Waiting for a decision".

| Kind | What the review found | Now |
|---|---|---|
| A saved model that reads back as another model | A title or a name of 72 letters or more that ends in ` ---` is folded onto a line of its own when the model is saved as Markdown, and the reader ends the front matter there. The settings of the run fall back to their defaults, and a title can add definitions to the model. Version 0.2.0 has this fault | The writer keeps every value of the front matter on the line of its key, and the front matter ends only at a line that is `---` or `...` with nothing before it |
| A check that a file passes | An XMILE file in UTF-32 gets a document type past the check that refuses one, and its entities are expanded: 400 KB become 6,000,000 letters. Nothing is fetched from outside | The reader decodes UTF-8, UTF-16 and UTF-32 itself, checks the decoded text and gives the parser that text. The tree builder refuses a document type too |
| Wrong numbers without a report | A subscript in quotes that holds a parenthesis reads another element. The attributes `moniac:part` and `moniac:eqn` replace what the elements of the file say. An element named `Time` or `PI` replaces that name in every equation. A name in quotes such as `"x-y"` replaces `x-y` in plain text, and a lookup named `ABS` takes the calls of the function | A subscript is a code of the reader's own table or an error. A part from `moniac:part` is taken only when the `<eqn>` of each element says the same. A reserved name keeps its meaning, a name in quotes is replaced only where it is written in quotes, and only a lookup is renamed away from the name of a function. Each such case is an entry of the import report |
| Growth without a limit | Files of a few hundred bytes take seconds and hundreds of megabytes, because the limits of the guide are asked of one thing at a time: two ranges of 50,000 elements take 15 s, and a sum over four dimensions of 60 elements builds 12,960,000 numbers at the run | A file has one budget, asked before a list is built: 100,000 elements in a dimension, 200,000 in all dimensions, 100,000 parts of a variable, and 2,000,000 terms and numbers written out. An equation computes at most 10,000,000 numbers at a time (SEM-DIM-7), and a run saves at most 100,000,000 values (SEM-RUN-5) |
| Errors that are not moniac's | `RecursionError`, `ValueError`, `SyntaxError` and `OverflowError` from nested ranges, nested parentheses, numbers of thousands of digits and settings such as a save step of infinity | Ranges nest at most 100 deep. An equation of a file is nested at most 80 levels and joins at most 250 terms in a row. A file past these is a `ParseError` that names the range or the variable. A time setting that a run cannot count with is a `SimulationError` that names the setting, before the first step (SEM-TIME-7) |
| Slow reading | Six places take time that grows with the square of the file, and three more in the code of dimensions: a dimension of 40,000 elements takes 13.6 s to read | The nine passes take time in proportion to the file |

Probing the merges of 23 December 2026 found four more things. Each is fixed on `phase-2`, with a rule or a test.

| What was wrong | Now |
|---|---|
| The order of `SMOOTHN` and `DELAYN` had no limit, and every stage is a hidden stock: a document of 53 bytes with an order of 40,000 took 2.8 s and 75 MB to compile. An order of infinity ended in Python's `OverflowError`. Version 0.2.0 has both faults | The stateful functions of one model add at most 100,000 hidden elements in all (FN-STATE-2, `2a4c977`) |
| Nothing counted the values that the variables of a model hold. A constant of 32^5 values whose parts are numbers, in a document of 2.2 KB, took 13.7 s and 1.4 GB to read, and twenty auxiliaries of 64,000 values took 330 MB for a run of two steps | The variables with dimensions of one model hold at most 2,000,000 values in all (SEM-DIM-8, `57ed0b5`). A model at the limit reads and compiles in 0.3 s and runs two steps in about a second with 770 MB |
| The dimensions of one variable had no limit. A variable over 70 dimensions of one element holds one value, so no limit on sizes saw it, and NumPy has no array of more than 64 dimensions: reading and running ended in NumPy's `ValueError`. 4400 dimensions of ten elements ended in Python's own, for a number too long to print | A variable has at most 16 dimensions, and an expression brings at most 16 together (SEM-DIM-9, `768769e`). The public test models use at most four |
| The time bounds of the hardening tests were set on a laptop, and a machine of CI under coverage is about five times slower: one run of CI failed on a bound | Each run measures the speed of the machine, and the bounds follow it (`06923cd`) |

A second review read the fixes of T10 item 6 after the merge (`de89efc..54caae9`) and probed them. It found no code execution, no access to files or to the network and nothing that got a document type or an entity through. It found no regression either: the conformance numbers are the same, and so are 291 files read with the code before the fixes and after.

It confirmed 25 findings, each with a reproduction, most of them on lines older than the fixes. Seven are in version 0.2.0 too: see "Waiting for a decision". Two were faults of the engine and are fixed by the limit SEM-DIM-8 above. One, the memory that the saved values of a run take, stands as it is until its limit is decided. The other 22 are fixed: the second follow-up on the branch of T10 was merged on 23 December 2026 (`81b9511`), with the fixes of five more findings that came up while it was built. [The task file](https://github.com/voidmain443/moniac/blob/phase-2/docs/blueprint/tasks/T10-subscripts.md) lists all 25.

| Kind | What the review found |
|---|---|
| A model that changes without a word | `to_markdown()` leaves out a flow that a stock names from its side (`inflows`, `outflows`). The XMILE reader makes such stocks for a flow of several stocks, so a file that is read and saved reads back with stocks that do not change. A chain of comparisons such as `3 > 2 > 1` is 1 from the Vensim reader and 0 from the XMILE reader. Digits other than 0 to 9 are read as numbers. A variable given for a subrange is saved as text that does not read back |
| Small files that cost much | A form that writes its argument twice doubles with each level of nesting: XMILE `DELAY` 17 levels deep, in 422 bytes, takes 386 MB, and `to_xmile()` writes 108,000,000 characters for a file of 221 bytes. YAML aliases in the front matter are written out in full, so 417 bytes become a JSON form of 92,000,000 characters |
| Errors that are not moniac's | `RecursionError` for a file under the limit of nesting, and for a file at the limits when the caller is deep. Errors of YAML and of `float()` from the front matter. IR documents and `to_xmile()` that end in `KeyError`, `IndexError` and `OverflowError` |
| Slow reading | Six more places take time that grows with the square of the file: 16,000 ranges that share their first element take 14.3 s |
| XML | A wrong name of the encoding goes unnoticed in four spellings. No effect was found, since moniac decodes the bytes itself |

After the follow-up a model saved as SD-Markdown reads back as the same model, or the save is refused with a `ModelError` that says to save the IR's JSON. What a reader writes a second time and what `to_xmile()` repeats are counted before they are written. The errors of the table are errors of moniac's, and a file at the limits reads and runs from a caller 150 frames deep. The six slow passes take time that grows with the size of the file, and a name of the encoding that does not fit the bytes is a `ParseError`.

Reading the merged code found one more slow place, fixed on `phase-2` (`9b2e2b8`): a definition without exceptions made a set of every range on its left side, 2 ms for a range of 100,000 elements on every line of a file.

The last task of the second round was the import of Vensim's macros, item 5 of T11. It was merged on 23 December 2026 (`abb4662`) with the fixes of its review, and the six macro models of the test suite pass.

`mn.read_vensim` reads the `:MACRO:` blocks of a file and the calls of them: a macro of the file is a macro of the model, every call has its own copy of the macro's stocks, and every output after the colon is computed by a macro of its own. What moniac's macros cannot hold, such as a macro with subscripts of its own, is left out with an entry in the import report.

An independent review read the first build before the merge. It found no code, file path or pattern made from the text of a file. 24 models with macros computed the same numbers as the same models written without macros, the six public macro models equal Vensim's reference output, and every limit holds at its number. It confirmed 17 findings, each with a reproduction. Five of them were older than the macro reader, in whole or in part.

| Kind | What the review found |
|---|---|
| Wrong numbers | A macro named `GAME` is never called: `y = GAME(1)` is 1. Inside a macro, a table or an input with the name of another macro changes what a call means without a word, and one call with an output can mean both. `:EXCEPT:` after an output of a call is dropped, so the output is computed for every element. Older: `#` in an equation of a Vensim file starts a comment, so `y = 5 # + Time` is 5 |
| Errors that are not moniac's | A lookup range that holds one quote lets a file write the form in which the reader holds the call of an output: `IndexError`, `ValueError`, or a call that the file does not have. An input whose identifier is that of another macro ends in `KeyError` |
| Small files that cost much | Older: the check of macros hashes a whole macro for every call of it, so a file of 111 KB takes 3.3 s to read and twice the file four times as long, and at the limits of SEM-MACRO-3 a file of 2.4 KB takes 2 s and 490 MB at its first run. New: descriptions and units are written once for each output and are in no count, so a file of 22 KB saves as 4.2 MB of Markdown, and six patterns keep memory for each repetition |
| Lesser | The line of an error after a comment, messages that hold a whole equation or every name, subscripts in a macro that are an error where the guide promises an entry of the report, and tests that pass without what they guard |

After the follow-up a call in a macro means one thing, by a table of the guide, or it is an error. A macro named `GAME` is called, and a table or an input with the name of another macro is a `ParseError` with its line. Text that moniac's equations take and Vensim does not have is a `ParseError` that says what Vensim writes instead: `#` outside quotes, `**`, `==`, `1_000` and the words `if`, `and`, `or`, `not`.

What the reader writes for macros is counted before it is written, so the descriptions and units that outputs repeat stay inside the 5,000,000 characters of a file. The check of macros takes time in proportion to the model, messages show a piece of what a file holds, and the errors of the table are errors of moniac's. SD-Markdown refuses a dimension whose line does not read back, such as one with the element `sou(th` (LANG-LIMIT-1). The limits of SEM-MACRO-3 stand as they were, and the section on limits of the [import guide](https://github.com/voidmain443/moniac/blob/phase-2/docs/en/howto/import-vensim.md) lists what a file at each limit costs. The task file of T11 says for each finding what happens now.

Reading the merged code found one thing more, fixed on `phase-2` (`8f40388`): in a macro, a function whose name has several words was refused as text of Python when the file wrote it in lower case, as in `if then else(...)`.

The [Roadmap](Roadmap) explains the order.

Open in phase 2:

- The studio draws no chart and no slider for a variable with dimensions, and it draws the variables of a module one by one, without the module's box. Lookups and data variables cannot have dimensions.
- XMILE has no modules and macros: `to_xmile()` refuses such a model and says how to save it. The XMILE reader skips conveyor and queue stocks.
- Non-negative stocks of XMILE are not implemented, so a typical Stella file loads with entries marked "skipped" in its import report.
- The practice notebooks ran in the JupyterLite site with a browser on one computer. Nothing was run in Google Colab, and the `Lite` workflow runs for the first time when it reaches `main`.
- Phase 2 gets a security review of its own before 0.3 is released, as 0.2.0 did. It started on 23 December 2026 on commit `6902fba`, in three areas: the code that computes a model, the readers and writers of files, and what reaches a page, a site or CI. Its findings will be recorded in the task documents on `phase-2`.

## Data services and API keys

`mn.data.fred`, `mn.data.ecos` and `mn.data.kosis` each need the user's own API key; all three are free, and moniac ships none (decision 23). The World Bank needs no key. [Get API keys for the data services](https://voidmain443.github.io/moniac/howto/data-keys/) says where each key comes from, how to set it on each system, what each error means and what moniac does with a key.

The FRED function was checked against the format that FRED documents and against the live service's answer to an unknown key. It has not run with a registered key yet: the tests that call FRED and KOSIS run only when `FRED_API_KEY` and `KOSIS_API_KEY` are set.

## Waiting for a decision

1. Whether CI may call FRED and KOSIS every week. It does so when the repository has secrets named `FRED_API_KEY` and `KOSIS_API_KEY`, each with the maintainer's own key (`gh secret set FRED_API_KEY`). Read FRED's terms of use first.
2. Whether the `pypi` environment on GitHub gets a required reviewer. Without one, the push of a `v*` tag publishes at once.
3. Whether version 0.2.0 gets a patch release before 0.3. The reviews of phase 2 found faults that 0.2.0 has too. None of them runs code or reads a file. On `phase-2` the fixes stand among the changes of phase 2, so a patch release needs them moved onto 0.2.0 one by one.
   - Fixed on `phase-2`. A model whose title or a name has 72 letters or more and ends in ` ---` is saved as Markdown that reads back with other settings, and a title built for it adds definitions to the model. The order of `SMOOTHN` and `DELAYN` has no limit, and an order of infinity ends in `OverflowError`. In a Vensim file a name in quotes replaces the same text outside quotes, some passes take time that grows with the square of the file, and a time setting that is not finite is accepted.
   - Fixed on `phase-2` as well, by the second follow-up of T10. `to_markdown()` leaves out a flow that a stock names from its side, so a model made with `m.stock("a", 25, outflows=["out"])` is saved as a model whose stock does not change. Digits other than 0 to 9 are read as numbers in SD-Markdown and in Vensim files. A chain of comparisons in a Vensim file is read as SD-Markdown defines one. The front matter lets errors of YAML through, and aliases in it grow when the model is written as JSON. A file at the limits of nesting ends in `RecursionError` when the caller is deep. An IR document ends in `OverflowError` for a setting of 400 digits and in `ValueError` for a lookup without points.
   - Fixed on `phase-2` as well, by the follow-up of the macro reader. In a Vensim file `#` starts a comment in an equation, so `y = 5 # + Time` is read as 5 without a word.
4. The decisions of phase 2 below. Each describes how the code on `phase-2` works now; a "no" means a change before 0.3.

From the merges:

- The name of an element takes letters, marks, numbers, punctuation and symbols, with one blank between words. It refuses characters that do not show, among them the zero-width joiners that some emoji and some Persian words use.
- `to_pysd()` gives PySD no descriptions, labels or title, so the Python file that PySD writes has none.
- `to_xmile()` writes a model with dimensions since T10 item 6. `to_pysd()` gives one to PySD only when the names of its dimensions and elements are ASCII letters, digits and underscores, and raises a `ModelError` for other names: PySD writes these names into Python code.
- An auxiliary or a flow takes a dictionary from element to number, as a constant does.
- In SD-Markdown a module comes from the library or from the same document and never from a file path, because nothing builds a path from model text. A program can still name a file (`m.module("labour", "labour.md")`).

From the probing of the merges of 23 December 2026:

- Four limits of the engine. The stateful functions of one model add at most 100,000 hidden elements, and its variables with dimensions hold at most 2,000,000 values. A variable has at most 16 dimensions. The copies of modules and the calls of macros bring equations of at most 300,000 nodes. Each is an error before the memory is taken, and none is a provisional rule.
- A saved value of a run costs 20 to 24 bytes in a table of many rows and 176 to 207 bytes in a table of two rows, so the 100,000,000 values that SEM-RUN-5 allows can take 2 GB and more. The number stands as it is. Lowering it, or counting the columns as well, is open.
- What SD-Markdown cannot write (LANG-LIMIT-1). A flow that a stock names is written as an end of the flow. Where the saved model would compute other numbers or would not read back, `to_markdown()`, `to_text()` and `save()` to `.md` raise a `ModelError` that says to save the IR's JSON: a flow that two stocks name on one side, a lookup that extrapolates, a variable given for a subrange, and a unit that does not read back as the same unit, such as one with `#` or a bracket. Eleven Vensim models and four XMILE models of the public test suite read, run and save as JSON or XMILE, and cannot be saved as SD-Markdown. What is only shown is still left out.
- Comparisons in a row, such as `3 > 2 > 1`. The XMILE reader groups them from the left, as the standard says (section 3.3.1), and records it in the import report. Vensim's documentation gives the comparisons one level and does not say how a row is grouped, so the Vensim reader refuses a row with an error that asks for parentheses. Running Vensim on `IF THEN ELSE(3 > 2 > 1, 1, 0)` would settle it.
- A number has the digits 0 to 9 only (LANG-LEX-6), in SD-Markdown and in both readers. The front matter is YAML without anchors and aliases (LANG-DOC-2).
- The limits of the second follow-up of T10. A reader writes at most 20,000 terms a second time for one file, and 5,000,000 characters of names longer than 32 characters. `to_xmile()` repeats at most 1,000,000 characters for one document. The 250 terms of an equation count a level inside a call as two and a level inside a function over a dimension as five, so some equations that were read before are refused, such as 78 calls around a sum of 170 terms.
- Questions that the follow-up left open: whether SD-Markdown gets a form for `#` in a unit, for a lookup that extrapolates and for a flow that several stocks name; and whether a number too large for a double is an error, where it is infinity without a word today.
- The limits of the macro reader. A file has at most 1000 macros, a macro at most 100 parameters with those that the reader adds, and macros call one another at most 20 deep. The reader writes at most 300,000 nodes for macros beyond those of the file, and the characters that it writes for them, with the descriptions and units that each output repeats, count in the 5,000,000 characters above. The limits of SEM-MACRO-3 are as they were. The guide has the measured cost of a file of 2 to 50 KB at each limit: reading takes up to 2.9 s, and a first run up to 5.0 s or up to 910 MB.
- How strict the Vensim reader is. It refuses what moniac's equations take and Vensim does not have, with an error that says what Vensim writes: `#` outside quotes, a comma in front of `)`, `1_000`, `**`, `//`, `%`, `==`, `!=`, and the words `if`, `else`, `and`, `or`, `not` where the file has no variable of that name. Before, the reader took these as moniac's own language does. Left open: `dt` in an equation is moniac's time step, the functions that only moniac has are read under moniac's names, and the operators `×`, `÷` and `≤` are read.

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
- The limits that the fixes of the review brought, none of them a provisional rule. A module cannot hold a copy of itself. The `from` lines of one document add at most 100,000 elements and modules, with paths of at most 5,000,000 characters, and the macro calls of one model copy at most 100,000 elements. Modules nest at most 20 deep and the path of a module has at most 200 characters, in a program and in an IR document as in a document. At the limit of copies a document of 838 characters takes 5 s to read.
- A macro that calls a function whose name is a lookup of the model is an error, and so is a document in which a module made from a library model would find a lookup under the name of a function that the library model calls.
- A later block of a module made with `from` may add ports to it. It may also define a lookup there with the name of a function that the copy calls: the copy keeps its function, the block's own equations call the lookup, and such a model cannot be saved as text.

T10 item 6, dimensions in the importers. These are the decisions of the fixes of its review, merged on 23 December 2026:

- Reading a file ends in an error of moniac's or in a model that computes what the file says, in a time that grows with the size of the file. The limits of the guide hold for a file as a whole, with the same numbers in both readers.
- The front matter of a saved model ends only at a line that is `---` or `...` with nothing before it, and the writer breaks no value over lines.
- The XMILE reader decodes the bytes itself, checks the decoded text for a document type and gives the XML parser that text.
- A reserved name such as `Time` keeps its meaning where an element has that name, a name in quotes is replaced only where an equation writes it in quotes, and a name that a reader makes is never the name of a function. Each such case is an entry of the import report, and an error under `strict=True`.
- Two limits of the engine, which plain model text reaches too: one expression builds at most 10,000,000 numbers at a time, and a run saves at most 100,000,000 values. Both are errors before the memory is taken.

T17, structure catalog:

- The public names: `moniac.patterns`, imported as `pt` and reachable as `mn.patterns`; a function for each structure (`pt.stock_management(m, "retailer", demand=...)`) and its class (`pt.StockManagement`); `pt.Pattern`, `pt.catalog()` and `pt.names()`.
- A parameter given as a number is a constant of the module with the name of the keyword (`retailer.delay`), which a run can change. A parameter given as an expression is an auxiliary.
- A module has no label of its own. The label of a member keeps the module's name (`retailer.재고`), and a module drawn as a box keeps its name and the names of its ports in every language.
- The material delay of order n and the aging chain are stocks with names of their own, not one stock over a dimension.
- `pt.stock_management` ships `MIN(demand, inventory / shipment_time)` and keeps no backlog, so the beer game with the defaults amplifies little: for a step in demand from 4 to 8 the orders of the four stages peak at 8.7, 9.2, 9.6 and 10.0. A stage with a backlog would be a structure of a later batch.
- The defaults of `overshoot_and_collapse` are chosen for a clear overshoot and are not calibrated to data. The ports of the delays are named `actual`, `perceived` and `expected`, and `debt_ratio` has the unit of time.
- The Korean terms that the glossary gained: 공동 흐름 (co-flow), 추세 외삽 (trend extrapolation), 학습 곡선 (learning curve), 시장 점유율 (market share) and 부채 동학 (debt dynamics).
- `CLAUDE.md` names `scripts/make_catalog.py` among the generators to run after a change.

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
- A file under every limit can still take seconds to read, and the number of steps of a run has no limit, so a model from someone you do not know still needs a time limit. The history of a `DELAY_FIXED` grows by a value for each step, and an ensemble multiplies the hidden elements of stateful functions by its runs.
- `ALLOCATE_BY_PRIORITY` needs memory that grows with the square of the number of requesters (129 MB for 2,000), and `DELAY_CONVEYOR` in an ensemble whose runs have belts of different lengths is about 30 times slower than `DELAY_FIXED`.
- The 19 functions of T18 have no method forms (`x.delay_conveyor(...)`), and the prompt of `mn.llm` mentions neither them nor modules and macros.
- `m.links()` takes 72 s for a model of 5000 variables and `m.diagram()` 85 s for one of 2000. Both are older than phase 2.
- A unit with an unbalanced parenthesis is written into saved text that does not read back.
- The stock-and-flow diagram on the catalog page of `stock_management` is small at the width of a page, because the other three stages stand beside it as boxes. A Korean chart shows a unit in Korean only where moniac knows the word, so some units mix the two languages (`tasks/일`).
- The place of a loop marker in a diagram is chosen among candidates that tie, so one last digit of a sum can still move it. `math.fsum` makes the sums the same under every Python; choosing by whole numbers would remove the tie and change many figures.
- CI runs the tests under four versions of Python. A worker's own checks ran under one, and both failures of the second round showed under another: run the oldest and the newest before a merge.
- A machine of CI under coverage is about five times slower than a laptop. A test that bounds time uses the helpers of `tests/test_hardening.py`, which follow the speed of the machine.

## Questions to settle before 1.0

The specification marks eleven rules as provisional. They describe what moniac does now and will be checked against XMILE: what happens when the length of a run is not a whole number of steps, `MODULO` of negative numbers, how `ROUND` treats halves, random draws at their bounds, delays in `DELAY_FIXED` that are fractional, changing or zero, the transit time of `DELAY_CONVEYOR`, the discount factor of `NPV`, the end of `PULSE_TRAIN`, and time functions under RK4 and adaptive solvers. The [open questions](https://github.com/voidmain443/moniac/blob/main/docs/en/spec/open-questions.md) list the alternatives for each.

## Continuing on another computer

1. Set it up as the [development guide](Development-Guide) describes, switch to `phase-2` and run the tests once.
2. Open the repository in [Claude Code](https://code.claude.com/docs/en/setup). It reads `CLAUDE.md`, which points to the plan, the decisions and the rules.
3. Look at the tables under "In progress". Every task of phase 2 is on `phase-2` with the fixes of its reviews: the first four, T18, T17, T11 with the import of `:MACRO:`, and T10 with its two follow-ups. No worker is running, and no branch waits to be merged. The security review of phase 2 started on 23 December 2026 on the maintainer's computer. Its reports are not in the repository; what it finds is recorded in the task documents on `phase-2` when it is done. What waits for the maintainer is under "Waiting for a decision", first of all the patch release of 0.2.0. The task files of T10 and T11 list what the reviews found, with what happens now.
