# Git Flow

Git Flow is a branching workflow that uses different branches for development, releases, and production fixes.

## 1. Main Branch

```bash
main
```

Contains the stable production-ready code.

## 2. Develop Branch

```bash
git switch -c develop
```

Creates the development branch.

The `develop` branch contains the latest completed development work.

## 3. Feature Branch

```bash
git switch -c feature/login develop
```

Creates a feature branch from `develop`.

When the feature is complete, merge it into `develop`.

```bash
git switch develop
git merge feature/login
git branch -d feature/login
```

## 4. Release Branch

```bash
git switch -c release/1.0 develop
```

Creates a release branch for preparing version 1.0.

After testing and final fixes, merge it into both `main` and `develop`.

## 5. Finish the Release

```bash
git switch main
git merge release/1.0
git tag -a v1.0 -m "Version 1.0"
```

Then update `develop`:

```bash
git switch develop
git merge release/1.0
```

Finally, remove the release branch:

```bash
git branch -d release/1.0
```

## 6. Hotfix Branch

```bash
git switch -c hotfix/1.0.1 main
```

Creates a hotfix branch from `main` to fix an urgent production issue.

After fixing the issue, merge it into both `main` and `develop`.

```bash
git switch main
git merge hotfix/1.0.1
git tag -a v1.0.1 -m "Hotfix 1.0.1"

git switch develop
git merge hotfix/1.0.1

git branch -d hotfix/1.0.1
```

## Main Git Flow Branches

| Branch | Purpose |
|---|---|
| `main` | Stable production code |
| `develop` | Latest development work |
| `feature/*` | New features |
| `release/*` | Prepare a release |
| `hotfix/*` | Fix urgent production issues |

**Important Note:** Git Flow is a workflow convention, not a built-in Git command. Teams can implement it using ordinary Git branch and merge commands.