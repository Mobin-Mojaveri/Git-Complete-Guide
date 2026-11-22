# git rev-parse

The `git rev-parse` command helps resolve Git references and inspect repository information.

## 1. Show the current commit hash

```bash
git rev-parse HEAD
```

Displays the full object ID of the current commit.

## 2. Show the short commit hash

```bash
git rev-parse --short HEAD
```

Displays an abbreviated commit hash.

## 3. Show the current branch name

```bash
git branch --show-current
```

Displays the name of the current branch. This is a Git branch command, not a `rev-parse` option.

## 4. Show the repository root directory

```bash
git rev-parse --show-toplevel
```

Displays the absolute path of the repository's root directory.

## 5. Check whether the repository is inside a Git work tree

```bash
git rev-parse --is-inside-work-tree
```

Returns `true` when the current directory is inside a working tree.

## 6. Resolve a branch reference

```bash
git rev-parse main
```

Resolves `main` to the object ID it references.

## Summary

| Command | Description |
|---|---|
| `git rev-parse HEAD` | Show current commit hash |
| `git rev-parse --short HEAD` | Show short commit hash |
| `git rev-parse --show-toplevel` | Show repository root |
| `git rev-parse --is-inside-work-tree` | Check working tree |
| `git rev-parse main` | Resolve a branch reference |

**Note:** `git rev-parse` is useful in scripts and troubleshooting because it resolves Git names into object IDs and displays repository paths.