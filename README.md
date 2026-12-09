# workflows

Reusable GitHub Actions workflows, shared by the repositories under
[gcrevell](https://github.com/gcrevell). Each one lives in `.github/workflows/`
and is called with `workflow_call`, so the logic is written once rather than
copied into every repository. `ios/` holds scripts that every iOS app keeps
its own copy of.

Callers use them at `@main`, so a change here reaches every caller on its next
run. That's deliberate, and it's also why changes here are worth testing first
(see [Testing a change](#testing-a-change)).

## Workflows

### `calver.yml`: CalVer tagging

Tags the pushed commit with the next version in the form `vYYYY.M.N`, where `N`
counts up from 1 each month in UTC. For example, `v2026.10.1`, `v2026.10.2`,
then `v2026.11.1`. The month isn't zero-padded.

- **Idempotent.** If the commit already has a version tag, it reports that tag
  and stops, so re-running a job never makes a second tag.
- **Serialised per repository.** Runs share a concurrency group, so two merges
  in quick succession can't pick the same number.
- **Output:** `version`, the commit's tag, for later jobs to use.

Call it from a workflow that runs on every push to `main`:

```yaml
name: Version

on:
  push:
    branches: [main]

jobs:
  tag:
    uses: gcrevell/workflows/.github/workflows/calver.yml@main
    permissions:
      contents: write
```

The caller has to grant `contents: write`, because a called workflow can't have
more permissions than its caller gives it.

#### Publishing a release on the tag

A tag pushed with the automatic `GITHUB_TOKEN` doesn't trigger other workflows,
so an `on: push: tags` workflow never sees these tags. To build a release, add a
job to the same workflow that runs after `tag` and reads its output:

```yaml
  release:
    needs: tag
    runs-on: ubuntu-latest
    permissions:
      contents: write
    steps:
      - uses: actions/checkout@v7
        with:
          ref: ${{ needs.tag.outputs.version }}
      # build...
      - env:
          GH_TOKEN: ${{ github.token }}
        run: gh release create "${{ needs.tag.outputs.version }}" dist/*
```

## iOS scripts

### `ios/testflight`: upload to TestFlight

Archives an iOS app on your Mac and uploads it to App Store Connect. Each app
keeps an exact copy at `scripts/testflight`, so it works from a clone of that
repository alone. Change it here first, then copy it into each app in a PR.
`template-sync` in `gcrevell/skills` reports any app whose copy differs.

What differs per app goes in `scripts/testflight.conf`, which the script
sources:

```bash
app=Tinsel                        # the .xcodeproj and its scheme
bundle_id_setting=TINSEL_BUNDLE_ID # optional; defaults to PRODUCT_BUNDLE_IDENTIFIER
test_before_upload() {            # optional; a failure stops the upload
  swift test --package-path TinselKit -c release -Xswiftc -enable-testing
}
```

- **Version:** a commit with a `vYYYY.M.N` tag from `calver.yml` uses that
  tag. On `main`, an untagged commit stops the script until it's tagged. A
  branch uses the next number `main` hasn't used this month, picked the same
  way `calver.yml` picks it: 2026.12.20 while `v2026.12.19` is the newest tag.
- **Build number:** counts up from 1 for each version, so a branch's builds are
  2026.12.20 (1) and (2), and `main`'s build once it's tagged `v2026.12.20` is
  (3). Each upload is saved as `refs/testflight/<version>/<build>` in the
  clone, which its worktrees share. Nothing is pushed, so a fresh clone starts
  again from 1.
- **Team:** `DEVELOPMENT_TEAM`, or the one team signed in to Xcode.
- **Bundle ID:** `<APP>_BUNDLE_ID` from the environment (`TINSEL_BUNDLE_ID`),
  passed to the build as `bundle_id_setting`. Without it, the project's own.
- **`.env`:** either variable can go in a gitignored `.env` at the top of the
  app's main checkout instead, as `NAME=value` lines. Worktrees read the main
  checkout's, since they don't get a copy. The environment wins over the file.
- `--dry-run` prints the version and build number and stops.

## Dependencies

Actions used here are pinned to a major version (`actions/checkout@v7`).
[Renovate](https://docs.renovatebot.com/) opens PRs when a new major is out,
using the config in `renovate.json`.

## Testing a change

For `ios/testflight`, run `shellcheck ios/testflight`, copy it into an app,
and run `scripts/testflight --dry-run` there on `main` and on a branch. The
rest of this section is about the workflows.

There's no test suite. A change is checked by linting it and then running it
from its branch before it merges.

1. **Lint.** Run [actionlint](https://github.com/rhysd/actionlint) on the
   workflows, which also runs shellcheck on the `run:` scripts:

   ```sh
   brew install actionlint
   actionlint
   ```

2. **Run it from the branch.** In a throwaway repository, not a real caller
   (each run pushes a real tag), point a caller at the branch and push to its
   `main` a few times:

   ```yaml
   uses: gcrevell/workflows/.github/workflows/calver.yml@<branch>
   ```

   For `calver.yml`, check that consecutive pushes tag `.1`, `.2`, and so on;
   that re-running a finished job reports the existing tag and doesn't make a
   new one; and that the `version` output reaches a job that `needs: tag`.

Once it merges, every caller picks it up on its next push to `main`.
