# Git Basics and Common Commands

## 1. Git Basics

Git is a version control system. It tracks changes in files and helps developers manage projects.

### Initialize a Repository

```bash
git init
```

Create a new local Git repository.

### Clone a Repository

```bash
git clone <repository-url>
```

Download an existing repository to your computer.

### Configure Git Identity

```bash
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
```

Set the name and email used in commits.

View configuration:

```bash
git config --list
git config --global --list
```

Set the default branch name:

```bash
git config --global init.defaultBranch main
```

---

## 2. Check Changes and Save Snapshots

### Check Repository Status

```bash
git status
git status -sb
```

Show modified, staged and untracked files.

### Stage Files

```bash
git add <file>
git add .
git add -A
```

- `git add <file>`: Stage one file.
- `git add .`: Stage changes under the current directory.
- `git add -A`: Stage all changes in the repository.

### Commit Changes

```bash
git commit -m "Add network notes"
```

Save staged changes as a new commit.

### View Differences

```bash
git diff
git diff --staged
```

- `git diff`: Show unstaged changes.
- `git diff --staged`: Show staged changes.

### Remove a File from Tracking

```bash
git rm <file>
```

Remove a file from the working directory and stage its deletion.

To stop tracking a file but keep it locally:

```bash
git rm --cached <file>
```

---

## 3. Branch Management

A branch is a separate line of development.

### List Branches

```bash
git branch
git branch -a
```

Show local branches or all local and remote-tracking branches.

### Create a Branch

```bash
git branch <branch-name>
```

### Create and Switch to a New Branch

```bash
git switch -c <branch-name>
```

Older alternative:

```bash
git checkout -b <branch-name>
```

### Switch Branches

```bash
git switch main
```

Older alternative:

```bash
git checkout main
```

### Delete a Branch

```bash
git branch -d <branch-name>
```

Force delete an unmerged branch:

```bash
git branch -D <branch-name>
```

### Merge a Branch

```bash
git switch main
git merge <branch-name>
```

Merge another branch into the current branch.

---

## 4. Remote Repositories and GitHub

A remote is a repository hosted on another server, such as GitHub.

### Add a Remote

```bash
git remote add origin <repository-url>
```

Connect the local repository to a remote repository.

### View Remotes

```bash
git remote -v
```

Show remote repository URLs.

### Push Changes

```bash
git push -u origin main
```

Upload local commits to the remote repository.

`-u` sets the upstream branch for future pushes.

Later:

```bash
git push
```

### Fetch Changes

```bash
git fetch
git fetch origin
```

Download remote changes without merging them into the current branch.

### Pull Changes

```bash
git pull
git pull origin main
```

Fetch and integrate remote changes into the current branch.

---

## 5. View Commit History

### Basic History

```bash
git log
git log --oneline
```

Show commit history.

### Graph View

```bash
git log --oneline --graph --all
```

Show branches and commits in a compact graph.

### Show a Commit

```bash
git show <commit-hash>
```

Display details and changes from a specific commit.

---

## 6. Undo and Restore Changes

Be careful when undoing Git changes. Some commands can permanently remove work.

### Unstage a File

```bash
git restore --staged <file>
```

Remove a file from the staging area without deleting its changes.

Older alternative:

```bash
git reset <file>
```

### Discard Unstaged Changes

```bash
git restore <file>
```

Restore a file to its last committed state. Uncommitted changes are lost.

### Revert a Commit

```bash
git revert <commit-hash>
```

Create a new commit that reverses the changes of an earlier commit.

This is usually safer for shared history.

### Reset Commits

```bash
git reset --soft HEAD~1
git reset --mixed HEAD~1
```

- `--soft`: Move HEAD back but keep changes staged.
- `--mixed`: Move HEAD back and unstage changes. This is the default mode.

**Warning:** `git reset --hard` discards staged and unstaged changes. Use it only when you are certain you no longer need them.

---

## 7. Stash: Save Changes Temporarily

Stash stores uncommitted changes temporarily.

### Save Changes

```bash
git stash
git stash push -m "Work in progress"
```

### List Stashes

```bash
git stash list
```

### Restore a Stash

```bash
git stash apply
```

Restore changes but keep the stash entry.

```bash
git stash pop
```

Restore changes and remove the stash entry if successful.

### Delete a Stash

```bash
git stash drop
```

---

## 8. .gitignore

`.gitignore` tells Git which untracked files and directories to ignore.

Create a file named `.gitignore` in the repository root.

Example:

```gitignore
# Log files
*.log

# Temporary files
*.tmp

# Environment files
.env

# Directories
node_modules/
__pycache__/

# Local configuration
config.local
```

Important: `.gitignore` does not automatically stop tracking files that are already tracked by Git.

---

## 9. Useful Daily Workflow

A common workflow for updating a project:

```bash
git status
git pull
git add .
git diff --staged
git commit -m "Update Linux notes"
git push
```

Review changes before committing. Pull before starting work when collaborating with others.

---

## 10. Important Notes

- Git tracks changes; GitHub hosts Git repositories online.
- A repository can be local or remote.
- `git add` stages changes; it does not create a commit.
- `git commit` saves a snapshot in local history.
- `git push` uploads commits to a remote repository.
- `git fetch` downloads remote information without integrating it.
- `git pull` fetches and integrates remote changes.
- `git revert` creates a new commit to undo an earlier commit.
- `git reset` moves the current branch reference to another commit.
- `.gitignore` prevents selected untracked files from being added.
- Never commit passwords, API keys or private credentials.

## Useful References

```bash
git help
git help commit
git help branch
git help restore
git help reset
git help remote
```

Official documentation: https://git-scm.com/docs
