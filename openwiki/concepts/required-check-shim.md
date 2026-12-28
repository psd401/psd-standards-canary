---
type: concept
title: Required-check shim for skipped Dependabot reviews
description: Explains why .github/workflows/claude-review.yml has a second job named claude-review that runs only for Dependabot pull requests, so the required claude-review status context still reports, and how the actor and fork guards decide which pull requests skip the real review.
tags: [github-actions, required-checks, dependabot, claude-review, pull-requests, workflow-guards, rulesets]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-28T08:04:09.547Z
sources:
  - id: openwiki-source-a2f4abc06f837a45024baadd
    resource: repo://.github/workflows/claude-review.yml
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
generated: { by: "openwiki/0.9.0", at: "2026-12-28T08:04:09.547Z" }
---

# Required-check shim for skipped Dependabot reviews

A GitHub Actions job that is skipped by an `if` condition reports only its job name back to the pull request. In `.github/workflows/claude-review.yml`, the real review job is named `claude-review` and is skipped for Dependabot pull requests. Without a second job, the `claude-review` status context would never appear on those pull requests, and a production ruleset that requires it would wait forever. The companion job `claude-review-dependabot` is a shim: it has the same job name, runs only in the Dependabot case, and calls a no-op reusable workflow so the required context reports a result without reviewing anything.

This page describes that pattern, the guard expressions that split the two jobs, and the limits of what the shim proves. For the wider Dependabot path, see [Dependabot pull request lifecycle](../workflows/dependabot-pull-request-lifecycle.md). For the caller inventory, see [CI and automation workflows](../delivery/ci-workflows.md). For the pinning rule that applies to both `uses:` lines, see [SHA-pinned reusable workflows](sha-pinned-reusable-workflows.md).

## Why a shim is needed

The file comments state the requirement directly. The shim comment says production repositories require a `claude-review / claude-review` check, and that the skipped job reports only `claude-review`. The rulesets that require the context are configured in GitHub organization settings and are not in this repository, so the requirement is recorded here only as the file comments state it.

The mechanism therefore depends on two facts:

- A skipped job still reports its name, so a job named `claude-review` that is skipped supplies a `claude-review` result that is neither passed nor failed by a review.
- A job that runs a reusable workflow reports a result under its own job name, so a second job with `name: claude-review` can produce the same context on Dependabot pull requests.

## The two jobs

Both jobs live in one file and both are triggered by the same `pull_request` event with types `opened`, `synchronize`, `ready_for_review`, and `reopened`.

| Job | Job name | Runs when | Calls | Permissions |
|---|---|---|---|---|
| `claude-review` | `claude-review` | not (author is `dependabot[bot]` and actor is `dependabot[bot]` and head repo equals this repository) | `reusable-claude-review.yml` pinned at `a594985…` (`# v1.29.2`) | `contents: read`, `pull-requests: write`, `issues: read` |
| `claude-review-dependabot` | `claude-review` | author is `dependabot[bot]` and actor is `dependabot[bot]` and head repo equals this repository | `reusable-claude-review-skip.yml` pinned at `c911a6a7…` (`# v1.27.0`) | `{}` (none) |

Source: [claude-review.yml](repo://.github/workflows/claude-review.yml#L6-L30).

The real review job does the work. Its reusable workflow lives in `PSD401/.github` and is not in this checkout, so what the review posts and how it decides is unverified here. The shim job does no review: its reusable is a no-op, and its only purpose is the status result.

```mermaid
flowchart TD
  PR["pull_request event: opened, synchronize, ready_for_review, reopened"] --> G{"PR author is dependabot[bot] AND actor is dependabot[bot] AND head repo is this repository"}
  G -- "no" --> MAIN["claude-review: calls reusable review (real review, or the reusable fails)"]
  G -- "yes" --> SHIM["claude-review-dependabot (name claude-review): calls no-op skip reusable"]
  MAIN --> CTX["claude-review context reported"]
  SHIM --> CTX
  CTX --> RS["Ruleset requires claude-review / claude-review"]
```

Caption: the two jobs are complementary. The same guard expression is negated on the real review job and asserted on the shim, so exactly one of them runs for each pull request event.

## The actor and fork guard

The real review job is skipped only when three conditions hold together:

- `github.event.pull_request.user.login == 'dependabot[bot]'`, the pull request author is Dependabot;
- `github.actor == 'dependabot[bot]'`, the actor that triggered this run is Dependabot;
- `github.event.pull_request.head.repo.full_name == github.repository`, the pull request head is in this repository, not a fork.

The shim uses the same three conditions asserted instead of negated. The author check and the actor check are both needed, and the head-repository check is what closes a gap. The file comment says that testing the actor alone let a fork pull request that Dependabot pushed to pass without review. In that case the actor is Dependabot, but the pull request author and head repository are not the Dependabot pull request in this repository. Under the three-part guard such a pull request falls through to the real review job, and the file comment says anything outside the in-repo Dependabot case fails in the reusable rather than skipping.

Source: [claude-review.yml](repo://.github/workflows/claude-review.yml#L14-L18) for the guard and its rationale, and [claude-review.yml](repo://.github/workflows/claude-review.yml#L29) for the shim's guard.

Consequences for a reader:

- A pull request opened by a person and pushed by Dependabot in a fork is reviewed, because the author check fails.
- A Dependabot pull request from a fork is reviewed for the same reason the head-repository check fails.
- A Dependabot pull request in this repository is not reviewed by the real job. Its only `claude-review` result is the shim's no-op result.

## Permissions and the no-op

The shim declares `permissions: {}`, so its token has no grants, which fits a job that only reports a result. The real review job's permissions changed at v1.27.0. The job comment says that from v1.27.0 the review comments with the job's `GITHUB_TOKEN`, so it needs `pull-requests: write`, and it no longer needs `id-token: write`. The same comment records that the change came from a security review by the CIO on 2026-12-18. The comment also says reusable workflows cannot elevate past the caller's grant and that the org default token is read-only, which is why the grants must be declared on the caller job.

Source: [claude-review.yml](repo://.github/workflows/claude-review.yml#L7-L13).

The two jobs are pinned independently. The real review job calls `reusable-claude-review.yml` at `a594985…` (`# v1.29.2`), and the shim calls `reusable-claude-review-skip.yml` at `c911a6a7…` (`# v1.27.0`). Updating the review release does not move the shim, and the shim's pin does not change what the real job runs. Each `uses:` line has to be changed on its own job.

## Invariants and failure modes

- **Job name is part of the contract.** The shim's `name: claude-review` has to match the real job's name, since the required context is the name. Renaming either job, or the workflow prefix used by the ruleset, breaks the mapping, and the rulesets are outside this checkout.
- **The guards must stay complementary.** If the shim's condition is ever loosened so that it also matches a non-Dependabot pull request, a human pull request would get a no-op `claude-review` result without a review. If the real job's condition is loosened to match Dependabot, the real review would run for Dependabot without the grants it was written for, and the file comment says that fails at startup.
- **The shim proves a status, not a review.** A passing `claude-review` context on a Dependabot pull request means the shim ran. It does not mean the change was reviewed. The lifecycle page covers where a person must still look.
- **Guard fields are not interchangeable.** The author check uses `github.event.pull_request.user.login`, and the actor check uses `github.actor`. Both must stay in the expression.

## Verification

No local test exercises these guards. The package scripts are `build` and `test`, and `package.json` declares only those scripts, so the workflow expressions are not run locally. Validate a change to either guard, job name, or permission block with a pull request run in GitHub Actions, and check that the `claude-review` context appears on a Dependabot pull request and on a human pull request.

Source: [package.json](repo://package.json).

## Related

- [Dependabot pull request lifecycle](../workflows/dependabot-pull-request-lifecycle.md) for how this shim fits with CI, the security scan, and auto-merge.
- [CI and automation workflows](../delivery/ci-workflows.md) for the caller inventory and permissions.
- [SHA-pinned reusable workflows](sha-pinned-reusable-workflows.md) for the pinning rule that applies to the two `uses:` lines.
