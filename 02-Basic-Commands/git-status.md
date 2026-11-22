# git status

## Description
The `git status` command displays the current state of the working directory and staging area.

## Syntax

```bash
git status
```

## Example

```bash
git status
```

## What Does It Show?

- Current branch name.
- Modified files.
- Untracked files.
- Staged changes.
- Whether the working directory is clean.

## Example Output

```text
On branch main

Changes not staged for commit:
  modified: README.md

Untracked files:
  new-file.txt
```

## Important Note

`git status` does not modify files or create commits. It only displays repository information.