# git show-ref

The `git show-ref` command displays references in a Git repository, including branches and tags.

## 1. Show all references

```bash
git show-ref
```

Displays all references and their corresponding object IDs.

## 2. Show branch references

```bash
git show-ref --heads
```

Displays local branch references.

## 3. Show tag references

```bash
git show-ref --tags
```

Displays tag references.

## 4. Verify whether a reference exists

```bash
git show-ref --verify refs/heads/main
```

Checks whether the specified reference exists.

## 5. Show references and their peeled tag targets

```bash
git show-ref --dereference
```

Also displays the object IDs referenced by annotated tags.

## Summary

| Command | Description |
|---|---|
| `git show-ref` | Show all references |
| `git show-ref --heads` | Show local branches |
| `git show-ref --tags` | Show tags |
| `git show-ref --verify refs/heads/main` | Verify a reference |
| `git show-ref --dereference` | Show annotated tag targets |

**Note:** A reference is a name that points to an object in Git, such as a branch or tag pointing to a commit.