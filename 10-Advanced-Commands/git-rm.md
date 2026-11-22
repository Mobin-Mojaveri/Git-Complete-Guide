# git rm

The `git rm` command removes files from the working directory and stages their deletion.

## 1. Remove a file

```bash
git rm file.txt
```

Deletes the file and stages its removal.

## 2. Remove a file from Git but keep it locally

```bash
git rm --cached file.txt
```

Removes the file from Git tracking but keeps it in the working directory.

## 3. Remove a directory

```bash
git rm -r folder/
```

Removes a directory and its tracked files recursively.

## 4. Check the changes

```bash
git status
```

Shows the staged deletion.

## 5. Commit the deletion

```bash
git commit -m "Remove unnecessary file"
```

Saves the deletion in the repository history.

## Summary

| Command | Description |
|---|---|
| `git rm file.txt` | Delete and stage a file |
| `git rm --cached file.txt` | Stop tracking but keep the local file |
| `git rm -r folder/` | Remove a directory recursively |
| `git status` | Check staged changes |

**Note:** Be careful with `git rm`. The deletion becomes part of the next commit. Use `git rm --cached` when you want to keep the local file but stop tracking it.