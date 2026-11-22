# git describe

The `git describe` command creates a human-readable name for a commit, usually based on the nearest reachable tag.

## 1. Describe the current commit

```bash
git describe
```

Shows the nearest reachable tag and the distance from that tag.

## 2. Include lightweight tags

```bash
git describe --tags
```

Allows Git to use lightweight tags as well as annotated tags.

## 3. Describe any commit

```bash
git describe <commit-id>
```

Describes a specific commit.

## 4. Always show a long description

```bash
git describe --long
```

Includes the tag, number of commits since the tag, and abbreviated commit hash, even when the commit is exactly at a tag.

## 5. Describe without requiring a tag

```bash
git describe --always
```

If no suitable tag is available, displays an abbreviated commit hash instead.

## Example Output

```text
v1.0-5-gabcdef1
```

Meaning:
- `v1.0`: nearest reachable tag
- `5`: five commits since that tag
- `gabcdef1`: abbreviated commit hash

## Summary

| Command | Description |
|---|---|
| `git describe` | Describe current commit |
| `git describe --tags` | Include lightweight tags |
| `git describe <commit-id>` | Describe a specific commit |
| `git describe --long` | Always show the long format |
| `git describe --always` | Fall back to a commit hash |

**Note:** `git describe` works best when your repository has tags.