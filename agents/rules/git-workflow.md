# Git workflow

1. Inspect `git status --short --branch`. Preserve existing work. Run `git fetch origin`. Start a new change from current `origin/master` with `git switch -c fix/empty-input origin/master`, substituting a [suitable branch name](naming.md).
2. Stage only intended files. Review `git diff --cached` and run `git diff --cached --check` before committing.
3. Never commit directly to `master` or push to `master`. Push only the topic branch and open a pull request targeting `master`.
4. Include the motivation, checks, results and migration risks. Resolve review comments and wait for required checks.
5. A maintainer manually squash-merges the approved PR using its Conventional Commits title. Do not enable auto-merge.
