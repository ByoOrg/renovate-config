# Shared Renovate config

[`default.json`](default.json) holds the [Renovate](https://docs.renovatebot.com/) policy that all ByoOrg repositories share:

- Uses Renovate's recommended defaults (`config:recommended`).
- Automerges minor, patch, digest, and pin updates once the checks pass. All other update types, such as major updates, need a manual merge unless a repository overrides this.
- Lets Renovate merge instead of GitHub, because Renovate also waits for checks in repositories without required status checks.

## Usage

Extend the preset in the repository's `renovate.json`:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["local>ByoOrg/renovate-config"]
}
```

Settings in that file override the preset. Repositories that require status checks on `main` can set `"platformAutomerge": true` to merge through GitHub as soon as the checks pass.

## Changes

A change on `main` applies to every repository on its next Renovate run. CI validates the config on each pull request.

This repository is public because public repositories cannot extend a private preset. Never add secrets to it.
