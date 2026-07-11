# Git & GitHub Exercise — Step-by-Step

Follow these steps **in order** to complete the Git and GitHub practice. Each command is
written out exactly. Replace `YOUR-USERNAME` with your GitHub username where it appears.

> Before you start: make sure Git is installed (`git --version`) and you have a GitHub account.

---

## Key terms (read this first)

- **Working directory** — the folder on your computer where you edit files.
- **Staging area** — a "waiting room" where you place changes you want to include in the next commit (you add files here with `git add`).
- **Repository (repo)** — the project's full history of commits, stored in the hidden `.git` folder.
- **Commit** — a saved snapshot of your staged changes, with a message describing what changed.
- **Branch** — a separate line of work. `main` is the default; feature branches let you work without touching `main`.
- **Remote** — a copy of the repo hosted elsewhere (here, on GitHub). `origin` is the usual name for it.
- **Pull request (PR)** — a GitHub request to merge one branch into another, where others can review the changes.
- **Merge** — combining the changes from one branch into another.
- **Rebase** — re-applying your commits on top of another branch to create a straighter history (see the README section for merge vs rebase).
- **Merge conflict** — happens when the same lines were changed differently on two branches, and Git needs you to choose what to keep.

---

## Step 1 — Initialise the repository and make the first commit

Open a terminal **inside this folder** (`devweekends-git-github-practice`) and run:

```bash
git init
git add .
git commit -m "Initial commit: Git Learning Journal starter"
```

Check your history at any time with:

```bash
git log --oneline
```

## Step 2 — Create the GitHub repository and connect it

1. On GitHub, click **New repository**.
2. Name it `devweekends-git-github-practice`.
3. **Do not** add a README, .gitignore, or license (you already have them).
4. Copy the commands GitHub shows for "push an existing repository", or run:

```bash
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/devweekends-git-github-practice.git
git push -u origin main
```

## Step 3 — Create the `feature/about-section` branch

```bash
git checkout -b feature/about-section
```

Make a small, visible change — for example, edit the paragraph inside the
`#about` section in `index.html` to add a sentence about why you started this journal.

Then stage, commit, and push:

```bash
git add index.html
git commit -m "Add personal note to about section"
git push -u origin feature/about-section
```

## Step 4 — Open and merge your first pull request

1. Go to your repo on GitHub. You'll see a **"Compare & pull request"** button — click it.
2. Base branch: `main`. Compare branch: `feature/about-section`.
3. Add a title and description, then click **Create pull request**.
4. Click **Merge pull request** → **Confirm merge**.
5. **Take a screenshot** of the merged PR page.

Back on your computer, update `main`:

```bash
git checkout main
git pull origin main
```

## Step 5 — Create the `feature/conflict-demo` branch

```bash
git checkout -b feature/conflict-demo
```

In `index.html`, find the footer line:

```html
<p>Built while learning Git &amp; GitHub · Dev Weekends practice project</p>
```

Change it **on this branch** to:

```html
<p>Built on the conflict-demo branch while practising Git.</p>
```

Commit and push:

```bash
git add index.html
git commit -m "Update footer text on conflict-demo branch"
git push -u origin feature/conflict-demo
```

## Step 6 — Create the conflict on `main`

Now change the **same footer line** differently on `main`:

```bash
git checkout main
```

Edit the same footer line to:

```html
<p>Built on the main branch while practising Git.</p>
```

Commit and push:

```bash
git add index.html
git commit -m "Update footer text on main branch"
git push origin main
```

## Step 7 — Trigger the merge conflict

Go back to the feature branch and merge `main` into it:

```bash
git checkout feature/conflict-demo
git merge main
```

Git will report a **conflict** in `index.html`.

## Step 8 — Resolve the conflict manually

Open `index.html`. You'll see conflict markers like this:

```html
<<<<<<< HEAD
<p>Built on the conflict-demo branch while practising Git.</p>
=======
<p>Built on the main branch while practising Git.</p>
>>>>>>> main
```

- `<<<<<<< HEAD` … `=======` is **your branch's** version.
- `=======` … `>>>>>>> main` is the version **coming from main**.

Delete the markers and keep one clear final line, for example:

```html
<p>Built while practising Git — footer resolved after a merge conflict.</p>
```

## Step 9 — Commit the resolution and push

```bash
git add index.html
git commit -m "Resolve footer merge conflict between main and conflict-demo"
git push origin feature/conflict-demo
```

## Step 10 — Open and merge the second pull request

1. On GitHub, open a pull request from `feature/conflict-demo` into `main`.
2. Merge it and confirm.
3. **Take a screenshot** of this merged PR too.

## Step 11 — Record your evidence

1. Save both PR screenshots (e.g. in a `screenshots/` folder).
2. Copy the two PR URLs.
3. Open `README.md` and paste the PR links under **Pull Request Evidence**.
4. Add the screenshot image links under the same section.

## Step 12 — Final check

```bash
git checkout main
git pull origin main
git log --oneline --graph --all
```

You should see a history with two merged branches and a resolved conflict. 🎉
