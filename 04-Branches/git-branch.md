# git branch

## Description
The `git branch` command is used to list, create, and delete branches.

## Syntax

```bash
git branch
```

## Examples

### List all local branches

```bash
git branch
```

### List all branches (local and remote)

```bash
git branch -a
```

### Create a new branch

```bash
git branch feature/login
```

### Delete a branch

```bash
git branch -d feature/login
```

### Force delete a branch

```bash
git branch -D feature/login
```

### Rename the current branch

```bash
git branch -m new-branch-name
```

## Important Notes

- The asterisk (*) identifies the current branch.
- Creating a branch does not automatically switch to it.
- A branch is a separate line of development.