# git add

## Description
The `git add` command stages changes for the next commit.

## Syntax

```bash
git add <file-name>
```

## Examples

### Add one file

```bash
git add README.md
```

### Add multiple files

```bash
git add README.md .gitignore
```

### Add all changes

```bash
git add .
```

### Add all tracked and untracked changes

```bash
git add -A
```

## What Does It Do?

- Moves changes into the Staging Area.
- Prepares files for the next commit.
- Does not create a commit.

## Important Note

`git add` does not upload files to GitHub. It only stages changes locally.