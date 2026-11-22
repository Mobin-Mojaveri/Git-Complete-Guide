# git fetch

## Description
The `git fetch` command downloads new commits and references from a remote repository without integrating them into the current branch.

## Syntax

```bash
git fetch <remote>
```

## Examples

### Fetch from origin

```bash
git fetch origin
```

### Fetch all remotes

```bash
git fetch --all
```

### Fetch and remove deleted remote-tracking branches

```bash
git fetch --prune
```

### Fetch a specific branch

```bash
git fetch origin main
```

## What Does It Do?

- Downloads new remote commits.
- Updates remote-tracking branches.
- Does not automatically merge changes into your current branch.
- Lets you inspect remote changes before integrating them.

## Important Notes

- `git fetch` is safer when you want to inspect changes first.
- Use `git merge` or `git rebase` to integrate fetched changes.
- `git pull` fetches and then integrates changes.