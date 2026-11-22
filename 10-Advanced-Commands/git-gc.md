# git gc

The `git gc` command performs garbage collection and repository optimization.

## 1. Run garbage collection

```bash
git gc
```

Optimizes the repository and performs cleanup.

## 2. Run aggressive garbage collection

```bash
git gc --aggressive
```

Performs more intensive optimization. It may take significantly longer.

## 3. Run garbage collection and prune old objects

```bash
git gc --prune=now
```

Immediately prunes objects that are considered unreachable.

**Warning:** This can be risky if another Git process is writing to the repository or if you expect to recover recently unreachable objects.

## 4. Run automatic garbage collection

```bash
git gc --auto
```

Runs garbage collection only when Git determines that it is necessary.

## Summary

| Command | Description |
|---|---|
| `git gc` | Optimize repository |
| `git gc --aggressive` | Perform intensive optimization |
| `git gc --prune=now` | Prune eligible unreachable objects immediately |
| `git gc --auto` | Run automatic maintenance when needed |

**Important Notes:**
- Git often performs automatic maintenance.
- Do not use aggressive cleanup routinely without a reason.
- Be careful with `--prune=now`; unreachable objects may include commits you still want to recover.