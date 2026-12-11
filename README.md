# Loopthread shared workflows

Reusable GitHub Actions workflows and actions for every Loopthread project.
A project only builds its artifacts and calls the shared workflows; release
policy, version validation, manifests, and publishing stay in one place.

These files are deliberately standalone: they do not read any other repository
or documentation at runtime. The normative release contract is maintained
separately; this repository is the implementation that enforces it.

## Layout

```text
.github/
  actions/
    unstable-version/action.yml   # <base>-unstable.<YYYYMMDD>.<short-sha>
    code-changed/action.yml       # 'code' output: false for documentation-only changes
  workflows/
    publish.yml                   # reusable: stable + unstable GitHub releases
    release-please.yml            # reusable: version bumps, changelog, tags
    pr-title.yml                  # reusable: Conventional Commits PR title check
```

## What the publisher guarantees

- Stable releases use `vX.Y.Z` tags and are immutable once published.
- The unstable channel is one moving prerelease, tag `unstable`, replaced on
  every build with a title stamped
  `v<base>-unstable.<YYYYMMDD>.<short-sha>`.
- Every release carries `manifest.json` (schema 1) with the version, channel,
  tag, commit, and each asset's `sha256` and size.
- Assets are named `<app>-<version>-<target>.<ext>`.
- Unstable releases are never marked latest.

## Adoption

### 1. Stable releases

Add a release workflow triggered by `v*` tags (ignoring unstable tags):

```yaml
name: Release
on:
  push:
    tags: ["v*"]
    tags-ignore: ["v*-unstable.*"]

permissions:
  contents: write

jobs:
  build:
    # ... build every target with the tag version and upload artifacts
    # named release-<target> via actions/upload-artifact

  publish:
    needs: build
    permissions:
      contents: write
    uses: loopthread/workflows/.github/workflows/publish.yml@main
    with:
      app: myproject
      channel: stable
      version: ${{ github.ref_name }}
      artifact-pattern: release-*
```

`publish.yml` validates the SemVer tag, publishes the GitHub release (or
attaches to one release-please already created, refusing to overwrite a
release that already has assets), and writes `manifest.json`.

### 2. Unstable releases

Add a workflow that runs on every push to `main`:

```yaml
name: Unstable
on:
  push:
    branches: [main]

permissions:
  contents: write

concurrency:
  group: unstable
  cancel-in-progress: true

jobs:
  version:
    runs-on: ubuntu-latest
    outputs:
      version: ${{ steps.version.outputs.version }}
    steps:
      - id: version
        uses: loopthread/workflows/.github/actions/unstable-version@main
        with:
          base-version: "1.4.0" # or read it from your manifest

  build:
    needs: version
    # ... build with VERSION=${{ needs.version.outputs.version }}
    # ... upload artifacts named release-<target>

  publish:
    needs: [version, build]
    permissions:
      contents: write
    uses: loopthread/workflows/.github/workflows/publish.yml@main
    with:
      app: myproject
      channel: unstable
      version: ${{ needs.version.outputs.version }}
      artifact-pattern: release-*
```

This maintains the single moving `unstable` prerelease: the previous release
and tag are deleted, assets are replaced, and the title is stamped with the
new version.

### 3. Version bumps and changelog

Add `release-please-config.json` and `.release-please-manifest.json` to the
project, then call the shared workflow:

```yaml
name: Release please
on:
  push:
    branches: [main]

permissions:
  contents: write
  pull-requests: write

jobs:
  release-please:
    uses: loopthread/workflows/.github/workflows/release-please.yml@main
    secrets:
      token: ${{ secrets.RELEASE_TOKEN }}
```

Pass a PAT or GitHub App token if you want CI to run on the release PR and
on the created tag; `GITHUB_TOKEN`-created events do not trigger other
workflows. Merging the release PR only bumps versions; publishing requires
pushing the `vX.Y.Z` tag manually, which triggers the release workflow.

### 4. Enforce Conventional Commits

PR titles become commit messages on squash merge, and release-please reads
them to choose the next version, so validate them in CI:

```yaml
name: PR title
on:
  pull_request:
    types: [opened, edited, synchronize, reopened]

permissions:
  pull-requests: read

jobs:
  pr-title:
    uses: loopthread/workflows/.github/workflows/pr-title.yml@main
```

Then require the `pr-title` check in the `main` branch protection rules. An
agent (or human) that opens a PR titled `Update stuff` can no longer merge it.

### 5. Skip CI for documentation-only changes

Gate CI and unstable builds on code changes, so pushes and pull requests that
touch only `docs/**` or root-level `*.md` skip them. Put this job first, then
gate each entry job on it. Jobs that need a gated job skip with it. Tag pushes
and manual runs always run.

```yaml
jobs:
  changes:
    runs-on: ubuntu-latest
    timeout-minutes: 5
    permissions:
      contents: read
      pull-requests: read
    outputs:
      code: ${{ steps.gate.outputs.code }}
    steps:
      - id: gate
        uses: loopthread/workflows/.github/actions/code-changed@main

  web:
    needs: changes
    if: needs.changes.outputs.code == 'true'
    # ...
```

Required checks need an aggregate job. A skipped matrix job reports under its
base name, so a required check named per matrix entry never reports on a
docs-only change. Add a `ci` job that needs every CI job, runs with
`if: always()`, and fails only on `failure` or `cancelled`, and make `ci` the
required check.
