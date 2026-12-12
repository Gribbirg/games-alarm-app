# Release rehearsal

Run **Release dry run** manually from GitHub Actions on a reviewed revision.
Select `patch` for fixes, `minor` for compatible features or `major` for
incompatible changes. Check the proposed version against the latest
`vMAJOR.MINOR.PATCH` tag. The initial baseline is `v0.0.0`.

Check the workflow summary and any generated artifacts against the
[unreleased changes](../../CHANGELOG.md). Report failures in the pull request.

Keep the rehearsal read-only for repository contents. Do not create tags,
publish packages or releases, change versions in the repository or push commits.
Actual publication requires a separate decision and workflow.

Use [release-preview.yml](../../.github/workflows/release-preview.yml) for this check. Existing publication automation must never be used for a rehearsal.
