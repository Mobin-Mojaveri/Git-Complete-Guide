# git stash

## Description
The `git stash` command temporarily saves changes that have not been committed.

## Syntax

```bash
git stash
```

## Examples

### Save current changes

```bash
git stash
```

### Save changes with a message

```bash
git stash push -m "My temporary changes"
```

### List all stashes

```bash
git stash list
```

### Apply the latest stash

```bash
git stash apply
```

### Apply and remove the latest stash

```bash
git stash pop
```

### Delete a stash

```bash
git stash drop stash@{0}
```

### Delete all stashes

```bash
git stash clear
```

## What Does It Do?

- Temporarily saves working changes.
- Cleans the working directory.
- Allows switching branches.
- Lets you restore saved changes later.

## Important Notes

- `git stash` normally saves tracked-file changes.
- Use `git stash -u` to include untracked files.
- `apply` keeps the stash entry.
- `pop` applies changes and removes the stash entry if successful.
- `clear` deletes all stash entries.