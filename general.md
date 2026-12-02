
# GitHub Reference Guide

A practical reference for common Git and GitHub operations. Use this guide to manage repositories, track changes, collaborate, and maintain projects.

> This guide covers Git and GitHub workflows. For uploading files to GitHub, refer to `upload.md`.

---

## 1. Git and GitHub Basics

| Term | Meaning |
|---|---|
| Git | Version control system used to track code changes |
| GitHub | Online platform for hosting Git repositories |
| Repository | Project folder tracked by Git |
| Commit | Saved snapshot of changes |
| Branch | Separate line of development |
| Clone | Download a remote repository locally |
| Push | Send local commits to GitHub |
| Pull | Fetch and integrate remote changes |
| Merge | Combine changes from different branches |
| Pull Request | Request to merge one branch into another |

## 2. Initial Git Setup

Configure your identity before making commits.

```bash
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
```

Check configuration:

```bash
git config --global --list
```

Check Git installation:

```bash
git --version
```

## 3. Creating a Repository

Create a new repository through GitHub:

1. Sign in to GitHub.
2. Select **New repository**.
3. Enter a repository name.
4. Choose Public or Private.
5. Optionally add a README and `.gitignore`.
6. Select **Create repository**.

To connect an existing local project:

```bash
git init
git remote add origin https://github.com/USERNAME/REPOSITORY.git
git branch -M main
git push -u origin main
```

## 4. Cloning a Repository

Download an existing GitHub repository:

```bash
git clone https://github.com/USERNAME/REPOSITORY.git
```

Move into the project:

```bash
cd REPOSITORY
```

Check the configured remote:

```bash
git remote -v
```

## 5. Checking Repository Status

Check which files have changed:

```bash
git status
```

View changes that have not been staged:

```bash
git diff
```

View staged changes:

```bash
git diff --staged
```

View commit history:

```bash
git log --oneline
```

## 6. Committing Changes

Stage all changes:

```bash
git add .
```

Stage a specific file:

```bash
git add filename.py
```

Commit staged changes:

```bash
git commit -m "Describe the changes"
```

Push commits to GitHub:

```bash
git push
```

For the first push of a new branch:

```bash
git push -u origin main
```

## 7. Working with Branches

List existing branches:

```bash
git branch
```

Create a branch:

```bash
git branch feature-name
```

Create and switch to a branch:

```bash
git switch -c feature-name
```

Switch branches:

```bash
git switch main
```

Push a new branch:

```bash
git push -u origin feature-name
```

Delete a local branch:

```bash
git branch -d feature-name
```

Delete a remote branch:

```bash
git push origin --delete feature-name
```

## 8. Synchronising with GitHub

Download remote updates:

```bash
git fetch origin
```

Fetch and integrate changes from the current tracking branch:

```bash
git pull
```

Pull changes from a specific branch:

```bash
git pull origin main
```

Push local commits:

```bash
git push
```

Check remote configuration:

```bash
git remote -v
```

## 9. Merging Branches

Switch to the branch that should receive the changes:

```bash
git switch main
```

Merge another branch into it:

```bash
git merge feature-name
```

Push the merged result:

```bash
git push origin main
```

## 10. Pull Requests

Pull Requests are used to propose and review changes before merging them into another branch.

Typical workflow:

1. Create a feature branch.
2. Make changes and commit them.
3. Push the feature branch to GitHub.
4. Open the repository on GitHub.
5. Select **Compare & pull request**.
6. Add a title and description.
7. Review the changes.
8. Select **Create pull request**.
9. Merge after review and approval.

## 11. Resolving Merge Conflicts

A merge conflict occurs when Git cannot automatically combine changes.

Check the conflicting files:

```bash
git status
```

Open the files and locate conflict markers:

```text
<<<<<<< HEAD
Your changes
=======
Incoming changes
>>>>>>> feature-name
```

Edit the file to retain the intended content and remove the conflict markers.

Then run:

```bash
git add .
git commit -m "Resolve merge conflicts"
```

If you were in the middle of a merge, this completes it.

## 12. Using `.gitignore`

A `.gitignore` file tells Git which untracked files and folders should not be added to the repository.

Example:

```gitignore
# Python
__pycache__/
*.pyc
.venv/
venv/

# Environment variables
.env
.env.*

# IDE settings
.vscode/
.idea/

# Logs
*.log

# Temporary files
temp/
tmp/

# System files
.DS_Store
Thumbs.db
```

Important: `.gitignore` does not automatically stop tracking files that Git already tracks.

To stop tracking a file while keeping it locally:

```bash
git rm --cached filename
```

To stop tracking a folder:

```bash
git rm -r --cached foldername
```

Then commit the change:

```bash
git add .gitignore
git commit -m "Update gitignore"
```

## 13. Undoing Changes

Discard unstaged changes in a specific file:

```bash
git restore filename
```

Unstage a file without deleting its changes:

```bash
git restore --staged filename
```

Undo the most recent commit while keeping changes staged:

```bash
git reset --soft HEAD~1
```

Undo the most recent commit while keeping changes unstaged:

```bash
git reset HEAD~1
```

Be careful with `git reset --hard`: it permanently discards uncommitted changes.

## 14. Renaming and Deleting Files

Rename a tracked file:

```bash
git mv oldname.txt newname.txt
```

Delete a tracked file:

```bash
git rm filename
```

Commit the changes:

```bash
git commit -m "Rename or remove files"
```

## 15. Tags and Releases

Create a version tag:

```bash
git tag v1.0.0
```

Push the tag:

```bash
git push origin v1.0.0
```

List tags:

```bash
git tag
```

To publish a GitHub Release:

1. Open the repository.
2. Navigate to **Releases**.
3. Select **Create a new release**.
4. Choose or create a tag.
5. Add release notes.
6. Publish the release.

## 16. Forking a Repository

Forking creates your own GitHub copy of another user's repository.

1. Open the original repository.
2. Select **Fork**.
3. Choose your GitHub account.
4. Clone your fork locally.
5. Make changes on your fork.
6. Push your changes.
7. Open a Pull Request to the original repository if you want to contribute.

To connect the original repository as an upstream remote:

```bash
git remote add upstream https://github.com/ORIGINAL-OWNER/REPOSITORY.git
```

Fetch its latest changes:

```bash
git fetch upstream
```

## 17. Common GitHub Troubleshooting

| Problem | Possible solution |
|---|---|
| Authentication failed | Check GitHub authentication or credential setup |
| Remote already exists | Check `git remote -v` before changing it |
| Nothing to commit | Run `git status` to inspect the working tree |
| Push rejected | Fetch and integrate remote changes before pushing |
| Merge conflict | Resolve conflict markers and complete the merge |
| File too large | Remove or manage large files using Git LFS where appropriate |
| Wrong branch | Check `git branch` and switch to the intended branch |
| Accidentally staged a file | Use `git restore --staged filename` |

## 18. Useful Git Command Cheat Sheet

| Task | Command |
|---|---|
| Check status | `git status` |
| Initialise repository | `git init` |
| Clone repository | `git clone URL` |
| View remotes | `git remote -v` |
| Stage all changes | `git add .` |
| Stage one file | `git add filename` |
| Commit changes | `git commit -m "message"` |
| Push changes | `git push` |
| Pull changes | `git pull` |
| Fetch changes | `git fetch` |
| View branches | `git branch` |
| Create branch | `git switch -c branch-name` |
| Switch branch | `git switch branch-name` |
| Merge branch | `git merge branch-name` |
| View commit history | `git log --oneline` |
| Compare changes | `git diff` |
| Undo unstaged changes | `git restore filename` |
| Unstage file | `git restore --staged filename` |

---

## 19. Recommended Workflow

For regular project maintenance:

```bash
# Check current branch and changes
git status

# Get the latest remote changes
git pull

# Stage your updates
git add .

# Commit your work
git commit -m "Describe your updates"

# Push to GitHub
git push
```

For larger features, use a separate branch and create a Pull Request before merging into `main`.

---

**Reference:** [Git Documentation](https://git-scm.com/doc) | [GitHub Docs](https://docs.github.com/)
