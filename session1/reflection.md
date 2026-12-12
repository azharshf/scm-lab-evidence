# Session 1 Reflection

**Method:** All local work in this session was done using the Git command line (Terminal on macOS, Git 2.51.1). The GitHub Skills exercise was done in the browser.

## Q1. Why is a commit history useful when maintaining software?

A commit history records every change together with who made it, when, and why. This makes it possible to trace a problem back to the exact change that caused it. For example, if the student line in my README were wrong, I could run `git log` and `git show 59dc53d` and see that the commit "Add student name to README" introduced that line. In my own repository I actually got my matric number wrong at first, and the history would have shown exactly which commit to fix. In a real project the same idea is used to find when a bug first appeared and to undo only that change.

## Q2. What is the difference between Git and GitHub?

Git is the version control program that runs on my own computer. I used it to create `scm-lab-evidence` with `git init` and to commit, branch and merge without any internet connection. GitHub is an online service that hosts Git repositories and adds collaboration features such as pull requests and issues. My exercise repository `skills-introduction-to-github` was created and edited entirely on GitHub in the browser, while `scm-lab-evidence` was built locally with Git first and only uploaded to GitHub with `git push`.

## Q3. What risk does working on a branch with a pull request reduce?

Working on a branch keeps unfinished or wrong changes away from `main`, which other people rely on. A pull request adds a checkpoint where the change can be reviewed and checked before it is merged. In the exercise I first committed `PROFILE.md` to `main` by mistake, and the exercise bot did not accept it until I made the commit on `my-first-branch` and opened pull request #2. That showed me how easy it is to change `main` by accident, and why a team wants every change to go through a branch and a pull request.

## Q4. Which commands changed only my computer and which changed GitHub?

Commands that changed only my computer: `git init`, `git add`, `git commit`, `git switch`, `git merge`, `git branch -d`, `git restore` and `git config`. `git status`, `git diff` and `git log` only show information and change nothing. `git clone` and `git pull` download from GitHub but only change my local folders. The commands that changed GitHub were `git push -u origin main` from my original folder and `git push` from the teammate folder. The branch, commit, pull request and merge in the GitHub Skills exercise also changed GitHub, because I did them directly in the browser.

## Concept table (corrected after comparing with Appendix A)

| Term | My definition |
|---|---|
| Repository | A project folder together with the complete history of every change made to it. |
| Working tree (working directory) | The actual files I see and edit on my computer at this moment. |
| Staging area (index) | A waiting area where I put the changes I want to include in my next commit. |
| Commit | A saved snapshot of the staged changes, with a message, author, date and unique ID. |
| Branch | A movable pointer to a line of commits that lets me work on something separately from main. |
| Merge | Combining the commits from one branch into another branch. |
| Remote | A copy of the repository stored on another server, such as origin on GitHub. |
| Push / Pull / Clone | Push uploads my commits to the remote; pull downloads new commits and merges them; clone copies a remote repository to my computer for the first time. |
