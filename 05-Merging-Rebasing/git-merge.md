# git merge

## Description
The `git merge` command combines changes from another branch into the current branch.

## Syntax

```bash
git merge <branch-name>
```

## Examples

### Merge a feature branch into main

```bash
git switch main
git merge feature/login
```

### Merge with a custom commit message (when supported)

```bash
git merge --no-ff feature/login
```

### Abort a merge

```bash
git merge --abort
```

### View merge history

```bash
git log --oneline --graph --all
```

## What Does It Do?

- Combines changes from another branch.
- May create a merge commit.
- Can perform a fast-forward merge.
- May produce merge conflicts.

## Important Notes

- Switch to the destination branch before merging.
- Resolve conflicts before completing a conflicted merge.
- `git merge --abort` attempts to return to the state before the merge began.