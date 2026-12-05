# GitHub Workflow from Linux Terminal

## 1. Git Configuration

Set your Git identity:

```bash
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
```

Check configuration:

```bash
git config --list
git config --global --list
```

Check Git version:

```bash
git --version
```

## 2. Connect a Local Repository to GitHub

Create a project directory:

```bash
mkdir netcheck-repo
cd netcheck-repo
```

Initialize Git:

```bash
git init
git branch -M main
```

Add a remote repository:

```bash
git remote add origin https://github.com/<username>/<repository>.git
```

Check remote settings:

```bash
git remote -v
```

Stage and commit files:

```bash
git add .
git status
git commit -m "Initial commit"
```

Push to GitHub:

```bash
git push -u origin main
```

`-u` sets the upstream branch. Later, you can use `git push` without specifying the remote and branch.

## 3. GitHub Authentication

GitHub supports HTTPS and SSH for Git operations.

### Option A: GitHub CLI

GitHub CLI can help authenticate Git operations.

```bash
gh auth login
gh auth status
gh auth setup-git
```

Choose GitHub.com and follow the authentication prompts.

### Option B: SSH Authentication

Generate an SSH key:

```bash
ssh-keygen -t ed25519 -C "your@email.com"
```

Start the SSH agent and add the key:

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

Display the public key:

```bash
cat ~/.ssh/id_ed25519.pub
```

Add the public key to your GitHub account's SSH key settings.

Test the connection:

```bash
ssh -T git@github.com
```

Use an SSH remote URL:

```bash
git remote set-url origin git@github.com:<username>/<repository>.git
```

**Important:** Never share your private SSH key. Only add the public key to GitHub.

## 4. Clone an Existing Repository

```bash
git clone https://github.com/<username>/<repository>.git
cd <repository>
```

Cloning downloads the repository and configures its remote automatically.

Check the remote:

```bash
git remote -v
```

## 5. Push and Pull

### Push

Upload local commits to GitHub:

```bash
git push
```

First push of a new branch:

```bash
git push -u origin <branch-name>
```

### Fetch

Download remote changes without integrating them:

```bash
git fetch
git fetch origin
```

### Pull

Download and integrate remote changes:

```bash
git pull
git pull origin main
```

### Pull with Rebase

```bash
git pull --rebase origin main
```

Rebase applies local commits on top of the latest remote commits.

This can keep the commit history more linear.

## 6. Work with Branches

Create and switch to a new branch:

```bash
git switch -c dev-1
```

Check branches:

```bash
git branch
git branch -a
```

Switch to main:

```bash
git switch main
```

Push a new branch:

```bash
git push -u origin dev-1
```

Later:

```bash
git push
```

## 7. Handle Merge Conflicts

A conflict happens when Git cannot automatically combine changes.

Check the status:

```bash
git status
```

Edit the files with conflicts and remove the conflict markers after choosing the correct content.

For a rebase operation:

```bash
git add <file>
git rebase --continue
```

Abort the rebase:

```bash
git rebase --abort
```

For a merge operation:

```bash
git add <file>
git merge --continue
```

Abort a merge:

```bash
git merge --abort
```

## 8. Force Push

Force push can replace remote branch history.

```bash
git push --force
```

**Warning:** This can overwrite commits on the remote branch.

If rewriting history is necessary and you understand the consequences, prefer:

```bash
git push --force-with-lease
```

This checks whether the remote branch has changed unexpectedly before updating it.

Do not use force push as a normal replacement for `pull`.

## 9. .gitignore

Ignore generated Debian packages:

```gitignore
*.deb
```

Other examples:

```gitignore
*.log
*.tmp
.env
```

`.gitignore` prevents matching untracked files from being added. It does not automatically untrack files already committed.

## 10. Practical Project: Build a Debian Package

This example creates a small package named `netcheck`.

**Note:** This packaging workflow is for Debian-based distributions such as Ubuntu and Debian.

### Step 1: Create the Package Structure

```bash
mkdir -p netcheck/DEBIAN
mkdir -p netcheck/usr/local/bin
```

### Step 2: Create the Script

```bash
nano netcheck/usr/local/bin/netcheck
```

Example script:

```bash
#!/bin/bash

echo "Network status:"
ip -br addr
ip route
```

Make it executable:

```bash
chmod +x netcheck/usr/local/bin/netcheck
```

### Step 3: Create the Control File

```bash
nano netcheck/DEBIAN/control
```

Example:

```text
Package: netcheck
Version: 1.0
Section: admin
Priority: optional
Architecture: all
Maintainer: Your Name <your@email.com>
Description: Basic network status checker
 A simple script to display network interfaces and routes.
```

### Step 4: Build the Package

```bash
dpkg-deb --build netcheck netcheck_1.0_all.deb
```

Inspect the package:

```bash
dpkg-deb --info netcheck_1.0_all.deb
dpkg-deb --contents netcheck_1.0_all.deb
```

### Step 5: Install and Test

```bash
sudo apt install ./netcheck_1.0_all.deb
netcheck
```

Remove the package:

```bash
sudo apt remove netcheck
```

Alternative:

```bash
sudo dpkg -r netcheck
```

### Step 6: Prepare the Git Repository

Create `.gitignore`:

```bash
echo "*.deb" >> .gitignore
```

Initialize Git from the project directory:

```bash
git init
git branch -M main
git add .
git status
git commit -m "Add netcheck Debian package project"
```

Add the GitHub remote:

```bash
git remote add origin https://github.com/<username>/netcheck.git
git push -u origin main
```

The source files are uploaded. The generated `.deb` file is ignored by Git.

## 11. Recommended Daily Workflow

```bash
git status
git pull --rebase
git add .
git diff --staged
git commit -m "Update project"
git push
```

Review changes before committing and pushing.

## Important Notes

- Git manages version history; GitHub hosts remote repositories.
- HTTPS authentication does not support normal GitHub account passwords. Use GitHub CLI, a credential manager or a Personal Access Token when required.
- SSH authentication uses a key pair.
- `git clone` automatically configures the remote.
- `git push -u` sets the upstream for a branch.
- `git pull --rebase` integrates remote changes using rebase.
- `git fetch` downloads remote changes without integrating them.
- `git push --force` can overwrite remote history.
- Use `.gitignore` for generated files such as `.deb` packages.
- Never commit passwords, tokens or private keys.

## Useful References

- https://git-scm.com/docs
- https://docs.github.com/en/get-started/git-basics
- https://docs.github.com/en/authentication
