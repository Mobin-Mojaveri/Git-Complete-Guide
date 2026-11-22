# Forking Workflow

Forking Workflow is a collaboration model where developers create their own copies of another repository and contribute changes through Pull Requests.

## 1. Fork a repository

Open a repository on GitHub and click the **Fork** button.

This creates a copy of the original repository under your GitHub account.

## 2. Clone your fork

```bash
git clone https://github.com/your-username/project.git
cd project
```

Downloads your fork to your computer.

## 3. Add the original repository as upstream

```bash
git remote add upstream https://github.com/original-owner/project.git
```

Connects your local repository to the original project.

## 4. Check remotes

```bash
git remote -v
```

Displays the `origin` and `upstream` remotes.

- `origin`: Your fork.
- `upstream`: The original repository.

## 5. Create a feature branch

```bash
git switch -c feature/new-feature
```

Creates a separate branch for your contribution.

## 6. Make changes and commit

```bash
git add .
git commit -m "Add new feature"
```

Stages and commits your changes.

## 7. Push to your fork

```bash
git push -u origin feature/new-feature
```

Uploads your branch to your GitHub fork.

## 8. Create a Pull Request

Open your fork on GitHub and create a Pull Request:

- Base repository: Original repository.
- Base branch: `main`.
- Head repository: Your fork.
- Compare branch: `feature/new-feature`.

## 9. Synchronize your fork

Fetch updates from the original repository:

```bash
git fetch upstream
```

Update your local main branch:

```bash
git switch main
git merge upstream/main
```

Push the updated main branch to your fork:

```bash
git push origin main
```

## Workflow Summary

1. Fork the original repository.
2. Clone your fork.
3. Add the original repository as upstream.
4. Create a feature branch.
5. Make changes and commit.
6. Push to your fork.
7. Create a Pull Request.
8. Synchronize your fork when needed.

**Important Note:** Forking creates an independent GitHub repository under your account. Changes are not automatically sent to the original repository; a Pull Request is used to propose them.