---
type: Delivery Workflow
title: CI and automation workflows
description: Reference for the five GitHub Actions caller workflows in psd-standards-canary, covering triggers, permissions, concurrency, secret forwarding, the claude-review required-check shim, and the PSD401/.github reusable workflows each one delegates to.
tags: [ci, github-actions, reusable-workflows, triggers, permissions, secrets, concurrency, required-checks, claude-review, dependabot, auto-merge]
verified:
  - by: openwiki/0.9.0
    at: 2026-11-30T08:14:49.957Z
sources:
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
generated: { by: "openwiki/0.9.0", at: "2026-11-30T08:14:49.957Z" }
---

# CI and automation workflows

The repository's `.github/workflows/` directory holds five caller workflows. None of them defines build, test, scan, review, or merge steps. Each job `uses:` a reusable workflow from the organization repository `PSD401/.github`, pinned to a full commit SHA with a same-line `# vX.Y.Z` comment. The reusable workflows are not stored in this repository, so their steps, the checks they report, and the effects of the inputs and secrets passed to them cannot be verified here. That is an evidence gap: this page documents only what the callers declare.

```mermaid
flowchart TD
  PR["Pull request"] --> CI["psd-ci.yml"]
  PR --> SS["security-scan.yml"]
  PR --> CR["claude-review.yml"]
  PR --> DAM["dependabot-auto-merge.yml"]
  PUSH["Push to main"] --> SS
  CRON8["Cron Monday 08:00 UTC"] --> OW["openwiki-update.yml"]
  CRON9["Cron Monday 09:00 UTC"] --> SS
  MANUAL["workflow_dispatch"] --> OW
  MANUAL --> SS
  CI --> RCI["reusable-psd-ci.yml"]
  OW --> ROW["reusable-openwiki.yml"]
  SS --> RSS["reusable-security-scan.yml"]
  CR --> RCR["reusable-claude-review.yml for non-Dependabot actors"]
  CR --> RCS["reusable-claude-review-skip.yml for Dependabot actors"]
  DAM --> RDAM["reusable-dependabot-auto-merge.yml for Dependabot actors"]
```

Caption: triggers for each caller workflow and the external reusable workflow each job delegates to. Push to `main` is a trigger only for the security scan in the current callers.

## Callers

| Workflow (name) | Triggers | Job and reusable target | Permissions | Secrets and inputs |
|---|---|---|---|---|
| `psd-ci.yml` (`CI`) | `pull_request` only | job `psd-ci` calls `reusable-psd-ci.yml` | top-level `contents: read` | none declared; no `secrets` key |
| `openwiki-update.yml` (`OpenWiki Update`) | `workflow_dispatch`; cron `0 8 * * 1` | job `openwiki` calls `reusable-openwiki.yml` | job `contents: write`, `pull-requests: write` | `with: base_branch: main`; two named secrets |
| `security-scan.yml` (`Security Scan`) | `pull_request`; `push` on `main`; cron `0 9 * * 1`; `workflow_dispatch` | job `security-scan` calls `reusable-security-scan.yml` | top-level and job `contents: read` | none declared |
| `claude-review.yml` (`Claude Review`), job `claude-review` | `pull_request` types `opened`, `synchronize`, `ready_for_review`, `reopened` | calls `reusable-claude-review.yml`; guarded by `github.actor != 'dependabot[bot]'` | job `contents: read`, `pull-requests: read`, `issues: read`, `id-token: write` | one named secret, `BEDROCK_API_KEY` |
| `claude-review.yml`, job `claude-review-dependabot` (check name `claude-review`) | same `pull_request` trigger | calls `reusable-claude-review-skip.yml`; guarded by `github.actor == 'dependabot[bot]'` | `permissions: {}` | none |
| `dependabot-auto-merge.yml` (`Dependabot auto-merge`), job `auto-merge` | `pull_request` (no `types` filter) | calls `reusable-dependabot-auto-merge.yml`; guarded by `github.event.pull_request.user.login == 'dependabot[bot]'` | top-level `permissions: {}`; job `contents: write`, `pull-requests: write` | `with: merge_method: squash`, `psd_reusable_pins: true`; no `secrets` key |

Every reusable reference in the five callers points to `PSD401/.github` and is pinned as follows:

- `psd-ci`, `openwiki-update`, `security-scan`, `claude-review` (both jobs) pin `bf041d7e251023502d143a5af3b19bdf449ac65c` with the comment `# v1.22.4`.
- `dependabot-auto-merge` pins `fee7c33b6f3f1d4cb522d9a1241862da643d3874` with the comment `# v1.23.0`, a separate release line.

The pinning policy and its rationale are described in [SHA-pinned reusable workflows](../concepts/sha-pinned-reusable-workflows.md); this page does not repeat it.

## Triggers and concurrency

- **`psd-ci` runs on pull requests only.** The file comment says a check does not re-run after the merge, citing the runner-minute policy in `psd-dev-standards` standards/06 §4. The file therefore has no `push` trigger, so CI on `main` is not run by this caller.
- **`openwiki-update` has no push trigger.** Its comment says that since `PSD401/.github` v1.2.1 the reusable skips push runs unless the caller passes `run_on_push: true`, so the weekly Monday run is what rebuilds the wiki. The caller does not pass that input. See [OpenWiki maintenance](../operations/openwiki-maintenance.md) for what the job does after it starts.
- **`openwiki-update` serializes runs.** Its concurrency group is `openwiki` with `cancel-in-progress: true`. The comment explains that a manual run started during another would otherwise queue a second full regeneration, and only the last output survives.
- **`security-scan` runs on pull requests, pushes to `main`, a Monday 09:00 UTC cron, and on demand.** The cron is one hour after the OpenWiki cron.
- **`claude-review` runs only on the four pull request types listed above.** The `synchronize` type makes it re-run after each push to an open pull request. Removing that type changes how often the check runs.
- **`dependabot-auto-merge` triggers on every `pull_request` event.** Only its job-level `if` limits it to Dependabot-authored pull requests, so human-authored pull requests skip the job.

## Permissions and secret forwarding

- **Default token scope.** The org default token is read-only, and a reusable workflow cannot elevate its caller's permissions. Callers that need writes or `id-token` must declare them. The OpenWiki and Claude review callers do so with inline comments saying exactly that.
- **`openwiki-update`** grants `contents: write` and `pull-requests: write`. It forwards exactly two named secrets, `BEDROCK_API_KEY` and `PSD_AUTOMATION_APP_PRIVATE_KEY`, and does not use `secrets: inherit`. The caller's own comments do not describe what either key is used for. The commit that narrowed the list, `27c4745`, says the reusable reads only these two; that statement is a commit-message claim, not verified code.
- **`claude-review`** (the main job) grants `id-token: write` for the Bedrock-backed review and forwards only `BEDROCK_API_KEY`. The file comment says the Dependabot guard is needed because a Dependabot-triggered caller cannot grant `id-token: write` to the reusable, which fails at startup; the reusable also self-guards according to that comment.
- **`security-scan`** runs with `contents: read` at both levels and declares no `secrets`, so no organization secrets are forwarded. Whether the scan needs any is not visible here.
- **`dependabot-auto-merge`** sets `permissions: {}` at the top level, grants `contents: write` and `pull-requests: write` only on the job, and declares no secrets. Whether those job-level writes succeed for Dependabot-triggered runs depends on the token GitHub grants to those runs; that behavior is not in this repository.
- **`psd-ci`** declares only `contents: read` and no secrets.

## Required-check shim for Dependabot pull requests

`claude-review.yml` has two jobs that can report the same check. The main job `claude-review` is skipped for `dependabot[bot]` actors, which would leave no `claude-review` result on Dependabot pull requests. Its companion job `claude-review-dependabot` has `name: claude-review` and `permissions: {}`, runs only for `dependabot[bot]`, and calls the no-op `reusable-claude-review-skip.yml`. The file comment says production repositories require a `claude-review / claude-review` check, so this job makes that required context report on Dependabot pull requests without reviewing them.

Changing the main job's `name` or the shim's `name` breaks that mapping. Branch protection and required checks are configured outside this repository, so the required context names are not verifiable here.

## Dependabot auto-merge scope

The `dependabot-auto-merge.yml` header describes the intended scope: the reusable enables auto-merge for Dependabot pull requests whose every update is a patch to a development dependency, or a patch or minor bump of the shared workflows in `PSD401/.github`, citing `standards/04-security.md` rule 4. GitHub then merges once required checks pass, and other pull requests wait for a person. That standards document is not in this repository, and the reusable that enforces the rule is not inspectable here. The repository declares no npm dependencies, so whether any Dependabot pull request in this checkout matches the rule is not visible. The caller passes `merge_method: squash` and `psd_reusable_pins: true`; the meaning of `psd_reusable_pins` is defined only by the reusable workflow, which is not in this repository.

<!-- openwiki: broken internal link [../workflows/dependabot-pull-request-lifecycle.md] file "../workflows/dependabot-pull-request-lifecycle.md" does not exist. Fix the href or restore the target, then delete this comment. -->
The end-to-end path from a Dependabot update to a merge is covered in [Dependabot pull request lifecycle](../workflows/dependabot-pull-request-lifecycle.md) and [Dependency updates](../operations/dependency-updates.md).

## Boundaries and gaps

- The reusable workflows are not in this repository. Their steps, the checks they report, their scanners, their review behavior, and their auto-merge logic are unverified here.
- Nothing in this repository runs the callers locally. The only local checks are the package scripts described in [Build and test](build-and-test.md), and `git diff --check -- .github/workflows` for whitespace. Semantic validation happens only when GitHub Actions parses the files.
- Other repository pages may still describe a `license-check.yml` caller or a push trigger for `psd-ci`. No `license-check.yml` exists in this checkout, and the current `psd-ci.yml` declares `pull_request` only.

## Change guidance

- **Triggers and permissions.** Edit only the caller file. Keep job names stable where branch protection or required checks refer to them, and verify with a pull request run, since there is no local runner.
- **Reusable pins.** Keep each full SHA and its same-line `# vX.Y.Z` comment together. The six `v1.22.4` refs should stay on one commit, and the Dependabot auto-merge caller is pinned separately on `v1.23.0`. Moving a pin changes which reusable behavior runs, so confirm with the `PSD401/.github` owners rather than changing a single repository in isolation. Do not reintroduce a branch ref such as `@main`.
- **OpenWiki secrets.** Keep the explicit two-name list. Widening to `secrets: inherit` exposes every organization and repository secret to the documentation job.
- **Dependabot auto-merge.** Keep the `dependabot[bot]` guard on the job, since it is the only check that limits merges to Dependabot pull requests. Keep `permissions: {}` at the top level together with the job-level write grants. Adding `secrets` or widening either permission changes what an automatic merge can touch.
- **Claude review.** Keep the Dependabot `if` guard on the main job, and keep the shim job named `claude-review`. Keep the explicit `BEDROCK_API_KEY` pass-through. Removing the `synchronize` type changes how often the check runs.
- **Security scan.** The scan currently runs read-only with no forwarded secrets. Widening its permissions or adding `secrets: inherit` is a policy change to confirm against the reusable workflow before merging.

## Related

- [Architecture overview](../architecture/overview.md) for how these callers fit the enforcement-testing purpose of the repository.
- [OpenWiki maintenance](../operations/openwiki-maintenance.md) for what the OpenWiki job does after it starts.
- [Dependency updates](../operations/dependency-updates.md) for how Dependabot keeps the `uses:` references current.
<!-- openwiki: broken internal link [../workflows/dependabot-pull-request-lifecycle.md] file "../workflows/dependabot-pull-request-lifecycle.md" does not exist. Fix the href or restore the target, then delete this comment. -->
- [Dependabot pull request lifecycle](../workflows/dependabot-pull-request-lifecycle.md) for the end-to-end Dependabot path.
- [SHA-pinned reusable workflows](../concepts/sha-pinned-reusable-workflows.md) for the pinning policy.
