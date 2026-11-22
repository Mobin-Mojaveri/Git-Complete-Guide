# git reset

## Description
The `git reset` command moves the current branch pointer to another commit and can modify the staging area or working directory.

## Syntax

```bash id="yq54ch"
git reset [option] <commit-id>
```

## Examples

### Unstage a file

```bash id="81m6bp"
git reset README.md
```

### Soft reset

```bash id="s8r4q2"
git reset --soft HEAD~1
```

Keeps changes staged.

### Mixed reset (default)

```bash id="6d8z3f"
git reset --mixed HEAD~1
```

Keeps file changes but unstages them.

### Hard reset

```bash id="g7u9m2"
git reset --hard HEAD~1
```

Resets the working directory and staging area too.

## What Does It Do?

- Moves the current branch pointer.
- Can unstage files.
- Can undo local commits.
- Has different behaviors depending on the selected option.

## Important Notes

- `--soft` keeps changes staged.
- `--mixed` keeps changes but unstages them.
- `--hard` discards tracked working-directory changes and can permanently destroy uncommitted work.
- Be extremely careful with `--hard`.
- Avoid rewriting shared history without coordinating with your team.