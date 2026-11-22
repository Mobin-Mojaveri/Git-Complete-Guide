# git tag

## Description
The `git tag` command creates, lists, and manages tags in a Git repository.

## Syntax

```bash
git tag <tag-name>
```

## Examples

### List all tags

```bash
git tag
```

### Create a lightweight tag

```bash
git tag v1.0
```

### Create an annotated tag

```bash
git tag -a v1.0 -m "Version 1.0"
```

### Show tag information

```bash
git show v1.0
```

### Tag a specific commit

```bash
git tag -a v1.0 <commit-id> -m "Version 1.0"
```

### Push a specific tag to GitHub

```bash
git push origin v1.0
```

### Push all tags

```bash
git push origin --tags
```

### Delete a local tag

```bash
git tag -d v1.0
```

### Delete a remote tag

```bash
git push origin --delete v1.0
```

## What Does It Do?

- Marks specific commits.
- Helps manage project versions.
- Makes releases easier to identify.
- Supports lightweight and annotated tags.

## Important Notes

- Lightweight tags are simple references to commits.
- Annotated tags contain metadata such as tagger, date, and message.
- Creating a tag does not automatically upload it to GitHub.