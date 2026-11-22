# git config

The `git config` command is used to view and manage Git configuration settings.

## 1. Set your username globally

```bash
git config --global user.name "Your Name"
```

Sets the author name for your Git commits across all repositories.

## 2. Set your email globally

```bash
git config --global user.email "you@example.com"
```

Sets the author email for your commits.

## 3. View all configuration settings

```bash
git config --list
```

Displays the configuration settings Git can read.

## 4. Check your username

```bash
git config user.name
```

Displays the configured username.

## 5. Check your email

```bash
git config user.email
```

Displays the configured email.

## 6. Set configuration for the current repository only

```bash
git config user.name "Project Name"
git config user.email "project@example.com"
```

Without `--global`, these settings apply only to the current repository.

## 7. Remove a configuration setting

```bash
git config --global --unset user.name
```

Removes the global username setting.

## Configuration Levels

| Level | Option | Scope |
|---|---|---|
| System | `--system` | All users on the computer |
| Global | `--global` | Current user |
| Local | `--local` | Current repository |

## Summary

| Command | Description |
|---|---|
| `git config --global user.name "Name"` | Set global username |
| `git config --global user.email "Email"` | Set global email |
| `git config --list` | List settings |
| `git config user.name` | Check username |
| `git config user.email` | Check email |
| `git config --global --unset user.name` | Remove global username |

**Note:** Git uses the configured name and email as commit author information. These settings do not authenticate you to GitHub.