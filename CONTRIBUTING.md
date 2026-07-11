# Contributing Guide

This is a personal learning repository, but it follows a few simple conventions so the Git
history stays clean and easy to read.

## Branch naming

Use short, descriptive branch names with a prefix:

- `feature/...` for new content or features — e.g. `feature/about-section`
- `fix/...` for corrections — e.g. `fix/footer-typo`
- `docs/...` for documentation-only changes — e.g. `docs/update-readme`

## Commit messages

- Write in the present tense: **"Add about section"**, not "Added about section".
- Keep the first line under ~50 characters.
- Explain *what* and *why*, not every detail of *how*.

Examples:

```
Add personal note to about section
Resolve footer merge conflict between main and conflict-demo
Update README with pull request links
```

## Workflow

1. Create a branch from an up-to-date `main`.
2. Make focused commits.
3. Push the branch and open a pull request into `main`.
4. Review the diff, then merge.
5. Delete the branch after it's merged.

## Before opening a pull request

- Run the page (`index.html`) and check it still works.
- Make sure there are no leftover conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`).
- Give the PR a clear title and short description.
