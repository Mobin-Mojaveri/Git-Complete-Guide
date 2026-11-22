# git commit

## Description
The `git commit` command saves staged changes as a new commit in the repository history.

## Syntax

```bash
git commit -m "commit message"
```

## Examples

### Create a commit

```bash
git add .
git commit -m "Add project files"
```

### Commit with a descriptive message

```bash
git commit -m "Add Git command documentation"
```

### Open the commit message editor

```bash
git commit
```

## What Does It Do?

- Saves staged changes.
- Creates a new commit.
- Adds a unique commit ID.
- Records the author and commit message.

## Important Note

Only staged changes are included in the commit.

`git commit` does not upload changes to GitHub. Use `git push` for that.