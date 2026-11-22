# git cherry-pick

## Description
The `git cherry-pick` command applies the changes introduced by an existing commit onto the current branch.

## Syntax

```bash
git cherry-pick <commit-id>
```

## Examples

### Apply a specific commit

```bash
git cherry-pick a1b2c3d
```

### Apply multiple commits

```bash
git cherry-pick a1b2c3d e4f5g6h
```

### Continue after resolving conflicts

```bash
git add .
git cherry-pick --continue
```

### Abort cherry-pick

```bash
git cherry-pick --abort
```

### Skip the current commit

```bash
git cherry-pick --skip
```

## What Does It Do?

- Applies changes from selected commits.
- Creates new commits on the current branch.
- Does not merge the entire source branch.

## Important Notes

- The new commit usually has a different commit ID.
- Cherry-picking can cause conflicts.
- Check the current branch before using this command.