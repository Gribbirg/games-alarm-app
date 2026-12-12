# Branches, commits and pull requests

Write names and summaries in English. Use one of these types for branches,
commits and pull requests.

- `feat`, `fix`, `perf` for features, fixes and performance changes
- `docs`, `test`, `style`, `refactor` for documentation, tests, formatting and restructuring
- `build`, `ci`, `chore`, `revert` for builds, automation, maintenance and reversions

Name a branch `<type>/<short-description>`. Use lowercase ASCII letters and
digits with single hyphens between words, as in `fix/empty-input`.

Use Conventional Commits for every commit subject and PR title.
The format is `<type>(<scope>)!: <summary>`. Scope and `!` are optional.
Use the same lowercase word format for scopes. Write an imperative summary
without a final period. Mark breaking changes with `!` and explain migration
in the body.

```text
fix: reject empty input
test(parser): cover trailing spaces
feat(config)!: replace the legacy format
```
