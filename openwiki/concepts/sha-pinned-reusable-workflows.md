---
type: concept
title: SHA-pinned reusable workflows
description: The repository rule that every uses reference in .github/workflows points to a full 40-character commit SHA with a same-line # vX.Y.Z comment, pinned to PSD401/.github releases; covers the current pins (v1.27.0 for five references, with the main claude-review job still on v1.24.0), the Dependabot cooldown exclusion for PSD401/.github/*, how pins move, and how to verify and change them.
tags: [github-actions, reusable-workflows, supply-chain, dependabot, sha-pinning, ci]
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
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
generated: { by: "openwiki/0.9.0", at: "2026-12-21T08:12:55.313Z" }
---

# SHA-pinned reusable workflows

Every job in this repository's `.github/workflows/` directory is a thin caller. The real work (tests, scans, review, OpenWiki regeneration, auto-merge) runs in reusable workflows stored in the organization repository `PSD401/.github`. This page explains the pinning rule that controls which version of those reusable workflows runs, the Dependabot exclusion that lets those pins update without waiting out the cooldown, how the pins are kept current, and how to check and change them. For the wider caller inventory, see [CI workflows](../delivery/ci-workflows.md). For the Dependabot policy itself, see [Dependency updates](../operations/dependency-updates.md).

## The rule

Each `uses:` line that references a reusable workflow follows one form:

```yaml
uses: PSD401/.github/.github/workflows/<reusable>.yml@<40-character commit SHA> # vX.Y.Z
```

- The ref after `@` is a full 40-character commit SHA, never a branch such as `@main` or a short SHA.
- The same line carries a `# vX.Y.Z` comment naming the release that SHA corresponds to.
- The reusable workflows come from `PSD401/.github` releases. The repository contains no `uses:` lines that point to a branch or to a local path in the files found by the search below.

The rationale comes from commit messages, as summarized in [CI workflows](../delivery/ci-workflows.md): an earlier `@main` ref meant that any merge in `PSD401/.github` ran immediately in every caller, with this repository's permissions and secrets. The same messages say an organization standard requires SHA pins, with Dependabot bumping them. Git metadata is not available in this checkout, and the cited standard is not stored in this repository, so both statements are recorded as the commit messages give them and are not verified here.

## What a pin controls

A pin is a property of the caller file, not a live link to upstream. The SHA in a `uses:` line is fixed until that line is edited. Consequently:

- A merge or release in `PSD401/.github` does not change any run in this repository until a caller file is changed to point at a new SHA, either by a manual edit or by a Dependabot pull request that rewrites the line.
- Changing one caller's pin does not change any other caller's pin. Each `uses:` line resolves independently.
- Reviewing a pin change means reviewing the new release's reusable workflow, which is not in this checkout.

## Dependabot cooldown exclusion

`.github/dependabot.yml` declares one update entry for the `github-actions` ecosystem, scheduled weekly at `directory: /`. Its `cooldown` sets `default-days: 7` for those entries, and a nested `exclude` list contains the single pattern `"PSD401/.github/*"`. The effect is that the org's own reusable-workflow pins are exempt from the 7-day cooldown, while other action references keep it.

Two details matter when this pattern is edited:

- Dependabot names each reusable as `PSD401/.github/.github/workflows/<file>.yml`, and the file's comment states that the pattern is matched case-sensitively. The pattern therefore has to use the same owner casing that the `uses:` lines use. A differently cased owner would fall back to the 7-day cooldown.
- The file's comment attributes the exclusion to standards/04 rule 4 and records it as decided by a staff member on 2026-12-17. The standard itself is not stored in this repository.

## Current pins

The current `uses:` lines, as found in the workflow files, are:

| Caller file | Job | Reusable workflow | Pin | Comment |
|---|---|---|---|---|
| `claude-review.yml` | `claude-review` | `reusable-claude-review.yml` | `35a8234be2dc3e8908785380f1d0ddd45b9f848d` | `# v1.24.0` |
| `claude-review.yml` | `claude-review-dependabot` | `reusable-claude-review-skip.yml` | `c911a6a7e23f5a9fa4673576f164b7b6f2149ffd` | `# v1.27.0` |
| `openwiki-update.yml` | `openwiki` | `reusable-openwiki.yml` | `c911a6a7e23f5a9fa4673576f164b7b6f2149ffd` | `# v1.27.0` |
| `psd-ci.yml` | `psd-ci` | `reusable-psd-ci.yml` | `c911a6a7e23f5a9fa4673576f164b7b6f2149ffd` | `# v1.27.0` |
| `security-scan.yml` | `security-scan` | `reusable-security-scan.yml` | `c911a6a7e23f5a9fa4673576f164b7b6f2149ffd` | `# v1.27.0` |
| `dependabot-auto-merge.yml` | `auto-merge` | `reusable-dependabot-auto-merge.yml` | `c911a6a7e23f5a9fa4673576f164b7b6f2149ffd` | `# v1.27.0` |

Five `uses:` references are on the current release, `v1.27.0` at commit `c911a6a7…`: the `claude-review-dependabot` shim in `claude-review.yml`, and one each in `openwiki-update.yml`, `psd-ci.yml`, `security-scan.yml`, and `dependabot-auto-merge.yml`.

The main `claude-review` job in `claude-review.yml` is a known lag. It still pins `v1.24.0` at commit `35a8234b…`, three minor releases behind the `v1.27.0` pins used by the other five references. Its shim sibling in the same file has already moved to `v1.27.0`, so the two jobs in one file are on different releases. Because each line pins independently, this lag does not change the others, and bringing the main job up to date is a one-line edit that needs the same release check as any other pin change.

These values are a snapshot of the current files. They are not a guarantee of what the reusable workflows do. Whenever a pin is changed, the new release must be checked as described in [Changing a pin](#changing-a-pin).

## How pins are maintained

Pins move in two ways, and both end in an edit to a caller file:

1. **Manual edit.** A maintainer replaces the SHA and its comment in a caller, usually after confirming the target release with the `PSD401/.github` owners.
2. **Dependabot pull request.** The `github-actions` ecosystem entry in `.github/dependabot.yml` reads the `uses:` lines under `.github/workflows/` on a weekly schedule and can propose a newer version of a pinned reference as a pull request. Because the `PSD401/.github/*` exclusion removes these pins from the cooldown, a new reusable release can be proposed as soon as Dependabot sees it. Those pull requests run the same caller workflows as any other pull request, so the proposed release is exercised by the checks that the caller runs.

Dependabot-authored pull requests then follow this path:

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
- The auto-merge caller runs only when the pull request author is `dependabot[bot]`, and it passes `merge_method: squash` and `psd_reusable_pins: true`. The file header describes the intended scope as patch updates to development dependencies, or patch or minor bumps of the shared `PSD401/.github` workflows. The enforcement logic lives in the reusable workflow, which is not in this repository, so the header is a description of intent and not verified behavior here. Because this repository has no npm dependencies and Dependabot only watches `github-actions`, the development-dependency branch of that scope cannot be exercised here.

The Dependabot path described above is the full path from an update to a merge. For the step-by-step lifecycle of a Dependabot pull request, including required checks and where a person must still act, see [Dependabot pull request lifecycle](../workflows/dependabot-pull-request-lifecycle.md).

## Verifying the pins

No repository script or test enforces this rule. The package scripts in `package.json` are only `build` and `test`, and the `test` script runs `test/**/*.test.js`, none of which reads the workflow files. The checks below are manual, run from the repository root. They read the files; they do not contact GitHub.

List every `uses:` line in the workflows:

```sh
grep -rn 'uses:' .github/workflows
```

Expect six lines: five at `c911a6a7…` with `# v1.27.0` (the `claude-review-dependabot` shim, `openwiki-update.yml`, `psd-ci.yml`, `security-scan.yml`, and `dependabot-auto-merge.yml`), and one at `35a8234b…` with `# v1.24.0` for the main job of `claude-review.yml`.

Show only references that do not match the required form (a 40-character hex SHA followed by a `# vX.Y.Z` comment at the end of the line). An empty result means every reference conforms:

```sh
grep -rn "uses:" .github/workflows | grep -vE "@[0-9a-f]{40} # v[0-9]+\.[0-9]+\.[0-9]+$"
```

Confirm the pinned owner and release by listing the reference and its comment together:

```sh
grep -rnoE "uses: PSD401/[^ ]+@[0-9a-f]{40} # v[0-9.]+" .github/workflows
```

If the count or the values differ from the table above, the snapshot on this page is stale and should be updated.

To confirm that the cooldown exclusion still matches the reusable owner casing, check that the pattern in `.github/dependabot.yml` equals the owner text used in the `uses:` lines (`PSD401/`), then compare it with the pattern exactly as written.

These checks confirm only the text of the references. They do not confirm that the SHA exists in `PSD401/.github`, that the comment names the release that SHA actually points to, or that the reusable workflow behaves as described. Those require a check against the `PSD401/.github` repository, which is outside this checkout.

## Changing a pin

Treat a pin change as a change in what runs in CI and in what automatic merges can touch.

1. Confirm the target release with the `PSD401/.github` owners. The reusable workflows are not stored here, so their steps, required checks, and auto-merge rules cannot be inspected from this repository.
2. Replace the full 40-character SHA and update the same-line `# vX.Y.Z` comment together. A SHA with a stale comment, or a comment without a SHA, breaks the rule.
3. Change the line in the caller file that owns the job. Do not assume the other callers move with it: each `uses:` line is separate. If a shared release is being rolled out, update each caller deliberately and check its reusable workflow. The main `claude-review` job is the current outlier on `v1.24.0`.
4. Keep `dependabot-auto-merge.yml` on its own pin unless the owners decide otherwise, and review its auto-merge scope whenever its release changes.
5. Keep the `PSD401/.github/*` cooldown exclusion in `.github/dependabot.yml` in the same owner casing as the `uses:` lines. If the owner or casing of the reusable source ever changes, update the exclusion too, or those pins fall back to the 7-day cooldown.
6. Do not reintroduce a branch ref such as `@main`. The rule exists to prevent upstream merges from running unreviewed.
7. Run the verification commands above and `git diff --check -- .github/workflows`.

Changes to the surrounding caller content have their own constraints. For example, the `dependabot[bot]` actor guard and the write permissions in `dependabot-auto-merge.yml` limit what an automatic merge can do, and the Dependabot guard in `claude-review.yml` avoids a startup failure: a Dependabot-triggered caller cannot grant `id-token: write` to the reusable, so the main job is skipped for that actor and the shim reports the required context instead. Those constraints are covered in [CI workflows](../delivery/ci-workflows.md) and should be preserved when a pin changes.

## Related

- [CI workflows](../delivery/ci-workflows.md): the caller workflows, their triggers, permissions, and secrets.
- [Dependency updates](../operations/dependency-updates.md): the Dependabot configuration and why the `bun` ecosystem is absent.
- [Dependabot pull request lifecycle](../workflows/dependabot-pull-request-lifecycle.md): how a Dependabot pull request moves through the caller workflows and where a person must act.
- [Quickstart](../quickstart.md): where the repository's wiki and checks fit in the overall repository.
