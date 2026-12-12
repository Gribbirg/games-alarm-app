# Working on games-alarm-app

Read the [README](README.md) and [contribution guide](CONTRIBUTING.md) first.
Use a topic branch and a pull request. Never commit or push directly to `master`.
Leave squash merging to a maintainer. Do not enable auto-merge.

## Shared rules

- [Git workflow](agents/rules/git-workflow.md) and [naming](agents/rules/naming.md)
- [Code quality](agents/rules/code-quality.md) and [testing](agents/rules/testing.md)
- [Documentation](agents/rules/documentation.md) and [release rehearsal](agents/rules/releases.md)

Check Markdown links, YAML syntax and the staged diff with `git diff --cached --check`.
Document new build or test commands in both READMEs when adding a stack.

Follow the [project-specific conventions](CLAUDE.md) as well.

Read the [game guide](.claude/rules/games.md), [versioning rules](.claude/rules/versioning.md), [changelog requirements](.claude/rules/changelog.md) and [CI instructions](.claude/rules/ci.md). Add a Russian changelog fragment for every PR. Wait for Build before merging.
