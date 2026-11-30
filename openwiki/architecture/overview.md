---
type: Architecture Overview
title: psd-standards-canary architecture overview
description: What the psd-standards-canary repository is for, its components (package scripts, one unit test, five caller workflow files with six caller jobs, Dependabot config, LICENSE, generated OpenWiki pages), and how they relate to PSD401 org-level reusable workflows and enforcement settings.
tags: [architecture, canary, enforcement, ci, openwiki]
openwiki:
  roles: [architecture, repository]
  change_kinds: [repository-layout, enforcement-testing]
  source_paths: [README.md, package.json, test/canary.test.js, .github/workflows/psd-ci.yml, .github/workflows/security-scan.yml, .github/workflows/openwiki-update.yml, .github/workflows/claude-review.yml, .github/workflows/dependabot-auto-merge.yml, .github/dependabot.yml, LICENSE]
  symbols: [scripts.build, scripts.test]
  test_paths: [test/canary.test.js]
  invariants: ["The repository has zero JavaScript dependencies and no lockfile.", "Code in this repository exists to exercise PSD401 enforcement; intentional breakage is in scope."]
  validation_commands: ["node --test \"test/**/*.test.js\"", "node -e \"console.log('build ok')\""]
verified:
  - by: openwiki/0.9.0
    at: 2026-11-30T08:14:49.957Z
sources:
  - id: openwiki-source-79b37831c9c81206da1d88ec
    resource: repo://.github/dependabot.yml
  - id: openwiki-source-a2f4abc06f837a45024baadd
    resource: repo://.github/workflows/claude-review.yml
  - id: openwiki-source-0767dcdcf3570ba72e794f9b
    resource: repo://.github/workflows/dependabot-auto-merge.yml
  - id: openwiki-source-6d4b4e707b8d60b6ccfa3425
    resource: repo://.github/workflows/openwiki-update.yml
  - id: openwiki-source-e63bde7e93caef957f70314b
    resource: repo://.github/workflows/psd-ci.yml
  - id: openwiki-source-2ec11422580d5c42b11b6396
    resource: repo://.github/workflows/security-scan.yml
  - id: openwiki-source-47d02fca3524898d5aae2b3b
    resource: repo://LICENSE
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-eaf7e320f072b6a34ace8604
    resource: repo://test/canary.test.js
generated: { by: "openwiki/0.9.0", at: "2026-11-30T08:14:49.957Z" }
---

# psd-standards-canary architecture overview

`psd-standards-canary` is a throwaway, public repository from PSD401 (Peninsula School District). Its README states it exists to **test the PSD401 enforcement stack**: rulesets, required checks, secret scanning, and Actions policy. Nothing here is real product code, and the repository is expected to be broken on purpose. The committed code is deliberately minimal so that failures in CI or policy checks can be attributed to the enforcement setup, not to application logic.

## Components

| Component | Source | Responsibility |
|---|---|---|
| Package manifest | `package.json` | Private package (`"private": true`) with no `dependencies` or `devDependencies` keys. Defines the `build` and `test` scripts. See [Build and test](../delivery/build-and-test.md). |
| Unit test | `test/canary.test.js` | One `node:test` case, `the canary sings`, asserting `1 + 1 === 2`. It is the only executable test. |
| PR CI caller | `.github/workflows/psd-ci.yml` | Runs on `pull_request` only (not on pushes to `main`, so a check does not re-run after merge). Delegates to `PSD401/.github` `reusable-psd-ci.yml`, pinned to `v1.22.4`. See [CI workflows](../delivery/ci-workflows.md). |
| Security scan caller | `.github/workflows/security-scan.yml` | Runs on `pull_request`, on `push` to `main`, on a weekly cron (`0 9 * * 1`), and on `workflow_dispatch`. Workflow-level `contents: read`; no secrets are forwarded. Delegates to `reusable-security-scan.yml`, pinned to `v1.22.4`. See [CI workflows](../delivery/ci-workflows.md). |
| OpenWiki update caller | `.github/workflows/openwiki-update.yml` | Runs on a weekly cron (`0 8 * * 1`) and on `workflow_dispatch`; it has no `push` trigger. Grants `contents: write` and `pull-requests: write`, sets `base_branch: main`, and passes only `BEDROCK_API_KEY` and `PSD_AUTOMATION_APP_PRIVATE_KEY` by name. A concurrency group `openwiki` with `cancel-in-progress: true` keeps only the newest run. Delegates to `reusable-openwiki.yml`, pinned to `v1.22.4`. See [OpenWiki maintenance](../operations/openwiki-maintenance.md) and [CI workflows](../delivery/ci-workflows.md). |
| Claude review callers | `.github/workflows/claude-review.yml` | Two jobs in one file. `claude-review` runs on `pull_request` types `opened`, `synchronize`, `ready_for_review`, and `reopened`, skips `dependabot[bot]` actors, requests `id-token: write`, and passes only `BEDROCK_API_KEY` by name (not `secrets: inherit`). `claude-review-dependabot` has the same check name `claude-review` and calls a no-op `reusable-claude-review-skip.yml` for Dependabot pull requests so that the required context still reports. Both are pinned to `v1.22.4`. See [CI workflows](../delivery/ci-workflows.md). |
<!-- openwiki: broken internal link [../workflows/dependabot-pull-request-lifecycle.md] file "../workflows/dependabot-pull-request-lifecycle.md" does not exist. Fix the href or restore the target, then delete this comment. -->
| Dependabot auto-merge caller | `.github/workflows/dependabot-auto-merge.yml` | Runs on `pull_request` and acts only when the author is `dependabot[bot]`. Calls `reusable-dependabot-auto-merge.yml` pinned to `v1.23.0` (SHA `fee7c33…`) with `merge_method: squash` and `psd_reusable_pins: true`. Holds `contents: write` and `pull-requests: write`; top-level `permissions: {}`. See [CI workflows](../delivery/ci-workflows.md#callers) and [Dependabot pull-request lifecycle](../workflows/dependabot-pull-request-lifecycle.md). |
| Dependabot config | `.github/dependabot.yml` | Weekly `github-actions` updates only, for directory `/`. No `bun` ecosystem entry. See [Dependency updates](../operations/dependency-updates.md). |
| License | `LICENSE` | MIT License, copyright PSD401 (2026). It is the only licensing artifact in the repository; there is no license-check workflow. |
| Generated wiki | `openwiki/` | Generated documentation (this knowledge base). Not hand-maintained; see [OpenWiki maintenance](../operations/openwiki-maintenance.md). |

The repository contains five workflow files that declare six caller jobs. Every caller job delegates to a reusable workflow in `PSD401/.github`; none carries build, scan, review, or merge logic of its own.

## How the pieces relate

- All `uses:` references in the callers are pinned to full commit SHAs with a trailing version comment. Five jobs pin the `v1.22.4` release (SHA `bf041d7…`), and the Dependabot auto-merge caller pins `v1.23.0` (SHA `fee7c33…`). The mechanism and its rationale are described in [SHA-pinned reusable workflows](../concepts/sha-pinned-reusable-workflows.md) and [CI workflows](../delivery/ci-workflows.md#callers).
- The reusable workflows' contents are not in this repository, so what they run against this code is an evidence gap; see [CI workflows](../delivery/ci-workflows.md) for what the callers do and do not show.
- CI execution depends on the package scripts. The only local checks are `npm test` (`node --test "test/**/*.test.js"`) and `npm run build` (`node -e "console.log('build ok')"`); see [Build and test](../delivery/build-and-test.md).
- The OpenWiki workflow writes into `openwiki/` on `main` through the org reusable. Its schedule is the only automatic trigger; a regeneration is not started by pushes.
<!-- openwiki: broken internal link [../workflows/dependabot-pull-request-lifecycle.md] file "../workflows/dependabot-pull-request-lifecycle.md" does not exist. Fix the href or restore the target, then delete this comment. -->
- Dependabot watches the workflow files, so action version bumps arrive as pull requests that run the same caller workflows. The Dependabot auto-merge caller acts only on those pull requests, and the Claude review caller's second job supplies the `claude-review` check for them. The full sequence is in [Dependabot pull-request lifecycle](../workflows/dependabot-pull-request-lifecycle.md) and [Dependency updates](../operations/dependency-updates.md).

## Dependency and runtime posture

- The repository has no application logic and no runtime or dev dependencies. `package.json` declares no `dependencies` or `devDependencies`, and no lockfile is committed. The `bun` Dependabot ecosystem is deliberately absent because bun will not write a lockfile for a dependency-free `package.json`.
- Tests and build use only Node built-ins (`node:test`, `node:assert`) and `node -e`. See [Build and test](../delivery/build-and-test.md).

## Out of scope for this repository

- Branch rulesets, required status checks, secret scanning, and Actions policy are configured at the organization or repository settings level, not in files here. This wiki can only describe what the repository exposes to them.
- The reusable workflows in `PSD401/.github` that the callers invoke, and their behavior, are outside this repository.
- Application behavior: there is none. The `build` script only prints `build ok`.

## Related pages

- [Quickstart](../quickstart.md) for task routing.
- [Build and test](../delivery/build-and-test.md) for the scripts and the test suite.
- [CI workflows](../delivery/ci-workflows.md) for triggers, permissions, and reusable-workflow delegation.
- [SHA-pinned reusable workflows](../concepts/sha-pinned-reusable-workflows.md) for how the pins work.
<!-- openwiki: broken internal link [../workflows/dependabot-pull-request-lifecycle.md] file "../workflows/dependabot-pull-request-lifecycle.md" does not exist. Fix the href or restore the target, then delete this comment. -->
- [Dependabot pull-request lifecycle](../workflows/dependabot-pull-request-lifecycle.md) for how Dependabot pull requests move through the callers.
- [OpenWiki maintenance](../operations/openwiki-maintenance.md) for how this wiki is regenerated.
- [Dependency updates](../operations/dependency-updates.md) for Dependabot policy.
