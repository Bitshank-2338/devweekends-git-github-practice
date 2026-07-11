# Learning Notes — Git & GitHub in my own words
Current learning focus: Git branches, pull requests, merging and collaboration.
These are plain-language notes to help me remember the core ideas. They're written the way
I'd explain them to a friend.

## The three areas

Git moves your changes through three places:

1. **Working directory** — the actual files I edit. Changes here are "unsaved" as far as Git is concerned.
2. **Staging area** — a shortlist of changes I want in my next commit. `git add` puts things here.
3. **Repository** — the saved history. `git commit` takes whatever is staged and stores it as a permanent snapshot.

> Think of it like packing a box: the room is the working directory, the box is the staging
> area, and putting the sealed box in storage is the commit.

## Commit

A commit is a labelled snapshot. Good commit messages describe *what changed and why*, in the
present tense, e.g. `Add contact form validation`. Small, focused commits are easier to read
and undo than one giant commit.

## Branch

A branch is an independent line of work. I create one with `git checkout -b feature/x`, do my
work there, and `main` stays untouched until I'm ready. This means I can experiment without
breaking the working version.

## Remote

A remote is a copy of the repo somewhere else — usually GitHub. `origin` is the default name
for it. `git push` uploads my commits; `git pull` downloads other people's.

## Pull request (PR)

A PR is how I propose merging my branch into another (usually `main`) on GitHub. It shows the
diff, lets people review and comment, and records the discussion. Merging the PR combines the
changes.

## Merge

Merging joins two branches together. If the branches changed different things, Git merges them
automatically. If they changed the same lines, I get a **merge conflict**.

## Merge conflict

A conflict means Git can't decide which version of a line to keep, so it asks me. It marks the
file like this:

```
<<<<<<< HEAD
my version
=======
their version
>>>>>>> other-branch
```

I edit the file to keep the correct final result, delete the `<<<<`, `====`, `>>>>` markers,
then `git add` and `git commit` to finish the merge.

## Rebase (short version)

Rebase re-applies my commits on top of another branch to keep history linear. It's great for
cleaning up my own branch, but I should **never rebase commits others already have**, because
it rewrites history.

## Handy commands I keep forgetting

```bash
git status                     # what's changed / staged
git log --oneline              # compact history
git log --oneline --graph --all# see branches visually
git diff                       # see unstaged changes
git restore <file>             # discard changes in a file
git branch -d <name>           # delete a merged branch
```
