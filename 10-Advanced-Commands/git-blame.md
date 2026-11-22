# git blame

The `git blame` command shows who last modified each line of a file and which commit introduced that change.

## 1. View file history line by line

```bash
git blame README.md
```

Shows the author, commit, date, and line content.

## 2. Show blame for specific lines

```bash
git blame -L 1,10 README.md
```

Shows information for lines 1 through 10.

## 3. Show blame for a specific range

```bash
git blame -L 5,+3 README.md
```

Shows blame information starting at line 5 for 3 lines.

## 4. Ignore whitespace changes

```bash
git blame -w README.md
```

Ignores whitespace-only changes when identifying line authors.

## Summary

| Command | Description |
|---|---|
| `git blame README.md` | Show who last changed each line |
| `git blame -L 1,10 README.md` | Show lines 1 to 10 |
| `git blame -L 5,+3 README.md` | Show 3 lines starting at line 5 |
| `git blame -w README.md` | Ignore whitespace changes |

**Note:** `git blame` identifies the last commit that modified each line. It does not necessarily identify the person who originally wrote the line.