# Shared Renovate config

[`default.json`](default.json) holds the [Renovate](https://docs.renovatebot.com/) policy that all ByoOrg repositories share:

- Uses Renovate's recommended defaults (`config:recommended`).
- Turns off the Dependency Dashboard issue.
- Automerges minor, patch, digest, and pin updates once the checks pass. All other update types, such as major updates, need a manual merge unless a repository overrides this.
- Merges through GitHub's native auto-merge. Renovate merges the PR itself in repositories that do not allow auto-merge.
- Rebases PRs only when they conflict, so updates can merge without being tested together.
- Pins GitHub Actions to commit SHAs.
- Titles every commit and PR `deps: …`.
- Labels every PR `dependencies`.
- Waits 7 days before it updates npm packages. Security fixes skip the wait.
- Updates the `renovate/renovate` image once a week, early on Monday (UTC).

## Usage

Extend the preset in the repository's `renovate.json`:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["local>ByoOrg/renovate-config"]
}
```

Settings in that file override the preset.

Require status checks on `main` before enabling **Allow auto-merge** in a repository. Without required checks, GitHub can merge an update before CI finishes.

## Validation

Validate the repository's `renovate.json` with the shared workflow. Add `.github/workflows/renovate-config.yml`:

```yaml
name: Renovate config

on:
  push:
    branches: [main]
  pull_request:

permissions:
  contents: read

jobs:
  renovate-config:
    name: Renovate config
    uses: ByoOrg/renovate-config/.github/workflows/validate-renovate-config.yml@main
```

The job runs on `gandalf-light`. Public repositories must set `runner: ubuntu-latest` under `with`, because pull requests from forks must not run on self-hosted runners.

Keep `@main`. The preset does not pin this workflow, so every repository uses its current version.

## Changes

A change on `main` applies to every repository on its next Renovate run. CI validates the config on each pull request.

This repository is public because public repositories cannot extend a private preset. Never add secrets to it.
