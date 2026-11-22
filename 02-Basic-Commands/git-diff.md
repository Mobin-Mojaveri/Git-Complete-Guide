# git diff

## Description
The `git diff` command displays differences between files, commits, and the staging area.

## Syntax

```bash
git diff
```

## Examples

### Show unstaged changes

```bash
git diff
```

### Show staged changes

```bash
git diff --staged
```

### Compare two branches

```bash
git diff main feature/login
```

### Compare two commits

```bash
git diff commit1 commit2
```

### Show only changed file names

```bash
git diff --name-only
```

### Show a summary of changes

```bash
git diff --stat
```

## What Does It Do?

- Shows added lines.
- Shows deleted lines.
- Compares different versions of files.
- Helps review changes before committing.

## Important Notes

- Lines beginning with `+` represent additions.
- Lines beginning with `-` represent deletions.
- `git diff` without arguments shows unstaged changes.