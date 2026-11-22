# git checkout

## Description
The `git checkout` command is used to switch branches, create branches, and restore files in older Git workflows.

## Syntax

```bash
git checkout <branch-name>
```

## Examples

### Switch to an existing branch

```bash
git checkout main
```

### Create and switch to a new branch

```bash
git checkout -b feature/login
```

### Switch to the previous branch

```bash
git checkout -
```

### Restore a file from the last commit

```bash
git checkout -- README.md
```

## What Does It Do?

- Switches between branches.
- Creates and switches to a new branch with `-b`.
- Can restore files using its older syntax.

## Important Notes

- `git switch` is the modern command for switching branches.
- `git restore` is the modern command for restoring files.
- Be careful: restoring a file can discard uncommitted changes.