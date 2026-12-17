# Git & GitHub Command Handbook

A practical reference for Git and GitHub commands, including explanations, syntax, examples, and common workflows.

---

# 1. Git Basics

### 1.1 Check Git Version

```bash
git --version
```

Displays the installed Git version.

### 1.2 Initialize a Repository

```bash
git init
```

Initializes a new Git repository in the current directory.

### 1.3 Check Repository Status

```bash
git status
```

Displays the current state of the working directory and staging area.

### 1.4 Add Files to Staging Area

```bash
git add filename.py
```

Stages a specific file.

```bash
git add .
```

Stages all changes in the current directory and its subdirectories.

### 1.5 Commit Changes

```bash
git commit -m "Initial commit"
```

Records staged changes in the Git repository.

### 1.6 View Git Configuration

```bash
git config --list
```

Displays Git configuration settings.

```bash
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```

Sets your global Git username and email.

---

# 2. Git Log and Commit History

### 2.1 View Commit History

```bash
git log
```

Displays detailed commit history, including commit hash, author, date, and message.

### 2.2 Compact Commit History

```bash
git log --oneline
```

Displays each commit in a single line.

### 2.3 View All Branches in Commit History

```bash
git log --oneline --all
```

Displays commit history across all references and branches.

### 2.4 Visualize Commit History

```bash
git log --oneline --graph --all
```

Displays commits as a graphical representation of the branch history.

### 2.5 Show Commit Details

```bash
git show <commit-hash>
```

Displays details of a particular commit, including its changes.

### 2.6 View the Latest Commit

```bash
git log -1
```

Displays information about the latest commit reachable from the current HEAD.

### 2.7 View Commit History with Branch Information

```bash
git log --oneline --decorate --graph --all
```

Useful for understanding branches, HEAD position, and commit relationships.

---

# 3. Understanding HEAD in Git

HEAD is a special reference that identifies the current position in the repository.

Usually, HEAD points to the currently checked-out branch.

### 3.1 Check Current HEAD

```bash
git log -1 --oneline
```

Displays the commit currently pointed to by HEAD.

### 3.2 View HEAD Reference

```bash
cat .git/HEAD
```

Displays the reference stored in HEAD.

Example:

```text
ref: refs/heads/main
```

This means HEAD points to the main branch.

### 3.3 Understanding HEAD Notation

| Notation | Meaning |
|---|---|
| `HEAD` | Current commit |
| `HEAD~1` | First parent of HEAD |
| `HEAD~2` | Two first-parent commits behind HEAD |
| `HEAD^` | First parent of HEAD |
| `HEAD~3` | Three first-parent commits behind HEAD |

### 3.4 What Does `HEAD -> master` Mean?

Consider this output:

```text
abc1234 (HEAD -> master) Initial commit
```

Explanation:

- `HEAD` represents your current position.
- `master` is the branch currently checked out.
- Both HEAD and the master branch point to the same commit.

If you use the main branch, you may see:

```text
abc1234 (HEAD -> main) Initial commit
```

### 3.5 Detached HEAD

When you check out a commit directly:

```bash
git checkout abc1234
```

Git enters a detached HEAD state.

This means HEAD points directly to a commit rather than a branch.

You can inspect old commits, but new commits made in this state may become difficult to find unless you create a branch to preserve them.

Return to a branch using:

```bash
git switch main
```

---

# 4. Git Branching

Branches allow developers to work on different features independently.

### 4.1 List Local Branches

```bash
git branch
```

Displays all local branches.

### 4.2 List All Branches

```bash
git branch -a
```

Displays local and remote-tracking branches.

### 4.3 Create a New Branch

```bash
git branch feature-name
```

Creates a new branch without switching to it.

### 4.4 Switch Branch

```bash
git switch feature-name
```

Switches to an existing branch.

### 4.5 Create and Switch Branch

```bash
git switch -c feature-name
```

Creates a new branch and switches to it.

### 4.6 Delete a Branch

```bash
git branch -d feature-name
```

Deletes a branch that has been merged.

```bash
git branch -D feature-name
```

Forcefully deletes a local branch.

### 4.7 Rename a Branch

```bash
git branch -m new-branch-name
```

Renames the current branch.

### 4.8 Rename Master to Main

```bash
git branch -M main
```

Renames the current branch to main, even if a branch named main already exists.

---

# 5. Git Checkout

`git checkout` is an older command that can switch branches and restore files.

Modern Git provides `git switch` and `git restore` for clearer operations.

### 5.1 Switch Branch

```bash
git checkout main
```

Switches to the main branch.

### 5.2 Create and Switch Branch

```bash
git checkout -b feature-branch
```

Creates a branch and switches to it.

### 5.3 Checkout a Specific Commit

```bash
git checkout <commit-hash>
```

Moves HEAD to a particular commit, resulting in detached HEAD.

### 5.4 Restore a File from the Last Commit

```bash
git checkout -- filename.py
```

Discards unstaged changes in the specified file.

**Warning:** This permanently discards those working-directory changes.

Modern alternative:

```bash
git restore filename.py
```

---

# 6. Git Diff

`git diff` compares changes between different Git states.

### 6.1 Compare Working Directory with Staging Area

```bash
git diff
```

Displays changes that have not been staged.

### 6.2 Compare Staging Area with Last Commit

```bash
git diff --staged
```

Displays changes that have been staged but not committed.

Alternative:

```bash
git diff --cached
```

### 6.3 Compare Two Commits

```bash
git diff commit1 commit2
```

Displays differences between two commits.

### 6.4 Compare Two Branches

```bash
git diff main feature-branch
```

Displays differences between the tips of two branches.

### 6.5 Compare a Specific File

```bash
git diff filename.py
```

Displays unstaged changes in a particular file.

### 6.6 View Summary of Changes

```bash
git diff --stat
```

Displays a summary of changed files and the number of insertions and deletions.

---

# 7. Undoing Changes

### 7.1 Unstage a File

```bash
git restore --staged filename.py
```

Removes a file from the staging area without deleting its working-directory changes.

### 7.2 Discard Unstaged Changes

```bash
git restore filename.py
```

Restores the file to its last committed state.

### 7.3 Undo the Last Commit but Keep Changes Staged

```bash
git reset --soft HEAD~1
```

Moves the current branch backward by one commit while keeping changes staged.

### 7.4 Undo the Last Commit and Unstage Changes

```bash
git reset --mixed HEAD~1
```

Moves the branch backward and keeps changes in the working directory, but unstages them.

### 7.5 Hard Reset

```bash
git reset --hard HEAD~1
```

Moves the branch backward and discards changes in the working directory and staging area.

**Warning:** This can permanently discard uncommitted work.

### 7.6 Revert a Commit

```bash
git revert <commit-hash>
```

Creates a new commit that reverses the changes introduced by a previous commit.

Unlike reset, revert preserves the existing commit history.

---

# 8. Git Merge

Merging combines changes from one branch into another.

### 8.1 Switch to Target Branch

```bash
git switch main
```

### 8.2 Merge Another Branch

```bash
git merge feature-branch
```

Merges feature-branch into the currently checked-out branch.

### 8.3 Abort a Merge

```bash
git merge --abort
```

Attempts to return to the state before the merge began.

### 8.4 Delete Merged Branch

```bash
git branch -d feature-branch
```

Deletes the branch after successful merging.

---

# 9. Git Remote and GitHub

Remote repositories allow local Git repositories to communicate with GitHub.

### 9.1 Add Remote Repository

```bash
git remote add origin https://github.com/username/repository.git
```

Connects the local repository to a GitHub repository.

### 9.2 View Remote URLs

```bash
git remote -v
```

Displays configured remote repository URLs.

### 9.3 Change Remote URL

```bash
git remote set-url origin https://github.com/username/repository.git
```

Updates the URL of an existing remote.

### 9.4 Remove Remote

```bash
git remote remove origin
```

Removes the configured remote connection.

### 9.5 Download Remote Changes

```bash
git fetch origin
```

Downloads remote commits and references without merging them into your current branch.

### 9.6 Pull Changes

```bash
git pull origin main
```

Fetches remote changes and integrates them into the current branch.

### 9.7 Push Changes

```bash
git push origin main
```

Uploads local commits to the remote main branch.

### 9.8 First Push

```bash
git push -u origin main
```

Pushes the main branch and sets its upstream tracking branch.

Future pushes can generally use:

```bash
git push
```

### 9.9 Check Remote Branches

```bash
git branch -r
```

Displays remote-tracking branches.

### 9.10 Check Remote Commit Availability

```bash
git ls-remote origin
```

Lists references and commit hashes available on the remote repository.

---

# 10. Useful Git Workflows

### 10.1 Daily Development Workflow

```bash
git status
git add .
git commit -m "Describe your changes"
git push
```

### 10.2 Working on a New Feature

```bash
git switch main
git pull origin main
git switch -c feature-name

# Make your changes

git add .
git commit -m "Add new feature"
git push -u origin feature-name
```

### 10.3 Clone an Existing Repository

```bash
git clone https://github.com/username/repository.git
```

Downloads a remote repository to your local machine.

### 10.4 Check Differences Before Committing

```bash
git status
git diff
git add .
git diff --staged
git commit -m "Update project"
```

---

# 11. Useful Git Troubleshooting Commands

### 11.1 Check Current Branch

```bash
git branch --show-current
```

### 11.2 Check Repository Root

```bash
git rev-parse --show-toplevel
```

### 11.3 Check Commit Hash

```bash
git rev-parse HEAD
```

### 11.4 Check Ignored Files

```bash
git status --ignored
```

### 11.5 Remove a File from Git Tracking

```bash
git rm --cached filename
```

Removes a file from Git tracking while keeping the local file.

### 11.6 Clean Untracked Files (Preview)

```bash
git clean -n
```

Shows which untracked files would be deleted.

### 11.7 Delete Untracked Files

```bash
git clean -f
```

Deletes untracked files. Use carefully.

### 11.8 Check Who Changed Each Line

```bash
git blame filename.py
```

Displays the commit and author associated with each line.

---

# 12. Important Git Concepts

| Concept | Explanation |
|---|---|
| Repository | A project tracked by Git |
| Working Directory | Files where you make changes |
| Staging Area | Intermediate area containing changes prepared for commit |
| Commit | A saved snapshot of project changes |
| Branch | An independent line of development |
| HEAD | Reference to the current commit position |
| Remote | A linked repository hosted elsewhere |
| Origin | Conventional name for the default remote |
| Merge | Combines changes from different branches |
| Fetch | Downloads remote updates without integrating them |
| Pull | Fetches and integrates remote changes |
| Push | Uploads local commits to a remote |
| Conflict | Occurs when Git cannot automatically combine changes |

---

# 13. Important Notes

1. Always check `git status` before committing.
2. Write meaningful commit messages.
3. Avoid committing `.env`, passwords, API keys, and credentials.
4. Use `.gitignore` to exclude unnecessary files such as virtual environments.
5. Pull or fetch remote changes before collaborating on shared branches.
6. Prefer `git revert` when undoing commits in shared history.
7. Be careful with `git reset --hard` and `git clean -f`.
8. Use feature branches for significant changes.

---

**Maintained as part of the Developer Command Handbook.**