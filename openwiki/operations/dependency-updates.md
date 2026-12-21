---
type: Operations Policy
title: Dependency updates and Dependabot policy
description: Operations policy for Dependabot in psd-standards-canary. Covers the single weekly github-actions entry with its 7-day cooldown and PSD401/.github exclusion, why no bun ecosystem entry exists while the package has zero dependencies and no bun.lock, the npm-entry warning, what to add with the first real dependency, how Dependabot pull requests reach the auto-merge caller, and the current reusable-workflow pins.
tags: [dependabot, dependencies, bun, lockfile, github-actions, cooldown, supply-chain, auto-merge]
openwiki:
  roles: [operations, delivery]
  change_kinds: [dependency-policy, dependabot, lockfile]
  source_paths: [.github/dependabot.yml, package.json, .github/workflows/dependabot-auto-merge.yml, .github/workflows/claude-review.yml, .github/workflows/psd-ci.yml, .github/workflows/openwiki-update.yml, .github/workflows/security-scan.yml]
  symbols: [updates, package-ecosystem, cooldown, exclude, jobs.auto-merge, jobs.claude-review-dependabot]
  test_paths: []
  invariants: ["package.json declares no dependencies, and the repository commits no bun.lock or other lockfile.", "dependabot.yml has exactly one update entry: package-ecosystem github-actions, directory /, weekly schedule, cooldown default-days 7, and exclude PSD401/.github/*. No bun or npm entry is present.", "The bun ecosystem entry is described only in comments and must be added together with the first real dependency and its committed bun.lock.", "Six uses: references point to PSD401/.github: the main claude-review job pins 35a8234b... with # v1.24.0; the claude-review-dependabot shim, dependabot-auto-merge, openwiki-update, psd-ci and security-scan pin c911a6a7... with # v1.27.0.", "The dependabot-auto-merge caller acts only on pull requests whose author is dependabot[bot]."]
  validation_commands: ["git diff -- .github/dependabot.yml", "grep -rn \"uses:\" .github/workflows | grep -vE \"@[0-9a-f]{40} # v[0-9]+\\.[0-9]+\\.[0-9]+$\""]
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

# Dependency updates and Dependabot policy

`psd-standards-canary` has no runtime or development dependencies. `package.json` declares only `name`, `version`, `private`, `description`, and `scripts`, and the repository commits no lockfile. The only dependencies Dependabot can meaningfully update today are the GitHub Actions references (`uses:` lines) in `.github/workflows/`. This page is the operating policy for that configuration, for the reason the JavaScript ecosystem is absent, and for what must change when the first real dependency arrives.

## Current configuration

`.github/dependabot.yml` contains one update entry:

- `package-ecosystem: github-actions`, `directory: /`, and `schedule.interval: weekly`.
- `cooldown.default-days: 7`, which the file comment ties to `standards/04` rule 4 (7 days on github-actions entries).
- `cooldown.exclude: "PSD401/.github/*"`. The org's own `PSD401/.github` reusable workflows are excluded from that cooldown. The file comment records this exclusion as a staff member's decision dated 2026-12-17, citing the same rule.

Dependabot names each reusable workflow `PSD401/.github/.github/workflows/<file>.yml` and matches the exclude pattern case-sensitively. The pattern therefore uses the owner spelling `PSD401` exactly as the `uses:` lines write it. If the owner is spelled differently, the exclusion silently stops matching and PSD401/.github pins fall back under the 7-day cooldown.

The file starts with a comment block that says it is "Managed per PSD standards". That comment block is the only place the bun decision is recorded. It describes an entry that is not in the file.

## Why there is no bun entry

No `bun` entry exists in `.github/dependabot.yml`. The comments explain why and what to do later:

- The PSD standard for bun repositories is to use the `bun` package ecosystem in Dependabot. An npm entry would edit `package.json` without a `bun.lock`, and the file comment says this makes the frozen-lockfile install in `psd-ci` refuse. The comment attributes the finding to the discipline maintainer and dates it 2026-08-18. The frozen install itself runs inside the reusable `PSD401/.github` workflow and is not visible in this checkout; the claim rests on the comment.
- This canary has zero JavaScript dependencies. Bun therefore never writes a `bun.lock`. A `bun` entry would make Dependabot report a "missing lockfile" failure every week without giving any update.
- The comment names the template to copy from when the entry is added: `template-nextjs-app`.
- The known cost of the bun ecosystem is that it has no security-update pull requests. The comment says security alerts are unaffected and that a weekly digest tracks them. This cost applies only once the entry exists.

## When to change this

Add the standard bun entry together with the first real dependency and its committed `bun.lock`, in the same change. Adding the entry earlier reintroduces the weekly missing-lockfile failure described above.

Do not hand-add an npm entry. The file comment is explicit that npm entries edit `package.json` without a lockfile and break the frozen install.

## Dependabot and the auto-merge caller

Dependabot's `github-actions` ecosystem watches the `uses:` lines in the five caller workflows. The `dependabot-auto-merge.yml` caller is the workflow that reacts to Dependabot pull requests, and its header states the intended scope:

- The reusable workflow `PSD401/.github/.github/workflows/reusable-dependabot-auto-merge.yml` enables auto-merge for a Dependabot pull request only when every update is a patch to a development dependency, or a patch or minor bump of the shared workflows in `PSD401/.github`. The header cites `standards/04-security.md` rule 4.
- Every other Dependabot pull request waits for a person. GitHub merges an eligible pull request only after its required checks pass.
- The caller's job `auto-merge` is guarded by `github.event.pull_request.user.login == 'dependabot[bot]'` and has no `types` filter on its trigger, so it evaluates every `pull_request` event and skips anything not authored by Dependabot. It grants `contents: write` and `pull-requests: write` at job level, uses `merge_method: squash`, and sets `psd_reusable_pins: true`.

Because this repository has no npm dependencies and Dependabot watches only `github-actions`, the development-dependency branch of the eligibility rule cannot be exercised here. In practice, the only Dependabot pull requests that could reach the auto-merge path are shared-workflow bumps. The eligibility decision itself lives in the reusable workflow, which is not in this repository, so it is not verifiable from these files.

Whether Dependabot actually opens pull requests for this repository is not verifiable from files. Check the Dependabot activity and pull request list in the GitHub repository settings. The caller-level path from a Dependabot pull request through its checks to auto-merge or human review is traced in [CI workflows](../delivery/ci-workflows.md#dependabot-auto-merge-scope), and the end-to-end lifecycle is described in [Dependabot pull request lifecycle](../workflows/dependabot-pull-request-lifecycle.md); this page does not restate it.

Dependabot-authored pull requests also trigger the `claude-review.yml` workflow. Its main job `claude-review` is skipped for `dependabot[bot]` actors. The companion job `claude-review-dependabot`, with `name: claude-review` and `permissions: {}`, calls the no-op `reusable-claude-review-skip.yml` so the required `claude-review` check still reports. See [CI workflows](../delivery/ci-workflows.md#required-check-shim-for-dependabot-pull-requests) for the trigger and permission details of each caller.

## Pinned reusable workflows

The `github-actions` ecosystem is the path that keeps `uses:` pins current, and the cooldown exclusion above lets the `PSD401/.github` pins be proposed without waiting. The current state is:

- Six `uses:` references point to `PSD401/.github`. The main `claude-review` job in `claude-review.yml` is the only one still on the older release: it pins `35a8234be2dc3e8908785380f1d0ddd45b9f848d` with the comment `# v1.24.0`.
- The other five references pin `c911a6a7e23f5a9fa4673576f164b7b6f2149ffd` with the comment `# v1.27.0`. They are the companion `claude-review-dependabot` shim in `claude-review.yml`, `dependabot-auto-merge.yml`, `openwiki-update.yml`, `psd-ci.yml`, and `security-scan.yml`.

Each of these pins is a per-file edit, so a repository-wide release bump has to touch every `uses:` line. The main `claude-review` job is the line that currently differs from the rest. The pinning rule itself, and how to change a pin, are described in [SHA-pinned reusable workflows](../concepts/sha-pinned-reusable-workflows.md).

## Verification

- `git diff -- .github/dependabot.yml` shows the change to the Dependabot configuration. The expected result for this policy is a single `github-actions` entry that keeps the cooldown and the `PSD401/.github/*` exclusion; any added `bun` or `npm` entry must come with a committed lockfile.
- Confirm the pins with `grep -rn "uses:" .github/workflows`. Expect six lines: one at `35a8234b…` with `# v1.24.0` (the main `claude-review` job) and five at `c911a6a7…` with `# v1.27.0`.
- Confirm every reference has the required form. An empty result from the following command means every `uses:` line is a 40-character SHA with a same-line `# vX.Y.Z` comment:

  ```sh
  grep -rn "uses:" .github/workflows | grep -vE "@[0-9a-f]{40} # v[0-9]+\.[0-9]+\.[0-9]+$"
  ```

- Dependabot activity is visible only in the GitHub repository settings and pull request list. No local command exercises Dependabot, including whether the cooldown exclusion matches in practice.
- After a bun entry is added, confirm that `bun.lock` is committed in the same change. The frozen-lockfile install that the comment relies on is not run by any local command here, so check it with a pull request run.

## Related

- [Build and test scripts](../delivery/build-and-test.md) for the two package scripts, which use no installed packages today.
- [CI workflows](../delivery/ci-workflows.md) for the caller workflows that Dependabot pull requests run.
- [Dependabot pull request lifecycle](../workflows/dependabot-pull-request-lifecycle.md) for the end-to-end path of a Dependabot pull request.
- [SHA-pinned reusable workflows](../concepts/sha-pinned-reusable-workflows.md) for the pinning rule and its verification.
- [OpenWiki maintenance](openwiki-maintenance.md) for how this wiki is regenerated.
- [Architecture overview](../architecture/overview.md) for why the package is kept dependency-free.
