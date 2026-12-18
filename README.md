# Shared Renovate config

[`default.json`](default.json) holds the [Renovate](https://docs.renovatebot.com/) policy that all ByoOrg repositories share:

- Uses Renovate's recommended defaults (`config:recommended`).
- Automerges minor, patch, digest, and pin updates once the checks pass. All other update types, such as major updates, need a manual merge unless a repository overrides this.
- Merges through GitHub's native auto-merge. Renovate merges the PR itself in repositories that do not allow auto-merge.
- Pins GitHub Actions to commit SHAs.
- Titles every commit and PR `deps: …`.
- Waits 7 days before it updates npm packages. Security fixes skip the wait.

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

## Changes

A change on `main` applies to every repository on its next Renovate run. CI validates the config on each pull request.

This repository is public because public repositories cannot extend a private preset. Never add secrets to it.
