# Branch and Merge Practice

## Objective

Learn how to create branches, switch between them, and merge changes.

## Tasks

1. Create a new repository named `branch-practice`.
2. Initialize Git and create an initial commit.
3. Create a branch named `feature/login`.
4. Switch to the new branch.
5. Create a file named `login.txt`.
6. Commit your changes.
7. Switch back to `main`.
8. Merge `feature/login` into `main`.
9. Check the commit history.

## Commands to Practice

```bash
git init
git add .
git commit -m "Initial commit"
git branch feature/login
git switch feature/login
git switch main
git merge feature/login
git branch
git log --oneline
```

## Challenge

1. What is a branch?
2. What does `git switch` do?
3. What happens when you merge a branch?
4. What is the difference between `git merge` and `git rebase`?

## Completion Checklist

- [ ] Repository created
- [ ] Initial commit created
- [ ] Feature branch created
- [ ] Switched to feature branch
- [ ] New file committed
- [ ] Merged feature branch into main
- [ ] Commit history checked