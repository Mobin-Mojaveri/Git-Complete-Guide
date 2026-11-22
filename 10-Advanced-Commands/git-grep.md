# git grep

The `git grep` command searches for text patterns in files tracked by Git.

## 1. Search for a word

```bash
git grep "password"
```

Searches for the word `password` in tracked files.

## 2. Search in a specific file

```bash
git grep "username" README.md
```

Searches for `username` only in `README.md`.

## 3. Show line numbers

```bash
git grep -n "function"
```

Displays matching lines with their line numbers.

## 4. Case-insensitive search

```bash
git grep -i "hello"
```

Searches without distinguishing uppercase and lowercase letters.

## 5. Search in a specific branch or commit

```bash
git grep "TODO" main
```

Searches for `TODO` in the `main` branch.

## Summary

| Command | Description |
|---|---|
| `git grep "word"` | Search for a word |
| `git grep "word" file.txt` | Search in a specific file |
| `git grep -n "word"` | Show line numbers |
| `git grep -i "word"` | Ignore letter case |
| `git grep "word" main` | Search in a branch |

**Note:** By default, `git grep` searches files tracked by Git.