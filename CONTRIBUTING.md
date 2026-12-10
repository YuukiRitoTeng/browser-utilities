# Contributing

Thanks for helping improve Browser Utilities.

## Before opening a change

1. Check existing issues and pull requests to avoid duplicate work.
2. Keep changes focused on one problem.
3. Do not include passwords, API keys, session cookies, student records, or other private data in commits, screenshots, logs, or issues.
4. Prefer native browser APIs and existing project patterns. Avoid adding dependencies unless they are necessary.

## Branch and commit workflow

- Create a short-lived branch from `main`; do not push routine work directly to `main`.
- Use descriptive branch names such as `fix/download-retry` or `docs/install-guide`.
- Use clear commit subjects, preferably with a prefix: `feat:`, `fix:`, `docs:`, `test:`, or `chore:`.
- Open a pull request for review. Link the related issue when one exists.
- Keep the pull request small enough to review and explain compatibility impacts.

## Validation

- Test the affected userscript or extension in the supported browser where possible.
- For UI changes, include a screenshot or short recording with private information removed.
- For behavior changes, describe the test steps and observed result.
- Do not report tests as passing unless they were actually run.

## Review and release

- The repository maintainer is the default code owner (see `.github/CODEOWNERS`).
- Address review comments before merging.
- Releases should describe user-visible changes and include installation or migration notes when needed.
