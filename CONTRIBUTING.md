# How to Contribute

This guide shows how we work together with Git. Follow the steps in order each time you work on the project.

**The one rule:** never work directly on `main`. Always use your own branch and open a pull request.

## First time only: get the project

Do this once on your computer.

```bash
git clone https://github.com/abdulhakimfedlu/DMDDColab.git
cd DMDDColab
```

Then set up Python by following "How to Run" in the [README](README.md).

## Step 1: Pull the latest `main`

**When:** every time, before you start a new piece of work.

```bash
git switch main
git pull origin main
```

This gives you the newest work from the team.

## Step 2: Make your branch

**When:** right after Step 1, before you change any file.

```bash
git switch -c your-name-task
```

Use your name and a short word for the task, for example `fikir-wfp-validation`.

If you already made the branch earlier, switch to it and bring in the latest `main`:

```bash
git switch your-name-task
git merge main
```

## Step 3: Commit your work

**When:** each time you finish a small part that works. For a notebook, run all the cells and save it first.

See what you changed:

```bash
git status
```

Add the files you want to save, then commit them:

```bash
git add notebook_decision_tree/04_eda.ipynb
git commit -m "Add regional volatility chart to notebook 04"
```

Add files by name so you do not commit something by mistake. Write a message that says what you did. "Fix wheat unit error in notebook 02" is good. "update" is not.

## Step 4: Push your branch

**When:** after you commit, and at the end of each day so your work is backed up.

The first time you push a branch:

```bash
git push -u origin your-name-task
```

After that, this is enough:

```bash
git push
```

## Step 5: Open a pull request

**When:** your task is finished and pushed.

1. Open the [project on GitHub](https://github.com/abdulhakimfedlu/DMDDColab).
2. Click **Compare & pull request**. If you do not see it, open the **Pull requests** tab and click **New pull request**.
3. Check that **base** is `main` and **compare** is your branch.
4. Write a short title and say what you did.
5. Click **Create pull request** and ask a teammate to review it.

If you are asked to change something, repeat Steps 3 and 4. The pull request updates by itself.

## Step 6: After it is merged

**When:** your pull request has been merged into `main`.

Go back to Step 1 and make a new branch for your next task.

## If something goes wrong

**Git says there is a conflict.** You and a teammate changed the same lines. Open the file, look for the `<<<<<<<` and `>>>>>>>` marks, keep the correct lines and delete the marks. Then run:

```bash
git add the-file-you-fixed
git commit
```

Notebook conflicts are hard to fix by hand, so agree on who is editing a notebook before you start.

**You changed files on `main` but have not committed yet.** Make a branch now and your changes will move with you:

```bash
git switch -c your-name-task
```

## Do not commit

- The `.venv/` folder (already in `.gitignore`)
- The `Data Mining Exam/` folder (already in `.gitignore`)
- Passwords or other private information
