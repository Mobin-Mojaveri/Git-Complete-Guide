# git reflog

## Description
The `git reflog` command displays a local log of changes to HEAD and branch references.

## Syntax

```bash id="s2mf43"
git reflog
```

## Examples

### Show HEAD history

```bash id="u4d3zp"
git reflog
```

### Show the last 5 entries

```bash id="8qj1ae"
git reflog -5
```

### Show reflog for a specific branch

```bash id="4zkp7j"
git reflog show main
```

### Recover a previous HEAD state

```bash id="d1f5gb"
git reset --hard HEAD@{2}
```

## What Does It Do?

- Records local updates to HEAD.
- Helps find previous commit positions.
- Can help recover work after reset or branch changes.

## Important Notes

- Reflog is local to your repository.
- Reflog entries expire according to Git's expiration settings.
- Recovery commands such as `reset --hard` can discard current work.
- Inspect the reflog before attempting recovery.