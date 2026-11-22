# git notes

The `git notes` command allows you to add, view, edit, and remove notes attached to Git commits without changing the commits themselves.

## 1. Add a note to the latest commit

```bash
git notes add -m "This commit needs further review"
```

Adds a note to the current `HEAD` commit.

## 2. View notes

```bash
git notes list
```

Lists note references and their associated commit IDs.

## 3. Show a commit note

```bash
git notes show HEAD
```

Displays the note attached to the latest commit.

## 4. Edit a note

```bash
git notes edit HEAD
```

Opens the editor to modify the note attached to `HEAD`.

## 5. Remove a note

```bash
git notes remove HEAD
```

Removes the note attached to the latest commit.

## 6. Push notes to a remote

```bash
git push origin refs/notes/commits
```

Pushes the default notes reference to the remote repository.

## 7. Fetch notes from a remote

```bash
git fetch origin refs/notes/commits:refs/notes/commits
```

Fetches the remote notes reference into the local repository.

## Summary

| Command | Description |
|---|---|
| `git notes add -m "message"` | Add a note |
| `git notes list` | List notes |
| `git notes show HEAD` | Display a note |
| `git notes edit HEAD` | Edit a note |
| `git notes remove HEAD` | Remove a note |
| `git push origin refs/notes/commits` | Push notes |
| `git fetch origin refs/notes/commits:refs/notes/commits` | Fetch notes |

**Important Note:** Git notes are stored separately from commit objects, so adding a note does not change the commit hash. Notes are not automatically pushed or fetched unless configured or explicitly requested.