---
type: reference
status: active
authority: normative
criticality: normal
review:
  status: unreviewed
---

# Releasing

Releases are automatic. Versions follow [SemVer](https://semver.org/) and are computed
from [Conventional Commits](https://www.conventionalcommits.org/) on `main` by
[release-please](https://github.com/googleapis/release-please).

## How a release happens

1. Pull requests are squash-merged into `main`; the PR title (checked by CI) becomes the
   commit message.
2. On every push to `main`, the **Release** workflow opens or updates a release pull
   request titled `chore: release X.Y.Z`. It bumps the version in `pyproject.toml` and
   `uv.lock` and updates `CHANGELOG.md`. It acts as the owner's release GitHub App
   (variable `RELEASE_APP_CLIENT_ID`, secret `RELEASE_APP_PRIVATE_KEY` in the `main`
   environment), so the release pull request starts CI and CodeQL itself. The App is
   required: if no App token can be minted, the Release job fails with
   `release App not configured`.
3. Merging the release pull request tags `vX.Y.Z` (as the App) and creates the GitHub
   release. The App's tag push starts the **Release** workflow on the tag, which:
   - checks that the tag is a SemVer tag on `main` with a GitHub release,
   - waits for `main`'s CI run on exactly the tagged commit, and stops unless it passed,
   - builds the sdist and wheel once and checks that their versions match the tag,
   - creates build-provenance attestations,
   - publishes to PyPI with trusted publishing (no API tokens),
   - attaches the distributions to the GitHub release.

Before 1.0.0, breaking changes bump the minor version.

| Commit | Example | Next version from 0.4.2 |
| --- | --- | --- |
| `fix:` / `perf:` | `fix: keep panel titles` | 0.4.3 |
| `feat:` | `feat: add the jira profile` | 0.5.0 |
| `feat!:` / `BREAKING CHANGE:` | `feat!: new directive syntax` | 0.5.0 |
| others | `docs:`, `ci:`, `chore:`, `test:` … | no release |

To force a specific version, add a commit with a `Release-As: 1.0.0` footer.

## Repository setup

These are already configured; they are listed so they can be checked or restored.

1. **PyPI trusted publisher**: project `adflux`, owner `mikejhill`, repository `adflux`,
   workflow `release.yml`, environment `pypi`.
2. **Releases switch**: the repository variable `RELEASES_ENABLED` is `true`.
3. **Actions may open pull requests**: Settings → Actions → General → Workflow
   permissions, with the default token read-only.
4. **Rulesets on `main`**: pull requests required for everyone with linear history and
   resolved conversations; the **CI passed** and **security / pass** checks required
   (owner may bypass through a pull request only); CodeQL merge protection with no bypass. Version tags `v*` are
   immutable, and only the release App may create them. Squash is the only merge
   method, using the PR title and body.
5. **`pypi` environment**: deployment policy allows tags `v*`; every publish runs from a
   tag. To rerun a release, dispatch on its tag: `gh workflow run release.yml --ref vX.Y.Z`.
   This works only for tags whose `release.yml` has the `tags: ['v*']` trigger; a dispatch
   on an older tag runs that tag's legacy workflow, so ship a new patch release instead.
   If CI failed for a temporary reason, rerun CI's failed jobs, then the release's. If the
   commit has no CI run, start one first: `gh workflow run ci.yml --ref vX.Y.Z`.

Before setting `RELEASE_AUTO_MERGE` to `true`, add a **Release branch writer** ruleset that
lets only the release App update `release-please--branches--*`. Auto-merge checks the
release PR's head only when it is armed; without the ruleset, a later push by any writer
can merge.
