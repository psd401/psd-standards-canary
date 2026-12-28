---
type: Wiki Entrypoint
title: psd-standards-canary wiki quickstart
description: Start here. Explains that psd-standards-canary is a throwaway PSD401 enforcement-testing repo (a minimal Node package plus five caller workflows), maps common change intents to source entry points, symbols, focused tests and validation commands, and links every major wiki section.
tags: [quickstart, overview, navigation, canary, ci, openwiki]
openwiki:
  roles: [repository, architecture]
  change_kinds: [navigation, onboarding]
  source_paths: [README.md, AGENTS.md, package.json, .github/workflows/psd-ci.yml, .github/workflows/openwiki-update.yml, .github/workflows/security-scan.yml, .github/workflows/claude-review.yml, .github/workflows/dependabot-auto-merge.yml, .github/dependabot.yml, test/canary.test.js]
  symbols: [scripts.build, scripts.test, jobs.auto-merge, jobs.claude-review-dependabot]
  test_paths: [test/canary.test.js]
  invariants: ["The repository is a throwaway enforcement-testing canary with zero JavaScript dependencies.", "Every reusable workflow uses reference is pinned to a full commit SHA with a same-line version comment."]
  validation_commands: ["node --test \"test/**/*.test.js\"", "node -e \"console.log('build ok')\""]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-28T08:04:09.547Z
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
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-eaf7e320f072b6a34ace8604
    resource: repo://test/canary.test.js
generated: { by: "openwiki/0.9.0", at: "2026-12-28T08:04:09.547Z" }
---

# psd-standards-canary wiki quickstart

`psd-standards-canary` is a public, throwaway PSD401 (Peninsula School District) repository. Its README says it exists to **test the PSD401 enforcement stack**: rulesets, required checks, secret scanning, and Actions policy. The code is intentionally minimal: a private Node package with `build` and `test` scripts, one unit test, five GitHub Actions caller workflow files (six jobs), a Dependabot config for GitHub Actions, and the generated `openwiki/` tree. There is no application logic, and breaking it on purpose is in scope.

The wiki is optional just-in-time context. The source files and tests are authoritative; if a page disagrees with them, trust the source and update the page.

## Start here

- [Architecture overview](architecture/overview.md): what each component is for and how the components relate, including the boundary with org-level enforcement settings that live outside this repository.
- [SHA-pinned reusable workflows](concepts/sha-pinned-reusable-workflows.md): why every `uses:` reference is a full commit SHA with a version comment, and how those pins are maintained.
- [Required-check shim](concepts/required-check-shim.md): why the `claude-review-dependabot` job reuses the name `claude-review`, and the actor and fork guard that decides which pull requests skip review.
- [Build and test](delivery/build-and-test.md): the `build` and `test` scripts, the single unit test, and the glob form that `node --test` requires.
- [CI workflows](delivery/ci-workflows.md): triggers, permissions, concurrency, and secrets for the `CI`, `Claude Review`, `Dependabot auto-merge`, `OpenWiki Update`, and `Security Scan` workflows, and how each delegates to a reusable workflow in `PSD401/.github`.
- [Dependabot pull request lifecycle](workflows/dependabot-pull-request-lifecycle.md): how a Dependabot pull request moves through the CI caller, the Claude review job or shim, the auto-merge caller, and the required check context, and where a person still has to act.
<!-- openwiki: broken internal link [integrations/psd401-reusable-workflows.md] file "integrations/psd401-reusable-workflows.md" does not exist. Fix the href or restore the target, then delete this comment. -->
- [PSD401 reusable workflows and secrets contract](integrations/psd401-reusable-workflows.md): what this repository supplies to the `PSD401/.github` reusable workflows (refs, inputs, permissions, named secrets) and what cannot be verified from here.
- [OpenWiki maintenance](operations/openwiki-maintenance.md): how the committed `openwiki/` tree is regenerated, why it is committed here, and the rules for editing it.
- [Dependency updates](operations/dependency-updates.md): the Dependabot policy, the deliberate absence of a bun ecosystem entry, and what to add with the first real dependency.

## Task routing

Use this table to go from a change intent to the first wiki page to read, the source entry points to open, and the cheapest check to run. Commands run from the repository root.

| Change area or intent | Wiki page | Source entry points | Key symbols or keys | Focused tests | Minimal validation |
|---|---|---|---|---|---|
| Unit test behavior or the test runner | [Build and test](delivery/build-and-test.md) | `test/canary.test.js`, `package.json` | `test` case "the canary sings"; `scripts.test` | `node --test test/canary.test.js` | `node --test "test/**/*.test.js"` |
| Build script output | [Build and test](delivery/build-and-test.md) | `package.json` | `scripts.build` | none | `node -e "console.log('build ok')"` |
| Rules for `uses:` pins and version comments | [SHA-pinned reusable workflows](concepts/sha-pinned-reusable-workflows.md) | `.github/workflows/*.yml`, `.github/dependabot.yml` | `uses:` refs; same-line `# vX.Y.Z` comments | none local | `grep -rn 'uses:' .github/workflows` |
| PR and push CI wiring (`CI` workflow) | [CI workflows](delivery/ci-workflows.md) | `.github/workflows/psd-ci.yml` | job `psd-ci`; `uses:` of `reusable-psd-ci.yml` pinned to SHA `a594985f…` (`# v1.29.2`) | none local; check the GitHub Actions run | `git diff --check -- .github/workflows` |
| Claude review triggers, guard, permissions, or secrets (`Claude Review` workflow) | [CI workflows](delivery/ci-workflows.md) | `.github/workflows/claude-review.yml` | job `claude-review`; `if` skipping only Dependabot-opened, Dependabot-pushed, same-repository PRs; `contents: read`, `pull-requests: write`, `issues: read`; `uses:` of `reusable-claude-review.yml` pinned to SHA `a594985f…` (`# v1.29.2`); `secrets` passing only `BEDROCK_API_KEY` | none local; check the GitHub Actions run | `git diff --check -- .github/workflows` |
| Dependabot required-check shim (`claude-review-dependabot` job) | [Required-check shim](concepts/required-check-shim.md) | `.github/workflows/claude-review.yml` | job `claude-review-dependabot` with `name: claude-review`; `permissions: {}`; `if` matching the same Dependabot guard; calls `reusable-claude-review-skip.yml` pinned to SHA `c911a6a7…` (`# v1.27.0`) | none local; check the GitHub Actions run | `git diff --check -- .github/workflows` |
| Dependabot auto-merge trigger, actor guard, write permissions, or merge method (`Dependabot auto-merge` workflow) | [Dependabot pull request lifecycle](workflows/dependabot-pull-request-lifecycle.md) | `.github/workflows/dependabot-auto-merge.yml` | job `auto-merge`; `if` matching `dependabot[bot]`; top-level `permissions: {}`; job `contents: write` and `pull-requests: write`; `uses:` of `reusable-dependabot-auto-merge.yml` pinned to SHA `a594985f…` (`# v1.29.2`); `with: merge_method: squash` and `psd_reusable_pins: true` | none local; check the GitHub Actions run | `git diff --check -- .github/workflows` |
| Security scan triggers, permissions, or secrets (`Security Scan` workflow) | [CI workflows](delivery/ci-workflows.md) | `.github/workflows/security-scan.yml` | job `security-scan`; `on:` `pull_request`, `push` to `main`, cron `0 9 * * 1`, `workflow_dispatch`; top-level `permissions: contents: read`; no `secrets: inherit`; `uses:` of `reusable-security-scan.yml` pinned to SHA `a594985f…` (`# v1.29.2`) | none local; check the GitHub Actions run | `git diff --check -- .github/workflows` |
| OpenWiki regeneration triggers, permissions, secrets, or concurrency | [OpenWiki maintenance](operations/openwiki-maintenance.md) | `.github/workflows/openwiki-update.yml` | job `openwiki`; `on:` `workflow_dispatch` and cron `0 8 * * 1` (no push trigger); `concurrency.group` `openwiki` with `cancel-in-progress: true`; `contents: write` and `pull-requests: write`; `uses:` of `reusable-openwiki.yml` pinned to SHA `a594985f…` (`# v1.29.2`); `secrets` passing `BEDROCK_API_KEY` and `PSD_AUTOMATION_APP_PRIVATE_KEY` by name | none local | `git status --short openwiki` after a manual run |
<!-- openwiki: broken internal link [integrations/psd401-reusable-workflows.md] file "integrations/psd401-reusable-workflows.md" does not exist. Fix the href or restore the target, then delete this comment. -->
| Reusable workflow contract, secrets, or what the org repository supplies | [PSD401 reusable workflows and secrets contract](integrations/psd401-reusable-workflows.md) | `.github/workflows/*.yml` (every `uses:` and `secrets:` block) | `uses:` refs to `PSD401/.github`; `with:` inputs; named secrets | none local | `grep -rn 'secrets' .github/workflows` |
| Editing or regenerating wiki pages | [OpenWiki maintenance](operations/openwiki-maintenance.md) | `openwiki/` (generated) | `openwiki/.last-update.json` `gitHead` | none | `git status --short openwiki` |
| Dependabot scope, cooldown, or the bun ecosystem | [Dependency updates](operations/dependency-updates.md) | `.github/dependabot.yml`, `package.json` | `updates` `github-actions` entry; `cooldown.default-days: 7`; `cooldown.exclude` `PSD401/.github/*` | none | `git diff -- .github/dependabot.yml` |
| Adding the first runtime or dev dependency | [Dependency updates](operations/dependency-updates.md) | `package.json`, `.github/dependabot.yml` | `dependencies`, `package-ecosystem` | `node --test test/canary.test.js` | Commit `bun.lock` with the change, then run `npm test` and `npm run build` |
| Repository purpose, enforcement boundary, or licensing | [Architecture overview](architecture/overview.md) | `README.md`, `LICENSE` | MIT license text | none | none |

## Working agreements

- Prefer the narrowest check that proves the change. `node --test test/canary.test.js` is the fastest focused test. `npm test` runs `node --test "test/**/*.test.js"`, and `npm run build` runs `node -e "console.log('build ok')"`. Preserve complete failure output.
- Workflow changes can only be fully validated by GitHub Actions. There is no local runner for the reusable workflows, so locally run `git diff --check -- .github/workflows` and inspect the GitHub Actions run.
- Every `uses:` ref must be a full commit SHA with a same-line `# vX.Y.Z` comment, never a branch such as `@main`. Quick check: `grep -rn 'uses:' .github/workflows`. The reasoning is in [SHA-pinned reusable workflows](concepts/sha-pinned-reusable-workflows.md) and [CI workflows](delivery/ci-workflows.md). Current pins: the `psd-ci`, `openwiki-update`, `security-scan`, `dependabot-auto-merge`, and main `claude-review` callers all pin `PSD401/.github` at `a594985ffcf81b44a05981798ae692aef4a1de0a` (`# v1.29.2`). The `claude-review-dependabot` skip shim is the only caller still pinned to `c911a6a7e23f5a9fa4673576f164b7b6f2149ffd` (`# v1.27.0`), because it calls the no-op `reusable-claude-review-skip.yml`. Pin new callers to the release of the reusable workflow they call rather than assuming one shared version.
- OpenWiki is optional just-in-time context, not required startup reading. Per `AGENTS.md`, use retrieval only when the user asks, when unfamiliar architecture or dependency behavior materially affects the task, or when source inspection leaves an important uncertainty. If retrieval tools are unavailable, read this page and follow its links. Source code and tests stay authoritative.
- Do not hand-edit `openwiki/` pages unless explicitly asked; regenerate them through the OpenWiki workflow, and update source or docs so the next regeneration reflects the change. See [OpenWiki maintenance](operations/openwiki-maintenance.md).
- If `npm` fails to start in your environment (for example `node: not found`), run the underlying command shown in the table directly with `node`.

## Backlog

<!-- openwiki: broken internal link [integrations/psd401-reusable-workflows.md] file "integrations/psd401-reusable-workflows.md" does not exist. Fix the href or restore the target, then delete this comment. -->
- **Reusable workflow internals** (`PSD401/.github` `reusable-psd-ci.yml`, `reusable-openwiki.yml`, `reusable-security-scan.yml`, `reusable-claude-review.yml`, and `reusable-dependabot-auto-merge.yml` at `v1.29.2`, plus `reusable-claude-review-skip.yml` at `v1.27.0`): not in this repository, so steps, required checks, scanners, review behavior, and the Dependabot auto-merge eligibility rule are unverified here. Source anchor: `.github/workflows/psd-ci.yml`, `.github/workflows/openwiki-update.yml`, `.github/workflows/security-scan.yml`, `.github/workflows/claude-review.yml`, `.github/workflows/dependabot-auto-merge.yml`. Reason: evidence is outside this checkout. Covered as caller-side behavior in [CI workflows](delivery/ci-workflows.md) and the [PSD401 reusable integration page](integrations/psd401-reusable-workflows.md).
- **Org enforcement settings** (branch rulesets, required status checks, secret scanning, Actions policy): configured in GitHub settings and the org repository, not in files here. Source anchor: `README.md`. Reason: out of scope for file-based documentation; the [architecture overview](architecture/overview.md) describes only the repository's side.
