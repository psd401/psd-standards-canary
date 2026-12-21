---
type: Architecture Overview
title: psd-standards-canary architecture overview
description: What the psd-standards-canary repository is for, its components (package scripts, one unit test, five caller workflow files with six caller jobs, Dependabot config with its cooldown exclusion, LICENSE, generated OpenWiki pages), how they delegate to PSD401/.github reusable workflows at the pinned versions, and where the boundary with org-level enforcement settings lies.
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
    at: 2026-12-21T08:12:55.313Z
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
generated: { by: "openwiki/0.9.0", at: "2026-12-21T08:12:55.313Z" }
---

# psd-standards-canary architecture overview

`psd-standards-canary` is a throwaway, public repository from PSD401 (Peninsula School District). Its README states it exists to **test the PSD401 enforcement stack**: rulesets, required checks, secret scanning, and Actions policy. Nothing here is real product code, and the repository is expected to be broken on purpose. The committed code is deliberately minimal so that failures in CI or policy checks can be attributed to the enforcement setup, not to application logic.

## Components

| Component | Source | Responsibility |
|---|---|---|
| Package manifest | `package.json` | Private package (`"private": true`, L4) with no `dependencies` or `devDependencies` keys. Defines the `build` and `test` scripts (L6-L9). See [Build and test](../delivery/build-and-test.md). |
| Unit test | `test/canary.test.js` | One `node:test` case, `the canary sings` (L3-L5), asserting `1 + 1 === 2`. It is the only executable test in the repository. |
| PR CI caller | `.github/workflows/psd-ci.yml` | Runs on `pull_request` only (L2-L4; the comment at L3 explains that a check does not re-run after merge). Delegates to `PSD401/.github` `reusable-psd-ci.yml`, pinned to `c911a6a…` (`# v1.27.0`, L10). See [CI workflows](../delivery/ci-workflows.md). |
| Security scan caller | `.github/workflows/security-scan.yml` | Runs on `pull_request`, on `push` to `main`, on a weekly cron (`0 9 * * 1`), and on `workflow_dispatch` (L2-L8). Workflow-level `contents: read` (L10-L11); no secrets are forwarded. Delegates to `reusable-security-scan.yml`, pinned to `c911a6a…` (`# v1.27.0`, L17). See [CI workflows](../delivery/ci-workflows.md). |
| OpenWiki update caller | `.github/workflows/openwiki-update.yml` | Runs on a weekly cron (`0 8 * * 1`, L6-L7) and on `workflow_dispatch` (L3); it has no `push` trigger, and the comment at L4-L5 says the reusable skips push runs unless `run_on_push: true` is passed. Grants `contents: write` and `pull-requests: write` (L17-L19), sets `base_branch: main` (L22), and passes only `BEDROCK_API_KEY` and `PSD_AUTOMATION_APP_PRIVATE_KEY` by name (L23-L25). A concurrency group `openwiki` with `cancel-in-progress: true` (L11-L13) keeps only the newest run. Delegates to `reusable-openwiki.yml`, pinned to `c911a6a…` (`# v1.27.0`, L20). See [OpenWiki maintenance](../operations/openwiki-maintenance.md) and [CI workflows](../delivery/ci-workflows.md). |
| Claude review callers | `.github/workflows/claude-review.yml` | Two jobs in one file. `claude-review` (L6-L17) runs on `pull_request` types `opened`, `synchronize`, `ready_for_review`, and `reopened` (L3-L4), skips `dependabot[bot]` actors (L14), requests `id-token: write` (L11), and passes only `BEDROCK_API_KEY` by name (L16-L17, not `secrets: inherit`). It delegates to `reusable-claude-review.yml` pinned to `35a8234…` (`# v1.24.0`, L15), the only job in the repository on that release. `claude-review-dependabot` (L22-L26) is named `claude-review`, so it reports the same required context, and calls a no-op `reusable-claude-review-skip.yml` for Dependabot pull requests, pinned to `c911a6a…` (`# v1.27.0`, L26). See [CI workflows](../delivery/ci-workflows.md). |
| Dependabot auto-merge caller | `.github/workflows/dependabot-auto-merge.yml` | Runs on `pull_request` (L7) and acts only when the author is `dependabot[bot]` (L11). Top-level `permissions: {}` (L8); the job holds `contents: write` and `pull-requests: write` (L12-L14). Calls `reusable-dependabot-auto-merge.yml` pinned to `c911a6a…` (`# v1.27.0`, L15) with `merge_method: squash` and `psd_reusable_pins: true` (L16-L18). The header comment (L1-L5) states the intended policy (patch-only development-dependency updates and patch or minor bumps of the shared workflows); the reusable's behavior is unverified here. See [CI workflows](../delivery/ci-workflows.md#callers) and [Dependency updates](../operations/dependency-updates.md). |
| Dependabot config | `.github/dependabot.yml` | Weekly `github-actions` updates for directory `/` (L12-L15). Default cooldown of 7 days (L17-L18). The `PSD401/.github/*` pattern is excluded from the cooldown (L22-L23), so the org's own reusable pins are not held back; third-party actions keep the cooldown. No `bun` ecosystem entry; the comments at L6-L9 explain why. See [Dependency updates](../operations/dependency-updates.md). |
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
    R1["reusable-psd-ci.yml c911a6a v1.27.0"]
    R2["reusable-security-scan.yml c911a6a v1.27.0"]
    R3["reusable-openwiki.yml c911a6a v1.27.0"]
    R4["reusable-claude-review.yml 35a8234 v1.24.0"]
    R5["reusable-claude-review-skip.yml c911a6a v1.27.0"]
    R6["reusable-dependabot-auto-merge.yml c911a6a v1.27.0"]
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

- All `uses:` references in the callers are pinned to full commit SHAs with a trailing version comment. Five references pin `c911a6a…` (`# v1.27.0`): psd-ci, security-scan, openwiki-update, dependabot-auto-merge, and the Dependabot-only skip job in `claude-review.yml`. One reference pins `35a8234…` (`# v1.24.0`): the main `claude-review` job. The mechanism and its rationale are described in [SHA-pinned reusable workflows](../concepts/sha-pinned-reusable-workflows.md) and [CI workflows](../delivery/ci-workflows.md#callers).
- Because of this split, two PSD401/.github releases are in use across the callers. Reviewers who compare behavior across callers should check the pin on each job rather than assume one version.
- The main `claude-review` job excludes Dependabot actors because a Dependabot-triggered caller cannot grant `id-token: write` to the reusable, which fails as `startup_failure` (comment at L12-L13). The reusable also self-guards against this, per the same comment.
- The reusable workflows' contents are not in this repository, so what they run against this code is an evidence gap; see [CI workflows](../delivery/ci-workflows.md) for what the callers do and do not show.
- CI execution depends on the package scripts. The only local checks are `npm test` (`node --test "test/**/*.test.js"`) and `npm run build` (`node -e "console.log('build ok')"`); see [Build and test](../delivery/build-and-test.md).
- The OpenWiki workflow writes into `openwiki/` on `main` through the org reusable. Its schedule and manual dispatch are the only triggers; a regeneration is not started by pushes.
- Dependabot watches the workflow files, so action version bumps arrive as pull requests that run the same caller workflows. The Dependabot auto-merge caller acts only on those pull requests, and the Claude review caller's second job supplies the `claude-review` check for them. The Dependabot policy is in [Dependency updates](../operations/dependency-updates.md), and the caller-level behavior is in [CI workflows](../delivery/ci-workflows.md#dependabot-auto-merge-scope). The end-to-end path from update to merge is described in [Dependabot pull request lifecycle](../workflows/dependabot-pull-request-lifecycle.md).

## Enforcement timeline

`FLIP-LOG.md` is the only record in the repository of enforcement changes. Its single entry (L1) says the `psd-standard` and `psd-production` rulesets were turned active on 2026-12-08 and that the pull request containing that entry is the flip-day canary. The entry does not name the `psd-vendor-fork` or `psd-vendor-fork-production` rulesets; any statement about those is unverified from this repository.

## Enforcement boundary

- Rulesets and required status checks are configured in GitHub settings, not in these files. This repository exposes only the workflow files and the check names they report (for example, the `claude-review` context that the two jobs share). Whether those names are required, and on which branches, is decided outside this checkout.
- Reusable workflow internals are outside this checkout and unverified here. The reusable workflows in `PSD401/.github` that the callers invoke, including their steps, scanners, review behavior, and auto-merge logic, are not in this repository.

## Dependency and runtime posture

- The repository has no application logic and no runtime or dev dependencies. `package.json` declares no `dependencies` or `devDependencies`, and no lockfile is committed. The `bun` Dependabot ecosystem is deliberately absent because bun will not write a lockfile for a dependency-free `package.json`.
- Tests and build use only Node built-ins (`node:test`, `node:assert`) and `node -e`. See [Build and test](../delivery/build-and-test.md).

## Out of scope for this repository

- Org enforcement settings are outside this checkout and unverified here. Branch rulesets, required status checks, secret scanning, and Actions policy are configured at the organization or repository settings level, not in files here. This wiki can only describe what the repository exposes to them.
- Reusable workflow internals are outside this checkout and unverified here, as described under the enforcement boundary above.
- Application behavior: there is none. The `build` script only prints `build ok`.

## Related pages

- [Quickstart](../quickstart.md) for task routing.
- [Build and test](../delivery/build-and-test.md) for the scripts and the test suite.
- [CI workflows](../delivery/ci-workflows.md) for triggers, permissions, and reusable-workflow delegation.
- [SHA-pinned reusable workflows](../concepts/sha-pinned-reusable-workflows.md) for how the pins work.
- [OpenWiki maintenance](../operations/openwiki-maintenance.md) for how this wiki is regenerated.
- [Dependency updates](../operations/dependency-updates.md) for Dependabot policy.
- [Dependabot pull request lifecycle](../workflows/dependabot-pull-request-lifecycle.md) for the update-to-merge path.
