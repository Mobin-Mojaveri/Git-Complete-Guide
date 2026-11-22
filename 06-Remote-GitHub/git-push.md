# git push

## Description
The `git push` command uploads local commits to a remote repository.

## Syntax

```bash
git push <remote> <branch>
```

## Examples

### Push a branch

```bash
git push origin main
```

### Push a new branch and set upstream

```bash
git push -u origin feature/login
```

### Push all branches

```bash
git push --all origin
```

### Push tags

```bash
git push origin --tags
```

### Delete a remote branch

```bash
git push origin --delete feature/login
```

## What Does It Do?

- Uploads local commits.
- Updates the remote branch.
- Can publish a new branch.
- Can upload tags.

## Important Notes

- Your local commits must exist before they can be pushed.
- `origin` is a common remote name.
- `main` is a common branch name.
- Avoid force pushing shared branches unless you understand the consequences.