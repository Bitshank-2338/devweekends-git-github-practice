# Git & GitHub Practice — Git Learning Journal

A small practice repository for learning **Git and GitHub fundamentals**: initialising a
repo, staging, committing, branching, pull requests, and resolving a merge conflict.

The website itself is a tiny "Git Learning Journal" page. The real learning happens in the
Git workflow documented below and in [`GIT_EXERCISE.md`](GIT_EXERCISE.md).

## Objective

Practice a realistic Git and GitHub workflow end to end:

- Initialise a repository and make meaningful commits.
- Work on **at least two feature branches**.
- Merge branches through **GitHub pull requests**.
- Deliberately create and then **resolve a merge conflict**.
- Understand the difference between **merge and rebase**.

## Git Commands Practised

| Command | What it does |
|---|---|
| `git init` | Start tracking a folder as a Git repository |
| `git status` | See what has changed and what is staged |
| `git add <file>` | Move changes into the staging area |
| `git commit -m "..."` | Save a snapshot with a message |
| `git branch` | List branches |
| `git checkout -b <name>` | Create and switch to a new branch |
| `git checkout <name>` | Switch to an existing branch |
| `git merge <branch>` | Merge another branch into the current one |
| `git remote add origin <url>` | Connect the repo to GitHub |
| `git push` / `git pull` | Send / receive commits to and from GitHub |
| `git log --oneline --graph --all` | View the commit history visually |

## Branching Exercise

Two feature branches are used:

1. **`feature/about-section`** — adds a personal note to the About section, merged via PR #1.
2. **`feature/conflict-demo`** — used to create and resolve a deliberate merge conflict, merged via PR #2.

Exact steps are in [`GIT_EXERCISE.md`](GIT_EXERCISE.md).

## Pull Request Evidence

> Fill this in after you complete the exercise. Do not add fake links.

- PR #1 (about-section → main): https://github.com/Bitshank-2338/devweekends-git-github-practice/pull/1
- PR #2 (conflict-demo → main): https://github.com/Bitshank-2338/devweekends-git-github-practice/pull/2

Screenshots:

- `![PR 1 merged](screenshots/pr-1.png)`
- `![PR 2 merged](screenshots/pr-2.png)`

## Merge Conflict Exercise

A conflict is created on purpose by changing the **same footer line** differently on
`main` and on `feature/conflict-demo`, then merging `main` into the feature branch.

The conflict is resolved by hand by removing the conflict markers
(`<<<<<<<`, `=======`, `>>>>>>>`) and keeping one final line. See Steps 6–9 in
[`GIT_EXERCISE.md`](GIT_EXERCISE.md).

## Merge vs Rebase

Both combine work from two branches, but they build history differently.

**Merge** keeps the exact history of both branches and adds a new *merge commit* that ties
them together. The history shows that two lines of work happened in parallel.

```
main:    A --- B --------- M
                \         /
feature:         C --- D
```

- ✅ Safe and non-destructive — nothing is rewritten.
- ✅ Good for shared/public branches.
- ➖ History can look "busy" with many merge commits.

**Rebase** moves your branch's commits so they start from the tip of another branch,
creating a straight line as if you'd branched later.

```
main:    A --- B
                \
feature (rebased): A --- B --- C' --- D'
```

- ✅ Produces a clean, linear history.
- ➖ Rewrites commit history (C and D become new commits C' and D').
- ⚠️ **Never rebase commits that others have already pulled** — it changes their history.

**Rule of thumb:** merge to combine shared branches; rebase to tidy up your *own* local
branch before sharing it.

## Repository History

After completing the exercise, view the history with:

```bash
git log --oneline --graph --all
```

You should see the initial commit, the two feature branches, both merges, and the commit
that resolved the conflict.

## What I Learned

- The three areas of Git: **working directory → staging area → repository**.
- How branches let you work safely without touching `main`.
- How pull requests make changes reviewable before they merge.
- What a merge conflict actually looks like and how to resolve one calmly.
- When to merge and when to rebase — and why rebasing shared history is risky.

## Files in this repo

```
devweekends-git-github-practice/
├── index.html          # The Git Learning Journal page
├── style.css           # Page styles
├── README.md           # This file
├── LEARNING_NOTES.md   # Concept notes in my own words
├── CONTRIBUTING.md     # How contributions/branches are named
├── GIT_EXERCISE.md     # Exact commands to complete the exercise
└── .gitignore
```

## How to run the page

Open `index.html` in your browser, or use VS Code **Live Server**.
