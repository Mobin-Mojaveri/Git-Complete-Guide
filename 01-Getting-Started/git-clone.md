# git clone

## Description
The `git clone` command copies an existing Git repository to your local computer.

## Syntax

```bash
git clone <repository-url>
```

## Example

```bash
git clone https://github.com/username/project.git
```

## Clone with a Custom Folder Name

```bash
git clone https://github.com/username/project.git my-project
```

## What Does It Do?

- Downloads the repository files.
- Downloads the available Git history.
- Creates a local Git repository.
- Automatically configures the original repository as `origin`.

## Important Note

Unlike `git init`, the `git clone` command is used when a repository already exists.