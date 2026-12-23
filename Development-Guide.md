[한국어](개발-안내)

## Set up a computer

On Windows, in PowerShell:

```powershell
winget install --id Git.Git -e
winget install --id astral-sh.uv -e
winget install --id GitHub.cli -e       # optional: start CI and follow releases from the terminal
```

Open a new PowerShell window so that the new commands are found, then:

```powershell
git clone https://github.com/voidmain443/moniac.git
cd moniac
uv run --extra dev --extra jupyter pytest
uv run moniac studio bathtub            # opens a model in the browser
```

On macOS and Linux, install uv with `curl -LsSf https://astral.sh/uv/install.sh | sh`; the other commands are the same.

The first `uv run` creates the virtual environment, with a suitable Python if the computer has none, and installs everything. The files that git ignores are the virtual environment, caches, build output, generated pages and `uv.lock`. These commands create them again, so a fresh clone is complete and nothing has to be copied from the old computer.

Before the first commit, tell git who you are:

```
git config --global user.name "<name>"
git config --global user.email "<address>"
```

Commits are public, so GitHub's [noreply address](https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-personal-account-on-github/managing-email-preferences/setting-your-commit-email-address) is a good choice. The first push opens a browser window to sign in to GitHub. The `gh` commands on this page need `gh auth login` once.

On Windows:

- Run commands one per line. Windows PowerShell 5 has no `&&`.
- Set a variable for the session with `$env:NAME = "1"`.
- Charts with Korean text use Malgun Gothic, which comes with Windows.
- Keep the line-ending setting that Git for Windows installs with (`core.autocrlf` is `true`). The repository stores every text file with LF.

The connectors to the Bank of Korea and KOSIS read their keys from `ECOS_API_KEY` and `KOSIS_API_KEY`. Keep keys in the environment, never in a file that git tracks.

## Checks

Run the tests and ruff while you work, and all of these before a merge:

| Check | Command |
|---|---|
| Tests and coverage | `uv run --extra dev --extra jupyter pytest --cov=moniac --cov-fail-under=83` |
| Lint and format | `uvx ruff check .` and `uvx ruff format --check .` |
| Package layers | `uv run --extra dev lint-imports` |
| Types | `uv run --extra dev pyright src/moniac/core src/moniac/dsl src/moniac/analysis src/moniac/ir` |
| Specification | `uv run --extra dev python scripts/spec_rules.py` |
| Conformance | `uv run --extra dev python scripts/conformance.py` |
| Documentation | `uv run --extra docs python scripts/build_docs.py` |
| Links | `uv run --no-project scripts/check_links.py` |
| Practice notebooks | Set `MONIAC_NOTEBOOK_TESTS` to `1`, then `uv run --extra dev --extra jupyter pytest tests/test_notebooks.py` |
| Lowest versions | `uv run --isolated --no-project --python 3.11 --resolution lowest-direct --with-editable ".[dev,jupyter]" pytest` |
| Package | `uv build`, then `uvx twine check --strict dist/*` |

Some failures appear only on Linux or Windows: paths, encodings and the last digits of math functions. Run CI on the branch before it is merged: `gh workflow run ci.yml --ref <branch>`.

## CI

| Workflow | Runs on | Does |
|---|---|---|
| `ci.yml` | Pushes to `main`, pull requests, Mondays, by hand | Tests on Linux (Python 3.11 to 3.14), Windows and macOS, with the lowest versions and in the notebooks; layers, types and links. On Mondays and by hand also outside links and data sources |
| `docs.yml` | Pushes to `main`, pull requests, by hand | Builds the site, and deploys it except for pull requests |
| `release.yml` | Version tags, by hand | Publishes to PyPI, or to TestPyPI when run by hand |
| `conformance.yml` | Tuesdays, by hand | Runs the SDXorg test models. It can start once it is on `main` |

Do not start `docs.yml` by hand on a branch: it would deploy that branch's site.

## Generated files

Some pages are written by scripts. After changing their source, run the script with `uv run --extra dev --extra jupyter --extra docs python <script>`:

| After changing | Run |
|---|---|
| Public functions, their docstrings, the command line | `scripts/gen_api_docs.py` |
| `src/moniac/glossary.yaml` | `scripts/gen_glossary_docs.py` |
| Library models | `scripts/gen_library_docs.py` |
| Charts | `scripts/make_gallery.py` |
| The practice notebooks, whose text is in the script itself | `scripts/make_notebooks.py` |
| The studio page | `scripts/make_studio_screenshot.py`, which needs Chrome |
| The engine or the Vensim reader | `scripts/conformance.py --write` |

## Writing

- Write English and Korean together. English is the primary edition, and both languages use the same file names under `docs/en` and `docs/ko`.
- Korean documentation is in 한다체 and messages are in 합니다체.
- Terms come from `src/moniac/glossary.yaml`. A test fails on words it lists as ones to avoid.
- [CONTRIBUTING.md](https://github.com/voidmain443/moniac/blob/main/CONTRIBUTING.md) has the code rules.
- This wiki is a git repository of its own. Clone `https://github.com/voidmain443/moniac.wiki.git` to edit it on your computer; a push to its branch `master` changes the wiki at once.

## Working with several agents

Phase 1 was built by Claude workers in [Orca](https://github.com/stablyai/orca), one task each in its own worktree and branch. What worked:

1. The brief is the task's specification plus the rules in [`docs/blueprint/tasks/README.md`](https://github.com/voidmain443/moniac/blob/main/docs/blueprint/tasks/README.md).
2. Tasks that change the same part of the code run one after the other, such as T10 and T11.
3. Branches are merged one at a time. After each merge, regenerate the generated pages and run the checks again. Conflicts appear mostly in `CHANGELOG.md`, `CONTRIBUTING.md`, `pyproject.toml`, `scripts/gen_api_docs.py` and the two `mkdocs` files.
4. A problem found while merging goes back to the worker that knows the code. When its branch is merged and checked, close the worker and keep the branch until the release. After the release, the merged branches and their worktrees are deleted when the maintainer says so: see [Releasing](Releasing).

`CLAUDE.md` in the repository gives Claude Code these rules, and the rule that only the maintainer decides on pushes to `main` and releases.
