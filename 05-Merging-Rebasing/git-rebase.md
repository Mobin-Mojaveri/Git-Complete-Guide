# git rebase

## Description
The `git rebase` command moves or replays commits from one branch onto another base commit.

## Syntax

```bash
git rebase <branch-name>
```

## Examples

### Rebase a feature branch onto main

```bash
git switch feature/login
git rebase main
```

### Continue after resolving conflicts

```bash
git add .
git rebase --continue
```

### Abort a rebase

```bash
git rebase --abort
```

### Skip the current commit

```bash
git rebase --skip
```

## What Does It Do?

- Replays commits on a new base.
- Can create a linear project history.
- May require resolving conflicts.
- Creates new commit IDs for replayed commits.

## Important Notes

- Avoid rebasing commits that other people are already using.
- Resolve conflicts before continuing.
- Use `git rebase --abort` to cancel an ongoing rebase.