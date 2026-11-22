# git fsck

The `git fsck` command checks the integrity and connectivity of objects in a Git repository.

## 1. Check repository integrity

```bash
git fsck
```

Checks the repository for missing or corrupted objects.

## 2. Perform a full check

```bash
git fsck --full
```

Performs a more thorough integrity check.

## 3. Find unreachable objects

```bash
git fsck --unreachable
```

Lists objects that cannot be reached from the repository's references.

## 4. Find dangling objects

```bash
git fsck --dangling
```

Reports unreachable objects that are not referenced by other objects.

## 5. Show all objects, including unreachable ones

```bash
git fsck --full --no-reflogs --unreachable
```

Checks the repository and reports unreachable objects without considering reflogs as reachability roots.

## Summary

| Command | Description |
|---|---|
| `git fsck` | Check repository integrity |
| `git fsck --full` | Perform a full check |
| `git fsck --unreachable` | Find unreachable objects |
| `git fsck --dangling` | Find dangling objects |
| `git fsck --full --no-reflogs --unreachable` | Inspect unreachable objects without reflog roots |

**Important Note:** `git fsck` is primarily a diagnostic command. It does not automatically repair or delete repository objects.