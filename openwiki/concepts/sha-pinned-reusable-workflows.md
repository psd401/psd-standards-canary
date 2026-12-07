---
type: concept
title: SHA-pinned reusable workflows
description: The repository rule that every uses reference in .github/workflows points to a full 40-character commit SHA with a same-line # vX.Y.Z comment, pinned to PSD401/.github releases; covers the current pins, how Dependabot's github-actions ecosystem bumps them, and how to verify and change them.
tags: [github-actions, reusable-workflows, supply-chain, dependabot, sha-pinning, ci]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-07T08:13:42.307Z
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
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
generated: { by: "openwiki/0.9.0", at: "2026-12-07T08:13:42.307Z" }
---

# SHA-pinned reusable workflows

Every job in this repository's `.github/workflows/` directory is a thin caller. The real work (tests, scans, review, auto-merge) runs in reusable workflows stored in the organization repository `PSD401/.github`. This page explains the pinning rule that controls which version of those reusable workflows runs, how the pins are kept current, and how to check and change them. For the wider caller inventory, see [CI workflows](../delivery/ci-workflows.md). For the Dependabot policy itself, see [Dependency updates](../operations/dependency-updates.md).

## The rule

Each `uses:` line that references a reusable workflow follows one form:

```yaml
uses: PSD401/.github/.github/workflows/<reusable>.yml@<40-character commit SHA> # vX.Y.Z
```

- The ref after `@` is a full 40-character commit SHA, never a branch such as `@main` or a short SHA.
- The same line carries a `# vX.Y.Z` comment naming the release that SHA corresponds to.
- The reusable workflows come from `PSD401/.github` releases. The repository contains no `uses:` lines that point to a branch or to a local path in the files found by the search below.

The rationale comes from commit messages, as summarized in [CI workflows](../delivery/ci-workflows.md): an earlier `@main` ref meant that any merge in `PSD401/.github` ran immediately in every caller, with this repository's permissions and secrets. The same messages say an organization standard requires SHA pins, with Dependabot bumping them. Git metadata is not available in this checkout, and the cited standard is not stored in this repository, so both statements are recorded as the commit messages give them and are not verified here.

## Current pins

The current `uses:` lines, as found in the workflow files, are:

| Caller file | Job | Reusable workflow | Pin | Comment |
|---|---|---|---|---|
| `claude-review.yml` | `claude-review` | `reusable-claude-review.yml` | `bf041d7e251023502d143a5af3b19bdf449ac65c` | `# v1.22.4` |
| `claude-review.yml` | `claude-review-dependabot` | `reusable-claude-review-skip.yml` | `bf041d7e251023502d143a5af3b19bdf449ac65c` | `# v1.22.4` |
| `openwiki-update.yml` | `openwiki` | `reusable-openwiki.yml` | `bf041d7e251023502d143a5af3b19bdf449ac65c` | `# v1.22.4` |
| `psd-ci.yml` | `psd-ci` | `reusable-psd-ci.yml` | `bf041d7e251023502d143a5af3b19bdf449ac65c` | `# v1.22.4` |
| `security-scan.yml` | `security-scan` | `reusable-security-scan.yml` | `bf041d7e251023502d143a5af3b19bdf449ac65c` | `# v1.22.4` |
| `dependabot-auto-merge.yml` | `auto-merge` | `reusable-dependabot-auto-merge.yml` | `fee7c33b6f3f1d4cb522d9a1241862da643d3874` | `# v1.23.0` |

Five `uses:` references point to `v1.22.4`: two in `claude-review.yml` (the main job and the Dependabot shim job) and one each in `openwiki-update.yml`, `psd-ci.yml`, and `security-scan.yml`. The Dependabot auto-merge caller is the only reference on `v1.23.0`. The two releases are therefore different in this repository, and a change to one does not change the other.

These values are a snapshot of the current files. They are not a guarantee of what the reusable workflows do. Whenever a pin is changed, the new release must be checked as described in [Changing a pin](#changing-a-pin).

## How pins are maintained

Dependabot is the path that moves pins forward. `.github/dependabot.yml` declares one update entry:

- `package-ecosystem: github-actions`, `directory: /`, `schedule.interval: weekly`.

The `github-actions` ecosystem reads the `uses:` lines under `.github/workflows/` and can propose a newer version of a pinned reference as a pull request. Those pull requests run the same caller workflows as any other pull request, so the pinned release is exercised by the checks that the caller runs.

<!-- openwiki: broken internal link [../workflows/dependabot-pull-request-lifecycle.md] file "../workflows/dependabot-pull-request-lifecycle.md" does not exist. Fix the href or restore the target, then delete this comment. -->
Dependabot-authored pull requests are routed as follows (the full path from an update to a merge is in [Dependabot pull request lifecycle](../workflows/dependabot-pull-request-lifecycle.md)):

```mermaid
flowchart TD
  D["Dependabot github-actions update (weekly)"] --> PR["Pull request that changes a uses: pin"]
  PR --> CI["Caller workflows run (psd-ci, security-scan, claude-review shim)"]
  PR --> AM["dependabot-auto-merge.yml runs only if author is dependabot[bot]"]
  AM --> RU["reusable-dependabot-auto-merge.yml decides eligibility"]
  RU --> M["Squash merge after required checks pass, if eligible"]
  RU --> H["Otherwise the pull request waits for a person"]
```

Two points about this path:

- Whether Dependabot actually opens pin-bump pull requests in this repository is not verified by any local command. The check requires looking at Dependabot activity in the GitHub repository settings or the pull requests list.
- The auto-merge eligibility rule lives in the reusable workflow, which is not in this repository. The file header of `dependabot-auto-merge.yml` describes it as patch updates to development dependencies, or patch or minor bumps of the shared `PSD401/.github` workflows. Because this repository has no npm dependencies and Dependabot only watches `github-actions`, the development-dependency branch of that rule cannot be exercised here. Whether a shared-workflow bump is merged automatically is governed by the reusable, which is unverified here.

## Verifying the pins

No repository script enforces this rule. The checks below are manual, run from the repository root. They read the files; they do not contact GitHub.

List every `uses:` line in the workflows:

```sh
grep -rn "uses:" .github/workflows
```

Show only references that do not match the required form (a 40-character hex SHA followed by a `# vX.Y.Z` comment at the end of the line). An empty result means every reference conforms:

```sh
grep -rn "uses:" .github/workflows | grep -vE "@[0-9a-f]{40} # v[0-9]+\.[0-9]+\.[0-9]+$"
```

Confirm the pinned owner and release by listing the reference and its comment together:

```sh
grep -rnoE "uses: PSD401/[^ ]+@[0-9a-f]{40} # v[0-9.]+" .github/workflows
```

Expect five matches at `bf041d7e…` with `# v1.22.4` and one match at `fee7c33b…` with `# v1.23.0`. If the count or the values differ, the snapshot on this page is stale and should be updated.

These checks confirm only the text of the references. They do not confirm that the SHA exists in `PSD401/.github`, that the comment names the release that SHA actually points to, or that the reusable workflow behaves as described. Those require a check against the `PSD401/.github` repository, which is outside this checkout.

## Changing a pin

Treat a pin change as a change in what runs in CI and in what automatic merges can touch.

1. Confirm the target release with the `PSD401/.github` owners. The reusable workflows are not stored here, so their steps, required checks, and auto-merge rules cannot be inspected from this repository.
2. Replace the full 40-character SHA and update the same-line `# vX.Y.Z` comment together. A SHA with a stale comment, or a comment without a SHA, breaks the rule.
3. Keep the five `v1.22.4` references on one commit. They are the same release across the callers, and splitting them creates an unreviewed mix of reusable versions.
4. Keep `dependabot-auto-merge.yml` on its own pin unless the owners decide otherwise. Its `v1.23.0` release differs from the others.
5. Do not reintroduce a branch ref such as `@main`. The rule exists to prevent upstream merges from running unreviewed.
6. Run the verification commands above and `git diff --check -- .github/workflows`.

Changes to the surrounding caller content have their own constraints. For example, the `dependabot[bot]` actor guard and the write permissions in `dependabot-auto-merge.yml` limit what an automatic merge can do, and the Dependabot guard in `claude-review.yml` avoids a startup failure. Those constraints are covered in [CI workflows](../delivery/ci-workflows.md) and should be preserved when a pin changes.

## Related

- [CI workflows](../delivery/ci-workflows.md): the caller workflows, their triggers, permissions, and secrets.
<!-- openwiki: broken internal link [../workflows/dependabot-pull-request-lifecycle.md] file "../workflows/dependabot-pull-request-lifecycle.md" does not exist. Fix the href or restore the target, then delete this comment. -->
- [Dependabot pull request lifecycle](../workflows/dependabot-pull-request-lifecycle.md): the end-to-end path from a Dependabot pin bump to a merge.
- [Dependency updates](../operations/dependency-updates.md): the Dependabot configuration and why the `bun` ecosystem is absent.
- [Quickstart](../quickstart.md): where the repository's wiki and checks fit in the overall repository.
