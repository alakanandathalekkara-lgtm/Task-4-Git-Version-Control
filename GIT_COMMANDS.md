# Git Commands Reference

## 1. Repository Initialization
- `git init` – Initializes a new Git repository.
- `git clone <repository-url>` – Clones an existing repository.

## 2. Basic Git Operations
- `git status` – Displays the working tree status.
- `git add .` – Stages all changes.
- `git commit -m "message"` – Saves changes to the repository.
- `git log --oneline` – Displays commit history.

## 3. Branch Management
- `git branch` – Lists available branches.
- `git branch <branch-name>` – Creates a branch.
- `git switch <branch-name>` – Switches branches.
- `git switch -c <branch-name>` – Creates and switches to a branch.
- `git branch -d <branch-name>` – Deletes a branch.

## 4. Remote Repository Operations
- `git remote add origin <repository-url>` – Connects a remote repository.
- `git push -u origin main` – Pushes the main branch.
- `git pull` – Fetches and integrates remote changes.
- `git fetch` – Downloads remote updates.

## 5. Merging and Rebasing
- `git merge <branch-name>` – Merges another branch.
- `git rebase <branch-name>` – Reapplies commits on another base.

## 6. Stashing
- `git stash` – Temporarily saves uncommitted changes.
- `git stash list` – Lists saved stashes.
- `git stash pop` – Restores and removes the latest stash.

## 7. Tags
- `git tag v1.0` – Creates a lightweight tag.
- `git tag -a v1.0 -m "Version 1.0"` – Creates an annotated tag.
- `git push origin v1.0` – Pushes a tag to GitHub.

## 8. Undo Operations
- `git restore <file>` – Discards unstaged changes.
- `git reset` – Unstages changes.
- `git revert <commit-id>` – Creates a commit that reverses an earlier commit.
