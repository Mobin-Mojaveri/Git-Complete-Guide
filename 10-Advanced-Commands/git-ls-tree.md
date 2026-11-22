# git ls-tree

The `git ls-tree` command displays the contents of a Git tree object, showing files and directories stored in a commit.

## 1. Show the current commit tree

```bash
git ls-tree HEAD
```

Displays the files and directories at the root of the current commit.

## 2. Show all files recursively

```bash
git ls-tree -r HEAD
```

Lists files in the current commit, including files inside subdirectories.

## 3. Show object IDs

```bash
git ls-tree HEAD
```

Displays each entry's object ID, file mode, object type, and name.

## 4. Show a specific directory

```bash
git ls-tree HEAD docs/
```

Displays the contents of the `docs/` directory in the current commit.

## 5. Show full object IDs

```bash
git ls-tree --full-tree HEAD
```

Interprets the given path from the repository root.

## Summary

| Command | Description |
|---|---|
| `git ls-tree HEAD` | Show root tree entries |
| `git ls-tree -r HEAD` | List files recursively |
| `git ls-tree HEAD docs/` | Show a directory's entries |
| `git ls-tree --full-tree HEAD` | Interpret paths from repository root |

**Note:** `git ls-tree` displays committed content. It does not show uncommitted changes in the working directory.