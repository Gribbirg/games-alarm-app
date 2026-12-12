# Testing

1. Reproduce the problem or define an observable acceptance criterion.
2. Cover the changed behavior and at least one relevant boundary or failure case. For a regression, verify that the test fails before the fix.
3. Isolate files and external services. Use temporary directories and deterministic fixtures.
4. Run the focused tests first, then the checks listed in the [README](../../README.md) and applicable CI workflow.
5. Record commands, results and any checks you could not run in the pull request. For manual checks include the setup and expected result.
