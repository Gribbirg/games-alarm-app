# Contributing to games-alarm-app

## Everyday workflow

Read [AGENTS.md](AGENTS.md) and follow the [Git workflow](agents/rules/git-workflow.md).
Use [English Conventional Commits](agents/rules/naming.md) for commits and PR
titles. Work on one topic per branch, for example `fix/empty-input`.

Run the [project checks](README.md), review the staged diff and describe your
verification in the PR. Update the [English](README.md) and [Russian](README.ru.md) READMEs and
a [Russian changelog fragment](changelogs/README.md) for every PR. The release workflow manages CHANGELOG.md.

Open a pull request against `master`. Never commit or push directly to `master`.
A maintainer reviews the result and selects **Squash and merge** manually.
Do not enable auto-merge. Repository owners should configure branch protection
to require pull requests and passing checks. These files alone do not enforce
GitHub settings.

## Local push guard

Review [.githooks/pre-push](.githooks/pre-push) before enabling it in a fresh clone.
If you have no custom hook manager, run `git config --local core.hooksPath .githooks`.
The hook checks destination refs and rejects direct pushes to `master`.
For a project first committed on Windows, stage the hook with
`git add --chmod=+x .githooks/pre-push` so Unix clones can run it too.
