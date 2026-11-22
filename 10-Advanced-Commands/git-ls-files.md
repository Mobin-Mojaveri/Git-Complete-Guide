# git ls-files

The `git ls-files` command lists files tracked by Git.

## 1. List all tracked files

```bash
git ls-files
```

Displays all tracked files in the repository.

## 2. Show staged files

```bash
git ls-files --cached
```

Lists files currently in Git's index (staging area).

## 3. Show deleted tracked files

```bash
git ls-files --deleted
```

Lists tracked files that have been deleted from the working directory.

## 4. Show modified files

```bash
git ls-files --modified
```

Lists tracked files that have modifications in the working directory.

## 5. Show files matching a pattern

```bash
git ls-files "*.md"
```

Lists tracked Markdown files.

## Summary

| Command | Description |
|---|---|
| `git ls-files` | List tracked files |
| `git ls-files --cached` | List files in the index |
| `git ls-files --deleted` | List deleted tracked files |
| `git ls-files --modified` | List modified tracked files |
| `git ls-files "*.md"` | List tracked Markdown files |

**Note:** Untracked files are not included in the default output of `git ls-files`.