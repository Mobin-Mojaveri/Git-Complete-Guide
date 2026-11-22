# GitHub and Remote Practice

## Objective

Practice connecting a local Git repository to GitHub and synchronizing changes.

## Tasks

1. Create a new repository on GitHub named `github-practice`.
2. Create a local folder named `github-practice`.
3. Initialize Git in the local folder.
4. Create a `README.md` file.
5. Create your first commit.
6. Connect the local repository to GitHub using `git remote add`.
7. Push your code to GitHub.
8. Make a change on GitHub.
9. Download remote changes using `git fetch`.
10. Integrate remote changes using `git pull`.
11. Check your remote repository configuration.

## Commands to Practice

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/USERNAME/github-practice.git
git remote -v
git push -u origin main
git fetch origin
git pull origin main
git status
```

Replace `USERNAME` with your GitHub username.

## Challenge

1. What is the difference between `git fetch` and `git pull`?
2. What does `git remote -v` show?
3. What does `git push` do?
4. Why do we use `-u` with the first push?

## Completion Checklist

- [ ] GitHub repository created
- [ ] Local repository initialized
- [ ] First commit created
- [ ] Remote connected
- [ ] Code pushed to GitHub
- [ ] Remote changes fetched
- [ ] Changes pulled successfully
- [ ] Remote configuration checked