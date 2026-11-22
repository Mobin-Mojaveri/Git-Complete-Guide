# git show

## Description
The `git show` command displays detailed information about a commit.

## Syntax

```bash
git show <commit-id>
```

## Examples

### Show the latest commit

```bash
git show
```

### Show a specific commit

```bash
git show a1b2c3d
```

### Show only the commit summary

```bash
git show --stat
```

### Show a specific file from a commit

```bash
git show a1b2c3d:README.md
```

## What Does It Show?

- Commit information
- Author and date
- Commit message
- Files changed
- Added and removed lines

## Important Note

`git show` is useful when you want to inspect exactly what happened in a particular commit.
