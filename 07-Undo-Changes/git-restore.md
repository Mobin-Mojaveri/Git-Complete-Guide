# git restore

## Description
The `git restore` command restores files in the working directory or removes them from the staging area.

## Syntax

```bash
git restore <file-name>
```

## Examples

### Discard unstaged changes in a file

```bash
git restore README.md
```

### Restore all unstaged changes

```bash
git restore .
```

### Unstage a file without deleting its changes

```bash
git restore --staged README.md
```

### Restore a file from a specific commit

```bash
git restore --source=<commit-id> README.md
```

## What Does It Do?

- Discards unstaged changes.
- Removes files from the staging area.
- Restores files from a selected commit.

## Important Notes

- `git restore README.md` can permanently discard unstaged changes in that file.
- `git restore --staged` removes a file from staging but keeps its working-directory changes.
- Check `git status` before and after using this command.