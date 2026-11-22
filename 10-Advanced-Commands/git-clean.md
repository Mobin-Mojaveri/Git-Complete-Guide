# git clean

The `git clean` command removes untracked files and directories from the working directory.

## 1. Preview files that will be deleted

```bash
git clean -n
```

Shows which untracked files would be removed without deleting them.

## 2. Delete untracked files

```bash
git clean -f
```

Deletes untracked files.

## 3. Preview untracked files and directories

```bash
git clean -nd
```

Shows untracked files and directories that would be removed.

## 4. Delete untracked files and directories

```bash
git clean -fd
```

Deletes untracked files and directories.

## 5. Delete ignored files too

```bash
git clean -fdX
```

Deletes ignored files and directories.

## Important Warning

`git clean` can permanently delete files that Git does not track.

Always run `git clean -n` or `git clean -nd` first to preview what will be deleted.

## Summary

| Command | Description |
|---|---|
| `git clean -n` | Preview untracked files |
| `git clean -f` | Delete untracked files |
| `git clean -nd` | Preview files and directories |
| `git clean -fd` | Delete files and directories |
| `git clean -fdX` | Delete ignored files too |