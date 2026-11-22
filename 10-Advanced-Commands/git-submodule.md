# git submodule

The `git submodule` command manages external Git repositories inside another repository.

## 1. Add a submodule

```bash
git submodule add https://github.com/example/library.git libraries/library
```

Adds another repository as a submodule inside the current project.

## 2. Initialize submodules

```bash
git submodule init
```

Initializes submodule configuration.

## 3. Clone a repository with its submodules

```bash
git clone --recurse-submodules https://github.com/example/project.git
```

Clones a repository and initializes its submodules.

## 4. Update submodules

```bash
git submodule update --init --recursive
```

Initializes and updates all submodules, including nested ones.

## 5. Update submodules to their latest remote commits

```bash
git submodule update --remote
```

Updates submodules using their configured remote-tracking branches.

## 6. List submodules

```bash
git submodule status
```

Displays the status of registered submodules.

## Summary

| Command | Description |
|---|---|
| `git submodule add` | Add a submodule |
| `git submodule init` | Initialize submodules |
| `git clone --recurse-submodules` | Clone with submodules |
| `git submodule update --init --recursive` | Initialize and update submodules |
| `git submodule update --remote` | Update from remote branches |
| `git submodule status` | Show submodule status |

**Important Note:** A parent repository records the commit ID used by each submodule. It does not automatically include the submodule's files in its own Git history.