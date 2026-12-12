# Code quality

- Keep each change focused on one observable outcome. Preserve unrelated edits.
- Follow the formatter and conventions of the affected module. Give new abstractions a specific responsibility.
- Validate external input before changing state. On failure, identify the operation and explain how to recover.
- Keep secrets, private data and machine-specific paths out of source, logs and examples.
- Explain the need for new dependencies in the pull request. Include relevant lockfile changes.
