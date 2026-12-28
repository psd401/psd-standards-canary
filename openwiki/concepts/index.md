# Files

- [Required-check shim for skipped Dependabot reviews](required-check-shim.md) - Explains why .github/workflows/claude-review.yml has a second job named claude-review that runs only for Dependabot pull requests, so the required claude-review status context still reports, and how the actor and fork guards decide which pull requests skip the real review.
- [SHA-pinned reusable workflows](sha-pinned-reusable-workflows.md) - The repository rule that every uses reference in .github/workflows points to a full 40-character commit SHA with a same-line
