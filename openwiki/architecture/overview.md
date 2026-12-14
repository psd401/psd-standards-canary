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
    at: 2026-12-14T08:14:57.969Z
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
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-d6676c9d0a524b81348a3267
    resource: repo://FLIP-LOG.md
  - id: openwiki-source-47d02fca3524898d5aae2b3b
    resource: repo://LICENSE
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-eaf7e320f072b6a34ace8604
    resource: repo://test/canary.test.js
generated: { by: "openwiki/0.9.0", at: "2026-12-14T08:14:57.969Z" }
---

# psd-standards-canary architecture overview

`psd-standards-canary` is a throwaway, public repository from PSD401 (Peninsula School District). Its README states it exists to **test the PSD401 enforcement stack**: rulesets, required checks, secret scanning, and Actions policy. Nothing here is real product code, and the repository is expected to be broken on purpose. The committed code is deliberately minimal so that failures in CI or policy checks can be attributed to the enforcement setup, not to application logic.

## Components

| Component | Source | Responsibility |
|---|---|---|
| Package manifest | `package.json` | Private package (`"private": true`) with no `dependencies` or `devDependencies` keys. Defines the `build` and `test` scripts. See [Build and test](../delivery/build-and-test.md). |
| Unit test | `test/canary.test.js` | One `node:test` case, `the canary sings`, asserting `1 + 1 === 2`. It is the only executable test. |
| PR CI caller | `.github/workflows/psd-ci.yml` | Runs on `pull_request` only (not on pushes to `main`, so a check does not re-run after merge). Delegates to `PSD401/.github` `reusable-psd-ci.yml`, pinned to `v1.24.0`. See [CI workflows](../delivery/ci-workflows.md). |
| Security scan caller | `.github/workflows/security-scan.yml` | Runs on `pull_request`, on `push` to `main`, on a weekly cron (`0 9 * * 1`), and on `workflow_dispatch`. Workflow-level `contents: read`; no secrets are forwarded. Delegates to `reusable-security-scan.yml`, pinned to `v1.24.0`. See [CI workflows](../delivery/ci-workflows.md). |
| OpenWiki update caller | `.github/workflows/openwiki-update.yml` | Runs on a weekly cron (`0 8 * * 1`) and on `workflow_dispatch`; it has no `push` trigger. Grants `contents: write` and `pull-requests: write`, sets `base_branch: main`, and passes only `BEDROCK_API_KEY` and `PSD_AUTOMATION_APP_PRIVATE_KEY` by name. A concurrency group `openwiki` with `cancel-in-progress: true` keeps only the newest run. Delegates to `reusable-openwiki.yml`, pinned to `v1.24.0`. See [OpenWiki maintenance](../operations/openwiki-maintenance.md) and [CI workflows](../delivery/ci-workflows.md). |
| Claude review callers | `.github/workflows/claude-review.yml` | Two jobs in one file. `claude-review` runs on `pull_request` types `opened`, `synchronize`, `ready_for_review`, and `reopened`, skips `dependabot[bot]` actors, requests `id-token: write`, and passes only `BEDROCK_API_KEY` by name (not `secrets: inherit`). It delegates to `reusable-claude-review.yml` pinned to `v1.24.0`. `claude-review-dependabot` has the same check name `claude-review` and calls a no-op `reusable-claude-review-skip.yml` for Dependabot pull requests, pinned to `v1.22.4`, so the required context still reports. See [CI workflows](../delivery/ci-workflows.md). |
| Dependabot auto-merge caller | `.github/workflows/dependabot-auto-merge.yml` | Runs on `pull_request` and acts only when the author is `dependabot[bot]`. Calls `reusable-dependabot-auto-merge.yml` pinned to `v1.24.0` (SHA `35a8234…`) with `merge_method: squash` and `psd_reusable_pins: true`. Holds `contents: write` and `pull-requests: write`; top-level `permissions: {}`. The file's header comment states the intended policy (patch-only development-dependency updates and patch or minor bumps of the shared workflows); the reusable's behavior is unverified here. See [CI workflows](../delivery/ci-workflows.md#callers) and [Dependency updates](../operations/dependency-updates.md). |
| Dependabot config | `.github/dependabot.yml` | Weekly `github-actions` updates only, for directory `/`. No `bun` ecosystem entry. See [Dependency updates](../operations/dependency-updates.md). |
| License | `LICENSE` | MIT License, copyright PSD401 (2026). It is the only licensing artifact in the repository; there is no license-check workflow. |
| Generated wiki | `openwiki/` | Generated documentation (this knowledge base). Not hand-maintained; see [OpenWiki maintenance](../operations/openwiki-maintenance.md). |

The repository contains five workflow files that declare six caller jobs. Every caller job delegates to a reusable workflow in `PSD401/.github`; none carries build, scan, review, or merge logic of its own.

The repository root also contains `AGENTS.md`. Its OpenWiki section describes `openwiki/` as an optional, just-in-time evidence index rather than required startup reading. It is agent guidance for working in the repository, not a runtime component of the canary.

## Component diagram

```mermaid
flowchart LR
  subgraph Repo["This repository: caller workflows"]
    CI["psd-ci.yml: pull_request"]
    SEC["security-scan.yml: PR, push to main, weekly, dispatch"]
    WIKI["openwiki-update.yml: weekly, dispatch"]
    REV["claude-review.yml: claude-review job"]
    REVD["claude-review.yml: claude-review-dependabot job"]
    AM["dependabot-auto-merge.yml: pull_request"]
  end
  subgraph Org["PSD401/.github: reusable workflows, not in this repo"]
    R1["reusable-psd-ci.yml v1.24.0"]
    R2["reusable-security-scan.yml v1.24.0"]
    R3["reusable-openwiki.yml v1.24.0"]
    R4["reusable-claude-review.yml v1.24.0"]
    R5["reusable-claude-review-skip.yml v1.22.4"]
    R6["reusable-dependabot-auto-merge.yml v1.24.0"]
  end
  ORG["Org rulesets and required checks, configured outside this repo"]
  CI --> R1
  SEC --> R2
  WIKI --> R3
  REV --> R4
  REVD --> R5
  AM --> R6
  ORG -.-> CI
```

The diagram shows which caller job invokes which external reusable workflow. Callers are the only files in this repository that the diagram covers; the reusable targets and the org settings are outside this checkout, so their internals are unverified here. The dashed edge marks that org rulesets and required checks govern these checks from outside the repository.

## How the pieces relate

- All `uses:` references in the callers are pinned to full commit SHAs with a trailing version comment. Most jobs pin the `v1.24.0` release (SHA `35a8234…`). The Dependabot-only skip job in `claude-review.yml` pins `v1.22.4` (SHA `bf041d7…`), and the Dependabot auto-merge caller also pins `v1.24.0`. The mechanism and its rationale are described in [SHA-pinned reusable workflows](../concepts/sha-pinned-reusable-workflows.md) and [CI workflows](../delivery/ci-workflows.md#callers).
- The reusable workflows' contents are not in this repository, so what they run against this code is an evidence gap; see [CI workflows](../delivery/ci-workflows.md) for what the callers do and do not show.
- CI execution depends on the package scripts. The only local checks are `npm test` (`node --test "test/**/*.test.js"`) and `npm run build` (`node -e "console.log('build ok')"`); see [Build and test](../delivery/build-and-test.md).
- The OpenWiki workflow writes into `openwiki/` on `main` through the org reusable. Its schedule and manual dispatch are the only triggers; a regeneration is not started by pushes.
- Dependabot watches the workflow files, so action version bumps arrive as pull requests that run the same caller workflows. The Dependabot auto-merge caller acts only on those pull requests, and the Claude review caller's second job supplies the `claude-review` check for them. The Dependabot policy is in [Dependency updates](../operations/dependency-updates.md), and the caller-level behavior is in [CI workflows](../delivery/ci-workflows.md#dependabot-auto-merge-scope). No separate end-to-end Dependabot lifecycle page exists in this wiki snapshot, so the full path from update to merge is not documented here as a single sequence.

## Enforcement timeline

`FLIP-LOG.md` is the only record in the repository of enforcement changes. Its single entry says the `psd-standard` and `psd-production` rulesets were turned active on 2026-12-08 and that the pull request containing that entry is the flip-day canary. The entry does not name the `psd-vendor-fork` or `psd-vendor-fork-production` rulesets; any statement about those is unverified from this repository.

## Dependency and runtime posture

- The repository has no application logic and no runtime or dev dependencies. `package.json` declares no `dependencies` or `devDependencies`, and no lockfile is committed. The `bun` Dependabot ecosystem is deliberately absent because bun will not write a lockfile for a dependency-free `package.json`.
- Tests and build use only Node built-ins (`node:test`, `node:assert`) and `node -e`. See [Build and test](../delivery/build-and-test.md).

## Out of scope for this repository

- Org enforcement settings are outside this checkout and unverified here. Branch rulesets, required status checks, secret scanning, and Actions policy are configured at the organization or repository settings level, not in files here. This wiki can only describe what the repository exposes to them.
- Reusable workflow internals are outside this checkout and unverified here. The reusable workflows in `PSD401/.github` that the callers invoke, including their steps, scanners, review behavior, and auto-merge logic, are not in this repository.
- Application behavior: there is none. The `build` script only prints `build ok`.

## Related pages

- [Quickstart](../quickstart.md) for task routing.
- [Build and test](../delivery/build-and-test.md) for the scripts and the test suite.
- [CI workflows](../delivery/ci-workflows.md) for triggers, permissions, and reusable-workflow delegation.
- [SHA-pinned reusable workflows](../concepts/sha-pinned-reusable-workflows.md) for how the pins work.
- [OpenWiki maintenance](../operations/openwiki-maintenance.md) for how this wiki is regenerated.
- [Dependency updates](../operations/dependency-updates.md) for Dependabot policy.
