# Git & GitHub Complete Developer Handbook

## 1. Core Concepts

### What is Git?

Git is a distributed version control system that tracks changes in code over time.

### What is GitHub?

GitHub is a cloud platform that hosts Git repositories and enables collaboration.

### Important Terms

| Term              | Meaning                                       |
| ----------------- | --------------------------------------------- |
| Repository (Repo) | Project tracked by Git                        |
| Commit            | Snapshot of code at a point in time           |
| Branch            | Independent line of development               |
| Merge             | Combine changes from branches                 |
| Remote            | Online repository (GitHub)                    |
| Origin            | Default name of remote repository             |
| Pull Request (PR) | Request to merge branch into another branch   |
| Merge Conflict    | When Git cannot automatically combine changes |

---

# 2. Starting a Project

## Clone Existing Repository

```bash
git clone <repo_url>
```

Example:

```bash
git clone git@github.com:company/project.git
```

## Initialize New Repository

```bash
git init
```

Connect to GitHub:

```bash
git remote add origin git@github.com:user/repo.git
```

Verify:

```bash
git remote -v
```

---

# 3. Branch Management

## View Local Branches

```bash
git branch
```

## View All Branches

```bash
git branch -a
```

## Create Branch

```bash
git branch feature/login
```

## Switch Branch

```bash
git switch feature/login
```

## Create + Switch (Modern)

```bash
git switch -c feature/login
```

## Create + Switch (Old)

```bash
git checkout -b feature/login
```

---

# 4. Daily Development Workflow

## Check Status

```bash
git status
```

## Stage Files

```bash
git add .
```

Specific file:

```bash
git add main.py
```

## Commit

```bash
git commit -m "Add login feature"
```

## Push Branch

```bash
git push -u origin feature/login
```

Subsequent pushes:

```bash
git push
```

---

# 5. Pull Latest Changes

Switch to main:

```bash
git switch main
```

Pull latest code:

```bash
git pull origin main
```

---

# 6. Merge Workflow

Merge feature branch into main:

```bash
git switch main
git merge feature/login
```

Push:

```bash
git push origin main
```

---

# 7. Team Workflow

Typical workflow:

```text
main
 ├── feature/auth
 ├── feature/payment
 └── feature/agent
```

Developer flow:

```bash
git switch main
git pull origin main
git switch -c feature/agent
```

Work:

```bash
git add .
git commit -m "Add agent"
git push -u origin feature/agent
```

Create PR:

```text
feature/agent -> main
```

---

# 8. Merge Conflicts

Example:

```python
<<<<<<< HEAD
return "gemini"
=======
return "gpt"
>>>>>>> main
```

Resolve manually.

Then:

```bash
git add .
git commit
```

Push:

```bash
git push
```

---

# 9. Delete Branches

Delete local branch:

```bash
git branch -d feature/login
```

Force delete:

```bash
git branch -D feature/login
```

Delete remote branch:

```bash
git push origin --delete feature/login
```

---

# 10. Git Logs

Simple:

```bash
git log
```

One-line:

```bash
git log --oneline
```

Visual:

```bash
git log --oneline --graph --all
```

Professional:

```bash
git log --oneline --graph --decorate --all
```

---

# 11. Git Diff

See changes:

```bash
git diff
```

Compare branches:

```bash
git diff main feature/login
```

---

# 12. Stash

Save unfinished work:

```bash
git stash
```

View:

```bash
git stash list
```

Restore:

```bash
git stash pop
```

---

# 13. Reset

Undo last commit but keep changes:

```bash
git reset --soft HEAD~1
```

Remove commit and changes:

```bash
git reset --hard HEAD~1
```

---

# 14. Rebase

Update branch with latest main:

```bash
git switch feature/login
git rebase main
```

Continue after conflict:

```bash
git rebase --continue
```

Abort:

```bash
git rebase --abort
```

---

# 15. Cherry Pick

Copy commit from another branch:

```bash
git cherry-pick <commit_hash>
```

---

# 16. Tags

Create:

```bash
git tag v1.0.0
```

Push:

```bash
git push origin v1.0.0
```

List:

```bash
git tag
```

---

# 17. Remote Management

Show remotes:

```bash
git remote -v
```

Add remote:

```bash
git remote add origin <url>
```

Rename remote:

```bash
git remote rename old new
```

Remove remote:

```bash
git remote remove origin
```

---

# 18. SSH Authentication

Test:

```bash
ssh -T git@github.com
```

Expected:

```text
Hi username! You've successfully authenticated.
```

---

# 19. Most Common Interview Questions

### What is Git?

Version control system.

### Difference between Git and GitHub?

Git = tool.
GitHub = hosting platform.

### Difference between Merge and Rebase?

Merge:

* Preserves history
* Creates merge commit

Rebase:

* Cleaner history
* Rewrites commits

### Difference between Fetch and Pull?

Fetch:

```bash
git fetch
```

Downloads changes.

Pull:

```bash
git pull
```

Downloads + merges.

### Difference between Origin and Main?

Origin:

* Remote name

Main:

* Branch name

### What is HEAD?

Current checked-out commit.

### What is Staging Area?

Area between working directory and commit.

### What is Cherry Pick?

Apply specific commit from another branch.

### What is Detached HEAD?

HEAD points directly to commit, not branch.

---

# 20. Professional Daily Commands

```bash
git status
git pull origin main
git switch -c feature/task
git add .
git commit -m "message"
git push -u origin feature/task
git log --oneline --graph --all
git diff
```

---

# 21. Senior-Level Git Topics

* Interactive Rebase
* Squash Commits
* Reflog
* Bisect
* Hooks
* Submodules
* Worktrees
* Git LFS
* Signed Commits
* Monorepo Strategies

---

# Final Goal

You should be comfortable performing:

```text
Clone Repository
Create Branch
Switch Branch
Add Files
Commit Changes
Push Changes
Pull Latest Changes
Merge Branches
Resolve Conflicts
Create Pull Request
Delete Branches
Use Stash
Use Rebase
Use Cherry Pick
Read Logs
Undo Mistakes
```

If you can do all of the above without searching, you are operating at a strong professional developer level with Git.
