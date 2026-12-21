---
type: workflow
title: Dependabot pull request lifecycle
description: Cross-system workflow for how a Dependabot pull request moves through the CI caller, the claude-review skip shim that supplies the claude-review required context, and the Dependabot auto-merge caller, and where a person must still act. Covers actor guards, permissions, pins, and the ruleset activation of 2026-12-08, with merge gating enforced outside this repository.
tags: [dependabot, pull-requests, auto-merge, required-checks, claude-review, github-actions, rulesets, workflow]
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
  - id: openwiki-source-e63bde7e93caef957f70314b
    resource: repo://.github/workflows/psd-ci.yml
  - id: openwiki-source-2ec11422580d5c42b11b6396
    resource: repo://.github/workflows/security-scan.yml
  - id: openwiki-source-d6676c9d0a524b81348a3267
    resource: repo://FLIP-LOG.md
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
generated: { by: "openwiki/0.9.0", at: "2026-12-21T08:12:55.313Z" }
---

# Dependabot pull request lifecycle

This page follows a pull request opened by `dependabot[bot]` through the three caller workflows in `.github/workflows/` that react to it: the CI caller, the Claude Review workflow with its Dependabot skip shim, and the Dependabot auto-merge caller. It explains which checks run, which one supplies the `claude-review` required context, when GitHub may merge without a person, and where a person must still act.

Each job here is a thin caller. The work itself (CI, scanning, the no-op review, and the auto-merge decision) runs in reusable workflows in `PSD401/.github`, which are not in this checkout. The merge gate itself, the org rulesets, is also configured outside this repository. Read this page as a description of what the callers declare, plus the stated intent in their comments.

For the pinning rule that controls which reusable release runs, see [SHA-pinned reusable workflows](../concepts/sha-pinned-reusable-workflows.md). For the full caller inventory, see [CI and automation workflows](../delivery/ci-workflows.md). For the Dependabot policy, see [Dependency updates](../operations/dependency-updates.md).

## Where Dependabot pull requests come from

`.github/dependabot.yml` declares a single update entry: `package-ecosystem: github-actions`, `directory: /`, `schedule.interval: weekly`. The repository has no npm dependencies, and the bun entry is intentionally absent. In practice a Dependabot pull request in this repository changes a `uses:` pin under `.github/workflows/`. The same file sets a 7-day `cooldown` (`default-days: 7`) on that entry and excludes `PSD401/.github/*` from it, so bumps to the org's own reusable workflows are proposed without waiting out the cooldown, while other action bumps wait 7 days. Whether Dependabot actually opens these pull requests cannot be checked locally; it requires the repository's Dependabot activity in GitHub.

## Components

| Caller (file, job) | Runs for | Guard | Reusable target | Role in the lifecycle |
|---|---|---|---|---|
| `psd-ci.yml`, job `psd-ci` | every `pull_request` | none | `reusable-psd-ci.yml` | CI check on the Dependabot pull request |
| `security-scan.yml`, job `security-scan` | every `pull_request` | none | `reusable-security-scan.yml` | scan check on the Dependabot pull request |
| `claude-review.yml`, job `claude-review` | `pull_request` types `opened`, `synchronize`, `ready_for_review`, `reopened` | `github.actor != 'dependabot[bot]'` | `reusable-claude-review.yml` | real AI review; skipped for Dependabot |
| `claude-review.yml`, job `claude-review-dependabot` (named `claude-review`) | same `pull_request` types | `github.actor == 'dependabot[bot]'` | `reusable-claude-review-skip.yml` | no-op that reports the `claude-review` context |
| `dependabot-auto-merge.yml`, job `auto-merge` | every `pull_request` event | `github.event.pull_request.user.login == 'dependabot[bot]'` | `reusable-dependabot-auto-merge.yml` | enables squash auto-merge when the reusable deems the pull request eligible |

The pins differ by caller. `psd-ci.yml`, `security-scan.yml`, `dependabot-auto-merge.yml` and the skip shim all pin `c911a6a7…` (`# v1.27.0`). The main Claude review job alone pins `35a8234b…` (`# v1.24.0`). Each `uses:` line pins independently, so a Dependabot bump to one caller does not move the others.

## Lifecycle

```mermaid
flowchart TD
  PR["Dependabot opens or updates a pull request"] --> CI["psd-ci caller runs reusable CI"]
  PR --> SS["security-scan caller runs reusable scan"]
  PR --> MAIN{"github.actor is dependabot[bot]"}
  MAIN -- "no" --> REV["Main claude-review job runs reusable review"]
  MAIN -- "yes" --> SKIP["Main claude-review job skipped by if guard"]
  SKIP --> SHIM["claude-review-dependabot job named claude-review calls no-op skip reusable"]
  PR --> AM{"PR author is dependabot[bot]"}
  AM -- "no" --> NONE["Auto-merge job skipped for human pull requests"]
  AM -- "yes" --> RAM["Auto-merge reusable decides eligibility"]
  RAM -- "eligible" --> SQ["Auto-merge enabled with squash method"]
  RAM -- "not eligible" --> HUM["A person reviews, merges, or closes"]
  SQ --> CHK["Required checks pass including claude-review"]
  SHIM --> CHK
  CI --> CHK
  SS --> CHK
  CHK --> GATE["Merge gated by org rulesets enforced outside this repository"]
```

Caption: decision flow for one Dependabot pull request across the three callers. Eligibility and ruleset enforcement are decided outside this repository.

```mermaid
sequenceDiagram
  participant DB as Dependabot
  participant GA as GitHub Actions
  participant RU as PSD401 reusables
  participant RS as Org rulesets
  DB->>GA: Pull request with a uses pin bump
  GA->>RU: psd-ci and security-scan callers run
  GA->>RU: claude-review-dependabot calls skip reusable
  GA->>RU: auto-merge caller calls auto-merge reusable
  RU-->>GA: Auto-merge enabled if eligible
  GA->>RS: Check results for CI and claude-review contexts
  RS-->>GA: Merge allowed once required contexts pass
```

Caption: the order in which the callers fire and what each hands off. The reusable workflows and the ruleset decision are outside this checkout.

## Step by step

1. **Triggers fan out.** A Dependabot pull request fires every `pull_request` caller. `psd-ci` and `security-scan` have no actor guard, so their checks run on Dependabot pull requests like any other pull request.
2. **The main Claude review job is skipped for Dependabot.** The main job `claude-review` carries `if: github.actor != 'dependabot[bot]'`. The file comment says a Dependabot-triggered caller cannot grant `id-token: write` to the reusable, which fails at startup (`startup_failure`). The reusable also self-guards, according to the same comment.
3. **The skip shim supplies the required context.** The job `claude-review-dependabot` has `name: claude-review`, `permissions: {}`, runs only for `dependabot[bot]`, and calls the no-op `reusable-claude-review-skip.yml`. The comment says production repositories require a `claude-review / claude-review` check, while the skipped main job reports only `claude-review`. So the shim makes that context report on Dependabot pull requests without reviewing them. Changing either job's `name` breaks this mapping.
4. **Auto-merge is requested, not decided, by the caller.** The job `auto-merge` runs only when the pull request author login is `dependabot[bot]`. It has top-level `permissions: {}`, grants `contents: write` and `pull-requests: write` on the job only, declares no secrets, and passes `merge_method: squash` and `psd_reusable_pins: true` to the reusable pinned at `c911a6a7…` (`# v1.27.0`). The caller does not check semantic version or dependency type itself.
5. **Eligibility is defined outside the caller, and its logic is unverified.** The file header says the reusable enables auto-merge only when every update is a patch to a development dependency, or a patch or minor bump of the shared `PSD401/.github` workflows, citing `standards/04-security.md` rule 4. The eligibility logic inside the reusable is unverified here: the reusable is not in this checkout, so the header comment is the only stated scope. This repository has no npm dependencies, so the development-dependency branch of the rule cannot be exercised in this checkout.
6. **GitHub merges only after required checks pass.** Per the header, GitHub merges an eligible pull request once required checks pass. Every other pull request waits for a person.
7. **Merge gating is external.** `FLIP-LOG.md` records that the rulesets `psd-standard` and `psd-production` were turned active on 2026-12-08, and that the pull request which logged it was the flip-day canary. The rulesets, their required contexts, and their enforcement are configured in GitHub organization settings and are not visible in this repository.

## Where a person must act

- **Ineligible pull requests.** Any Dependabot pull request the reusable does not auto-merge waits for a person to review, merge, or close it. The auto-merge caller does nothing further for it.
- **Failing required checks.** If CI, the security scan, or the `claude-review` context fails or is missing, auto-merge cannot complete and a person must investigate. The shim reports success without reviewing, so it does not indicate that the change was reviewed.
- **No AI review on Dependabot pull requests.** The real Claude review never runs for `dependabot[bot]` actors, so review of a Dependabot change comes only from the reusable's eligibility decision and from the people who look at it.
- **Changes to the guards, job names, or permissions.** Each guard and name is load-bearing (see below). Altering one should be verified with a pull request run, since no local runner exists.

## Invariants and failure modes

- **Actor guards are complementary for Claude review.** Exactly one claude-review job runs for each actor: the main job for other actors and the shim for `dependabot[bot]`. Removing the main job's `if` guard makes Dependabot runs fail at startup, per the file comment. Removing the shim leaves the required `claude-review` context unreported on Dependabot pull requests.
- **Job names are part of the contract.** The shim's `name: claude-review` must keep matching the required context. Renaming the main job or the shim breaks the required-check mapping that the comment describes.
- **Two different actor fields gate the two jobs.** The Claude review guards use `github.actor`, while the auto-merge guard uses `github.event.pull_request.user.login`. They normally refer to the same Dependabot identity, but the auto-merge guard keys on the pull request author, so the two fields should not be merged into one expression without checking both behaviors.
- **Auto-merge has no event-type filter.** Its trigger is bare `pull_request`, so the job is evaluated for every pull request event and only the actor guard limits it to Dependabot.
- **Auto-merge scope is set outside this repository.** A change to the scope of automatic merging is made in the reusable at its pinned release, not in this repository. Pins are per line: the auto-merge caller and the skip shim currently share `v1.27.0`, while the main Claude review job remains on `v1.24.0`, so a release bump must be applied to each line deliberately.
- **Permissions are written to the job, not the workflow.** Both auto-merge write permissions and the shim's empty permissions are job-level. The top-level `permissions: {}` in `dependabot-auto-merge.yml` removes the default scope for the whole workflow, so the write grants are only the ones declared on the job.

## Verification

No local test covers this lifecycle. The package scripts are `build` and `test`, and the test suite does not read workflow files. The only local check is `git diff --check -- .github/workflows`. Behavior is confirmed by an actual Dependabot pull request run in GitHub Actions and by the required-check status shown on it. Confirming merge gating also requires the organization ruleset configuration, which this repository does not contain.

## Related

- [Quickstart](../quickstart.md) for the wiki entry point that links here.
- [CI and automation workflows](../delivery/ci-workflows.md) for the full caller inventory, triggers, and permissions.
- [SHA-pinned reusable workflows](../concepts/sha-pinned-reusable-workflows.md) for the pinning rule and how Dependabot bumps the pins.
- [Dependency updates](../operations/dependency-updates.md) for the Dependabot policy and the deliberate absence of a bun entry.
