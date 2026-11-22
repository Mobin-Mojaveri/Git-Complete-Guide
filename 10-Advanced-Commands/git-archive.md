# git archive

The `git archive` command creates an archive of files from a Git repository without including the `.git` directory.

## 1. Create a ZIP archive

```bash
git archive --format=zip HEAD -o project.zip
```

Creates a ZIP file containing the files from the current commit.

## 2. Create a TAR archive

```bash
git archive --format=tar HEAD -o project.tar
```

Creates a TAR archive of the current commit.

## 3. Archive a specific branch

```bash
git archive --format=zip main -o main.zip
```

Creates an archive from the `main` branch.

## 4. Archive a specific directory

```bash
git archive --format=zip HEAD docs/ -o docs.zip
```

Creates an archive containing only the `docs` directory.

## 5. Add a prefix to archived files

```bash
git archive --format=zip --prefix=project/ HEAD -o project.zip
```

Places the archived files inside a `project/` directory.

## Summary

| Command | Description |
|---|---|
| `git archive --format=zip HEAD -o project.zip` | Create ZIP archive |
| `git archive --format=tar HEAD -o project.tar` | Create TAR archive |
| `git archive main -o main.zip` | Archive a branch |
| `git archive HEAD docs/ -o docs.zip` | Archive a directory |
| `git archive --prefix=project/ HEAD -o project.zip` | Add a folder prefix |

**Note:** `git archive` exports committed files. It does not include uncommitted changes or the `.git` directory.