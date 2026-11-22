# git shortlog

The `git shortlog` command summarizes Git commit history, grouping commits by author.

## 1. Show commits grouped by author

```bash
git shortlog
```

Displays a summary of commits grouped by author.

## 2. Show commit counts by author

```bash
git shortlog -s
```

Shows only the number of commits for each author.

## 3. Show commit counts with author names

```bash
git shortlog -sn
```

Shows commit counts and sorts authors by the number of commits.

## 4. Show commits for the current branch

```bash
git shortlog HEAD
```

Summarizes commits reachable from the current `HEAD`.

## 5. Show commits in all branches

```bash
git shortlog --all
```

Summarizes commits reachable from all references.

## Summary

| Command | Description |
|---|---|
| `git shortlog` | Group commits by author |
| `git shortlog -s` | Show commit counts |
| `git shortlog -sn` | Sort authors by commit count |
| `git shortlog HEAD` | Summarize current branch history |
| `git shortlog --all` | Include all references |

**Note:** Commit counts are not necessarily a measure of the amount or quality of work performed by each author.