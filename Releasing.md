[한국어](배포-절차)

## What a push does

| Push | Effect | Can it be undone? |
|---|---|---|
| A branch | Nothing, until CI is started by hand | Yes |
| `main` | CI runs and the documentation site is deployed | Yes, with another push |
| A tag such as `v0.2.0` | The package goes to PyPI and a GitHub release is created | No. PyPI never accepts the same version twice |

## Release 0.2.0

Version 0.2.0 is on the branch `phase-1`. What is left:

1. Set the day of the release in `CHANGELOG.md` (`## [0.2.0]`) and in `CITATION.cff` (`date-released`). Both say 17 December 2026 now. If the release moves into 2027, also change the month in the phase tables of `docs/en/roadmap.md` and `docs/ko/roadmap.md`.
2. Run the [checks](Development-Guide#checks), commit, push `phase-1` and run CI on it:

   ```
   git push origin phase-1
   gh workflow run ci.yml --ref phase-1
   ```

   The `network` job fails when an outside service refuses or does not answer. [Status and next steps](Status-and-Next-Steps) describes the known cases.

3. Move `main` forward. It has nothing that `phase-1` lacks, so this is a fast-forward:

   ```
   git fetch origin
   git switch main
   git merge --ff-only origin/phase-1
   git push origin main
   ```

4. Wait until CI and the documentation build have passed on `main`, and look at the [site](https://voidmain443.github.io/moniac/).
5. Publish:

   ```
   git tag v0.2.0
   git push origin v0.2.0
   ```

   The Release workflow checks that the tag matches the version, runs the tests, installs the built package in a clean environment, publishes it to PyPI and creates the GitHub release.
6. Try the published package: `uv run --isolated --no-project --with moniac==0.2.0 moniac --version`.
7. Replace the text of the [GitHub release](https://github.com/voidmain443/moniac/releases) with the 0.2.0 section of the changelog.
8. Update this wiki: [Home](Home), [Status and next steps](Status-and-Next-Steps), the state column of the [Roadmap](Roadmap), and the links to `phase-1`, which then point to `main`.

## Later versions

Prepare the version on a branch: the number in `src/moniac/_version.py` and `CITATION.cff` (a test compares them), and the "Unreleased" entries of `CHANGELOG.md` under the new version. Then follow steps 2 to 8. Until 1.0, a new minor version may change the API, and the changelog says how.

## Settings

| Service | Setting |
|---|---|
| PyPI | Trusted publisher: project `moniac`, owner `voidmain443`, repository `moniac`, workflow `release.yml`, environment `pypi`. No token is stored anywhere |
| TestPyPI | Not set up. Running the Release workflow by hand needs a trusted publisher there, with the environment `testpypi` |
| Documentation site | GitHub Pages, deployed by `docs.yml` |

## If something goes wrong

| Problem | What to do |
|---|---|
| CI fails on `main` | Fix it on a branch and push `main` again. The tag waits |
| The Release workflow stops before it publishes | Delete the tag with `git push origin :refs/tags/v0.2.0` and `git tag -d v0.2.0`, fix the problem, and tag again |
| The published version is broken | Yank it on PyPI, so that installers pass it over, and release 0.2.1 |
