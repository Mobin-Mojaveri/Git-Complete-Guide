# git sparse-checkout

The `git sparse-checkout` command allows you to check out only selected directories or files from a repository.

## 1. Enable sparse checkout

```bash
git sparse-checkout init
```

Enables sparse checkout in the current repository.

## 2. Enable cone mode

```bash
git sparse-checkout init --cone
```

Enables cone mode, which is the recommended mode for selecting directories.

## 3. Select a directory

```bash
git sparse-checkout set docs/
```

Checks out the `docs/` directory and its contents.

## 4. Select multiple directories

```bash
git sparse-checkout set docs/ examples/
```

Checks out both selected directories.

## 5. Add another directory

```bash
git sparse-checkout add tests/
```

Adds `tests/` to the selected paths without replacing the existing selections.

## 6. List selected paths

```bash
git sparse-checkout list
```

Displays the currently selected paths.

## 7. Disable sparse checkout

```bash
git sparse-checkout disable
```

Disables sparse checkout and restores the full working tree.

## Summary

| Command | Description |
|---|---|
| `git sparse-checkout init` | Enable sparse checkout |
| `git sparse-checkout init --cone` | Enable cone mode |
| `git sparse-checkout set docs/` | Select a directory |
| `git sparse-checkout add tests/` | Add another directory |
| `git sparse-checkout list` | List selected paths |
| `git sparse-checkout disable` | Disable sparse checkout |

**Important Note:** Sparse checkout changes which tracked files appear in the working directory. It does not delete those files from the repository's Git history.