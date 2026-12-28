# Files

- [Build and test](build-and-test.md) - The two npm scripts (build and test) in psd-standards-canary, the single node:test unit test, why the test script must pass a quoted glob to node --test rather than a directory, and the narrow commands to validate changes.
- [CI workflows](ci-workflows.md) - Reference for the five GitHub Actions caller workflows in psd-standards-canary, covering triggers, permissions, concurrency, named secret forwarding, the claude-review required-check shim, and the PSD401/.github reusable workflows each one delegates to, pinned to v1.29.2 (a594985) except the v1.27.0 (c911a6a7) skip shim.
