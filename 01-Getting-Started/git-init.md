# git init

## Description
The `git init` command initializes a new Git repository in the current directory.

## Syntax

```bash
git init
```

## Example

```bash
mkdir my-project
cd my-project
git init
```

## Expected Output

```text
Initialized empty Git repository
```

## What Does It Do?

- Creates a hidden `.git` directory.
- Starts tracking the project with Git.
- Allows you to use Git commands in the directory.

## Important Note

`git init` creates a local repository. It does not automatically connect the project to GitHub.