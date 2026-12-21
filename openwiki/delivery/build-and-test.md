---
type: Delivery Reference
title: Build and test
description: The two npm scripts (build and test) in psd-standards-canary, the single node:test unit test, why the test script must pass a quoted glob to node --test rather than a directory, and the narrow commands to validate changes.
tags: [build, test, node-test, npm-scripts, ci]
openwiki:
  roles: [delivery, testing]
  change_kinds: [test-script, build-script, node-test]
  source_paths: [package.json, test/canary.test.js]
  symbols: [scripts.build, scripts.test, the canary sings]
  test_paths: [test/canary.test.js]
  invariants: ["The test script must pass a quoted glob to node --test; passing the test/ directory is not a supported form.", "The build script performs no compilation and only prints build ok.", "There are no dependencies, so no install step is required."]
  validation_commands: ["node --test test/canary.test.js", "node --test \"test/**/*.test.js\"", "node -e \"console.log('build ok')\""]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-21T08:12:55.313Z
sources:
  - id: openwiki-source-79b37831c9c81206da1d88ec
    resource: repo://.github/dependabot.yml
  - id: openwiki-source-e63bde7e93caef957f70314b
    resource: repo://.github/workflows/psd-ci.yml
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-eaf7e320f072b6a34ace8604
    resource: repo://test/canary.test.js
generated: { by: "openwiki/0.9.0", at: "2026-12-21T08:12:55.313Z" }
---

# Build and test

The repository has no compiled output and no runtime code. Its delivery surface is two scripts in `package.json` and one unit test. They are the only checks this repository defines locally. The CI caller in `.github/workflows/psd-ci.yml` triggers only on `pull_request` and delegates its single `psd-ci` job to `PSD401/.github/.github/workflows/reusable-psd-ci.yml`, pinned to commit `c911a6a7e23f5a9fa4673576f164b7b6f2149ffd` (tagged `v1.27.0`). That reusable workflow lives in another repository, and its internal commands are not defined here, so this page does not describe what the reusable job runs beyond the caller. For how CI invokes the repository, see [CI workflows](ci-workflows.md).

## Scripts

| Script | Command | Behavior |
|---|---|---|
| `build` | `node -e "console.log('build ok')"` | Prints `build ok` and exits 0. Nothing is compiled or bundled. |
| `test` | `node --test "test/**/*.test.js"` | Runs every file matching `test/**/*.test.js` with the Node built-in test runner. |

The `test` glob is quoted so that Node expands it rather than the shell. Passing the directory `test/` directly is not a supported form: `node --test test/` treats the directory as a module path and fails with `Cannot find module '.../test'`, reported as a failing test named `test`. Keep the glob form when editing the script.

## Test suite

- `test/canary.test.js` contains one case, `the canary sings`, which asserts `1 + 1` strictly equals `2`. It uses `test` from `node:test` and `node:assert`.
- The suite has no fixtures, mocks, or external services. Adding a test means adding a `*.test.js` file under `test/`; the glob in the `test` script picks it up without any configuration change.

## Validation for changes

Use the narrowest command that covers the change:

1. Changing a single test: `node --test test/canary.test.js`.
2. Changing test discovery or the `test` script: `node --test "test/**/*.test.js"` (this is exactly what `npm test` runs).
3. Changing the `build` script: `node -e "console.log('build ok')"`.

If `npm` is unavailable in the environment, run the underlying commands above directly.

## Scope boundaries

- The package has zero JavaScript dependencies, so no install step is needed and there is no lockfile to maintain. `package.json` declares no `dependencies` or `devDependencies`. Do not add a lockfile or dependency casually. The Dependabot configuration currently covers only the `github-actions` ecosystem; comments in `.github/dependabot.yml` say a `bun` entry should be added together with the first real JavaScript dependency. See [Dependency updates](../operations/dependency-updates.md).

## Related

- [Architecture overview](../architecture/overview.md) for how the scripts fit the repository.
- [CI workflows](ci-workflows.md) for which events trigger the reusable checks.
- [Quickstart](../quickstart.md) for getting started with the repository.
