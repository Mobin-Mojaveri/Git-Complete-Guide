# git switch

## Description
The `git switch` command is used to switch between Git branches.

## Syntax

```bash
git switch <branch-name>
```

## Examples

### Switch to an existing branch

```bash
git switch main
```

### Create and switch to a new branch

```bash
git switch -c feature/login
```

### Switch to the previous branch

```bash
git switch -
```

## What Does It Do?

- Changes the current branch.
- Updates the working directory to match the selected branch.
- Can create a new branch using `-c`.

## Important Notes

- `git switch` was introduced in Git 2.23.
- Uncommitted changes may prevent switching if they would be overwritten.
- `git switch` is focused on branch switching, unlike the older `git checkout` command.