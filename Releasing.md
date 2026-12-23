[한국어](배포-절차)

## What a push does

| Push | Effect | Can it be undone? |
|---|---|---|
| A branch | Nothing, until CI is started by hand | Yes |
| `main` | CI runs and the documentation site is deployed | Yes, with another push |
| A tag such as `v0.3.0` | The package goes to PyPI and a GitHub release is created | No. PyPI never accepts the same version twice |

Ask the maintainer each time before pushing `main` and before pushing a tag.

## Releasing a version

The steps use 0.3.0 and its working branch `phase-2` as the example. That branch was deleted after the release, so put the name of the current working branch in its place.

1. Prepare the version on the working branch: the number in `src/moniac/_version.py` and `CITATION.cff` (a test compares them), the "Unreleased" entries of `CHANGELOG.md` under the new version with the day of the release, and the same day as `date-released` in `CITATION.cff`. After raising the minor version, run `python scripts/make_notebooks.py`: the install cell of the practice notebooks names the version, and a test fails when it is behind. When a release moves into another half-year, also change the phase tables of `docs/en/roadmap.md` and `docs/ko/roadmap.md`.
2. Run the [checks](Development-Guide#checks), commit, push the branch and run CI on it:

   ```
   git push origin HEAD:phase-2
   gh workflow run ci.yml --ref phase-2
   ```

   Started by hand, CI also calls the data services and fetches the outside links. A service that is down or turns programs away makes its test warn and skip.

3. Move `main` forward. It has nothing that the working branch lacks, so this is a fast-forward:

   ```
   git fetch origin
   git switch main
   git merge --ff-only origin/phase-2
   git push origin main
   ```

4. Wait until CI and the documentation build have passed on `main`, and look at the [site](https://voidmain443.github.io/moniac/).
5. Publish:

   ```
   git tag v0.3.0
   git push origin v0.3.0
   ```

   The Release workflow checks that the tag matches the version, runs the tests, installs the built package in a clean environment, publishes it to PyPI and creates the GitHub release. The `pypi` environment asks nobody, so the package is on PyPI about two minutes after the push of the tag.
6. Try the published package:

   ```
   uv run --isolated --no-project --refresh-package moniac --with moniac==0.3.0 moniac --version
   ```

   The index can take a minute to show a new version. If uv finds none, wait and run it again.
7. Replace the text of the [GitHub release](https://github.com/voidmain443/moniac/releases) with the version's section of the changelog. The workflow's own text lists pull requests, so it is nearly empty:

   ```
   gh release edit v0.3.0 --notes-file notes.md
   ```

   Links in the changelog that are relative to the repository need the full address in the notes.
8. Update this wiki in both languages: [Home](Home), [Status and next steps](Status-and-Next-Steps) and the state column of the [Roadmap](Roadmap). The links of this wiki to the working branch point to `main` once that branch is merged.
9. Tidy up when the maintainer says so. After 0.3.0 that meant deleting the working branches on GitHub (`git push origin --delete phase-1 phase-2`), deleting the workers' worktrees and their branches on the maintainer's computer, and moving the local `main` forward. Make sure first that `main` holds everything: `git branch -a --no-merged origin/main` prints nothing, and no worktree has changes that are not committed.

Until 1.0, a new minor version may change the API, and the changelog says how.

## The release of 0.2.0

0.2.0 went out on 22 December 2026 from commit `20eb232`.

| Step | What happened |
|---|---|
| Checks before | 1866 tests on the maintainer's computer, and CI started by hand on `phase-1`: all 14 jobs passed, with the calls to the data services and the outside links |
| `main` | Fast-forward from `6da5053`. CI passed and the documentation site was deployed; the new guide to API keys opens in both languages |
| Tag | `v0.2.0`. The Release workflow ran for the first time with every action named by its commit: build, publish and GitHub release passed |
| PyPI | The wheel and the source archive have the same SHA-256 as the files built from the commit on the maintainer's computer |
| After | Installed from PyPI into a clean environment: the version, the eleven library models, the arithmetic of equations, the messages for a missing key and the pinned Mermaid version. The GitHub release holds the changelog section |

The release carries the fixes of the security review (decision 25), which concern 0.1.0 as well. 0.1.0 stays on PyPI and is not yanked.

## The release of 0.3.0

0.3.0 went out on 23 December 2026 from commit `a6174c1` (decision 26).

| Step | What happened |
|---|---|
| Checks before | 4778 tests on the maintainer's computer, the conformance check, the 335 tests that compare with PySD and the six practice notebooks in a browser. CI started by hand on `phase-2`: all 14 jobs passed |
| `main` | Fast-forward from `20eb232`. The 12 jobs of CI that a push starts passed (run 51352752833) and the documentation site was deployed: the home pages, the roadmap, the structure catalog and the import guide show the new contents, and the Lite site holds the 0.3.0 wheel. The `Lite` workflow ran for the first time and passed (run 51352752814) |
| Tag | `v0.3.0`. The Release workflow passed (run 51356626551): the tests, the build, the install of the wheel outside the source tree, the publication and the GitHub release |
| PyPI | The wheel and the source archive have the same SHA-256 as the files built from the commit on the maintainer's computer |
| After | Installed from PyPI into clean environments, with uv and with pip: `pip install moniac` gives 0.3.0. Checked there: the version, the 13 library models, the 19 structures, a model with dimensions that is saved as XMILE and read back, a structure of the catalog and the message for a missing key. The GitHub release holds the changelog section |
| Cleanup | On 24 December 2026, at the maintainer's request. `phase-1` and `phase-2` were deleted on GitHub, where `main` is now the only branch. On the maintainer's computer the 25 worktrees of the workers and their branches were deleted, and the local `main` moved forward to `a6174c1`. `main` contained every one of these branches |

The release carries the fixes of the security review of phase 2. 32 of its 51 findings concern 0.2.0 as well, so 0.2.0 users should upgrade. 0.2.0 and 0.1.0 stay on PyPI and are not yanked.

## Settings

| Service | Setting |
|---|---|
| PyPI | Trusted publisher: project `moniac`, owner `voidmain443`, repository `moniac`, workflow `release.yml`, environment `pypi`. No token is stored anywhere. The environment has no required reviewer |
| TestPyPI | Not set up. Running the Release workflow by hand needs a trusted publisher there, with the environment `testpypi` |
| Release workflow | Every action is named by the commit of one release, and only the push of a tag publishes. Dependabot proposes the updates |
| Documentation site | GitHub Pages, deployed by `docs.yml` |

## If something goes wrong

| Problem | What to do |
|---|---|
| CI fails on `main` | Fix it on a branch and push `main` again. The tag waits |
| The Release workflow stops before it publishes | Delete the tag with `git push origin :refs/tags/v0.3.0` and `git tag -d v0.3.0`, fix the problem, and tag again |
| The published version is broken | Yank it on PyPI, so that installers pass it over, and release the next patch version |
