# git remote

## Description
The `git remote` command manages connections to remote repositories.

## Syntax

```bash
git remote
```

## Examples

### List remote repositories

```bash
git remote
```

### Show remote URLs

```bash
git remote -v
```

### Add a remote repository

```bash
git remote add origin https://github.com/username/project.git
```

### Rename a remote

```bash
git remote rename origin upstream
```

### Remove a remote

```bash
git remote remove origin
```

### Change a remote URL

```bash
git remote set-url origin https://github.com/username/new-project.git
```

## Important Notes

- `origin` is the conventional name for the primary remote.
- A remote is a connection to another repository.
- Removing a remote does not delete the repository on GitHub.
