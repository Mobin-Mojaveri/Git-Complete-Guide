# Merge Conflict

A merge conflict occurs when Git cannot automatically combine changes from different branches.

## 1. Merge branches

```bash
git switch main
git merge feature/login
```

## 2. Identify conflicted files

```bash
git status
```

## 3. Open and resolve the conflicted file

Git marks conflicting sections like this:

```text
<<<<<<< HEAD
Current branch content
=======
Incoming branch content
>>>>>>> feature/login
```

Edit the file and keep the correct content. Remove all conflict markers.

## 4. Stage the resolved file

```bash
git add filename.txt
```

## 5. Complete the merge

```bash
git commit
```

## 6. Verify the result

```bash
git status
```

**Important:** Always review the final file before staging it. Do not blindly accept one side of a conflict.