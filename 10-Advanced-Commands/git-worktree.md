# git worktree

The `git worktree` command allows you to work with multiple working directories connected to the same Git repository.

## 1. List all worktrees

```bash
git worktree list
```

Displays all working directories associated with the repository.

## 2. Add a worktree for an existing branch

```bash
git worktree add ../project-feature feature/login
```

Creates a new working directory for the existing `feature/login` branch.

## 3. Create a worktree with a new branch

```bash
git worktree add -b feature/payment ../project-payment
```

Creates a new branch named `feature/payment` and checks it out in a new directory.

## 4. Remove a worktree

```bash
git worktree remove ../project-feature
```

Removes the specified worktree.

## 5. Clean up stale worktree information

```bash
git worktree prune
```

Removes administrative information about worktrees that no longer exist.

## Summary

| Command | Description |
|---|---|
| `git worktree list` | List worktrees |
| `git worktree add` | Add a worktree |
| `git worktree add -b` | Create a branch and worktree |
| `git worktree remove` | Remove a worktree |
| `git worktree prune` | Clean stale worktree information |

**Important Notes:**
- Each worktree has its own working directory.
- A branch generally cannot be checked out in multiple worktrees at the same time.
- Removing a worktree does not delete the branch itself.
- Commit history and repository objects are shared between worktrees.