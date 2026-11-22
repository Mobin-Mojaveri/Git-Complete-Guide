# git revert

## Description
The `git revert` command creates a new commit that reverses the changes introduced by an earlier commit.

## Syntax

```bash
git revert <commit-id>
```

## Examples

### Revert the latest commit

```bash
git revert HEAD
```

### Revert a specific commit

```bash
git revert a1b2c3d
```

### Revert without opening the editor

```bash
git revert --no-edit HEAD
```

### Revert a merge commit

```bash
git revert -m 1 <merge-commit-id>
```

## What Does It Do?

- Creates a new commit.
- Reverses changes from an earlier commit.
- Preserves the existing commit history.
- Can be used safely on shared branches more often than reset.

## Important Notes

- Reverting does not delete the original commit.
- A revert can produce merge conflicts.
- For merge commits, you must specify the mainline parent using `-m`.
- Review the changes before completing a revert.