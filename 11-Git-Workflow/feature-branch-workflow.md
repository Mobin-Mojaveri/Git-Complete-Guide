# Feature Branch Workflow

Feature Branch Workflow is a Git workflow where every new feature or task is developed in a separate branch.

## 1. Start from the main branch

```bash
git switch main
git pull origin main
```

Updates the local main branch.

## 2. Create a feature branch

```bash
git switch -c feature/login
```

Creates and switches to a new feature branch.

## 3. Make changes

Edit or create the required project files.

## 4. Stage changes

```bash
git add .
```

Stages the modified and new files.

## 5. Commit changes

```bash
git commit -m "Add login feature"
```

Creates a commit for the feature.

## 6. Push the feature branch

```bash
git push -u origin feature/login
```

Pushes the branch to GitHub.

## 7. Create a Pull Request

Open GitHub and create a Pull Request:

- Base branch: `main`
- Compare branch: `feature/login`

## 8. Review and merge

Review the code, address requested changes, and merge the Pull Request.

## 9. Update the local main branch

```bash
git switch main
git pull origin main
```

Gets the merged changes.

## 10. Delete the feature branch

```bash
git branch -d feature/login
```

Deletes the local feature branch after merging.

## Workflow Summary

1. Update main.
2. Create a feature branch.
3. Develop the feature.
4. Stage and commit changes.
5. Push the branch.
6. Create a Pull Request.
7. Review and merge.
8. Update main.
9. Delete the feature branch.

**Best Practice:** Avoid developing new features directly on the main branch. Use separate branches to keep development organized.