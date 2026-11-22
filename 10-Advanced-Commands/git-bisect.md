# git bisect

## Description
The `git bisect` command uses binary search to find the commit that introduced a bug.

## Syntax

```bash
git bisect start
```

## Examples

### Start bisect

```bash
git bisect start
```

### Mark the current commit as bad

```bash
git bisect bad
```

### Mark a known good commit

```bash
git bisect good <commit-id>
```

### Test the suggested commit

After Git checks out a commit, test your project.

If the bug exists:

```bash
git bisect bad
```

If the bug does not exist:

```bash
git bisect good
```

### Finish bisect

```bash
git bisect reset
```

## What Does It Do?

- Searches commit history using binary search.
- Helps identify the commit that introduced a bug.
- Reduces the number of commits you need to inspect manually.

## Important Notes

- You need to identify at least one good commit and one bad commit.
- Test each commit Git checks out.
- Always use `git bisect reset` when finished to return to your original branch.