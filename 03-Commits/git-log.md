# git log

## Description
The `git log` command displays the commit history of a Git repository.

## Syntax

```bash
git log
```

## Examples

### Show full commit history

```bash
git log
```

### Show commits in one line

```bash
git log --oneline
```

### Show commit history as a graph

```bash
git log --oneline --graph --all
```

### Show the last 3 commits

```bash
git log -3
```

### Show commits with file changes

```bash
git log --stat
```

## What Does It Show?

- Commit ID
- Author
- Date
- Commit message

## Important Note

`git log` only displays repository history. It does not modify commits or files.