# git mv

The `git mv` command renames or moves a file while staging the change for the next commit.

## 1. Rename a file

```bash
git mv old-name.txt new-name.txt
```

Renames a file.

## 2. Move a file into a directory

```bash
git mv file.txt docs/
```

Moves `file.txt` into the `docs` directory.

## 3. Rename and move a file

```bash
git mv old-name.txt docs/new-name.txt
```

Moves the file into `docs` and changes its name.

## 4. Check the staged changes

```bash
git status
```

Shows the rename or move as a staged change.

## 5. Commit the change

```bash
git commit -m "Rename or move file"
```

Saves the staged change in the repository history.

## Summary

| Command | Description |
|---|---|
| `git mv old.txt new.txt` | Rename a file |
| `git mv file.txt docs/` | Move a file |
| `git mv old.txt docs/new.txt` | Move and rename a file |
| `git status` | Check staged changes |

**Note:** `git mv` automatically stages the change. You do not need to run `git add` for that rename or move.