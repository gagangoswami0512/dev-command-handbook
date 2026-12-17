# Git & GitHub Workflow Handbook

A practical guide to everyday Git workflows, branching strategies, collaboration, commits, remote repositories and GitHub management.

---

# 1. Starting a New Project

### 1.1 Create a Project Directory

```bash
mkdir my-project
cd my-project
```

Creates and enters a new project directory.

### 1.2 Initialize Git

```bash
git init
```

Initializes a Git repository in the current directory.

### 1.3 Create a README

```bash
touch README.md
```

Creates a README file for project documentation.

### 1.4 Create a .gitignore File

```bash
touch .gitignore
```

Creates a file specifying which files and directories Git should ignore.

Example `.gitignore` for Python projects:

```gitignore
.venv/
venv/
__pycache__/
*.pyc
.env
.ipynb_checkpoints/
```

### 1.5 First Commit

```bash
git add .
git commit -m "Initial commit"
```

Stages project files and creates the first commit.

---

# 2. Connecting Local Repository to GitHub

### 2.1 Add Remote Repository

```bash
git remote add origin https://github.com/username/repository.git
```

Connects the local repository to a GitHub repository.

### 2.2 Verify Remote

```bash
git remote -v
```

Displays configured remote URLs.

### 2.3 Rename Branch to Main

```bash
git branch -M main
```

Renames the current branch to main.

### 2.4 First Push

```bash
git push -u origin main
```

Pushes the main branch to GitHub and configures upstream tracking.

### 2.5 Subsequent Pushes

```bash
git push
```

Pushes new commits to the configured upstream branch.

---

# 3. Daily Git Workflow

This is the workflow used frequently during project development.

### Step 1: Check Repository Status

```bash
git status
```

Checks modified, staged and untracked files.

### Step 2: Review Changes

```bash
git diff
```

Displays unstaged changes.

### Step 3: Stage Changes

```bash
git add .
```

Stages changes for the next commit.

### Step 4: Review Staged Changes

```bash
git diff --staged
```

Reviews the changes before committing.

### Step 5: Commit Changes

```bash
git commit -m "Add new feature"
```

Creates a commit containing the staged changes.

### Step 6: Push Changes

```bash
git push
```

Uploads commits to GitHub.

---

# 4. Working with Branches

Branches allow developers to work on different features independently.

### 4.1 Create a Feature Branch

```bash
git branch feature-name
```

Creates a new branch.

### 4.2 Switch to a Branch

```bash
git switch feature-name
```

Switches to an existing branch.

### 4.3 Create and Switch to a New Branch

```bash
git switch -c feature-name
```

Creates a branch and immediately switches to it.

### 4.4 List Branches

```bash
git branch
```

Displays local branches.

```bash
git branch -a
```

Displays local and remote-tracking branches.

### 4.5 Push a New Branch to GitHub

```bash
git push -u origin feature-name
```

Publishes the branch and configures its upstream tracking branch.

### 4.6 Delete a Local Branch

```bash
git branch -d feature-name
```

Deletes a merged local branch.

### 4.7 Delete a Remote Branch

```bash
git push origin --delete feature-name
```

Deletes a branch from the remote repository.

---

# 5. Keeping Your Local Repository Updated

### 5.1 Fetch Remote Changes

```bash
git fetch origin
```

Downloads remote commits and references without integrating them into the current branch.

### 5.2 Pull Latest Changes

```bash
git pull origin main
```

Fetches and integrates changes from the remote main branch into the current branch.

### 5.3 Pull Using Rebase

```bash
git pull --rebase origin main
```

Fetches remote changes and rebases local commits on top of the updated branch.

### 5.4 Compare Local and Remote Branches

```bash
git log --oneline HEAD..origin/main
```

Shows commits present on the remote main branch but not reachable from local HEAD.

```bash
git log --oneline origin/main..HEAD
```

Shows commits present locally but not reachable from origin/main.

---

# 6. Merging Feature Branches

Suppose you created a feature branch and completed your work.

### Step 1: Switch to Main

```bash
git switch main
```

Moves to the main branch.

### Step 2: Update Main

```bash
git pull origin main
```

Downloads and integrates the latest main branch changes.

### Step 3: Merge Feature Branch

```bash
git merge feature-name
```

Integrates feature branch changes into the current branch.

### Step 4: Push Updated Main

```bash
git push origin main
```

Uploads the merged changes.

### Step 5: Delete Feature Branch

```bash
git branch -d feature-name
```

Removes the local feature branch after successful merging.

---

# 7. GitHub Pull Request Workflow

Pull Requests (PRs) allow developers to propose changes and request code reviews before merging.

### Step 1: Create a Feature Branch

```bash
git switch -c feature-name
```

### Step 2: Make Changes and Commit

```bash
git add .
git commit -m "Implement feature"
```

### Step 3: Push Feature Branch

```bash
git push -u origin feature-name
```

### Step 4: Create a Pull Request

Open your GitHub repository.

1. Navigate to the Pull requests tab.
2. Select New pull request.
3. Choose the base branch, usually main.
4. Choose your feature branch as the compare branch.
5. Review changes.
6. Create the pull request.

### Step 5: Merge the Pull Request

After review and approval, merge the PR using GitHub's interface.

### Step 6: Update Local Main

```bash
git switch main
git pull origin main
```

Synchronizes the local main branch with GitHub.

---

# 8. Handling Merge Conflicts

A merge conflict occurs when Git cannot automatically combine changes.

### Step 1: Attempt Merge

```bash
git merge feature-name
```

### Step 2: Check Conflicts

```bash
git status
```

Displays files containing merge conflicts.

### Step 3: Open Conflicted Files

```bash
code .
```

Look for conflict markers:

```text
<<<<<<< HEAD
Your current branch changes
=======
Incoming branch changes
>>>>>>> feature-name
```

### Step 4: Resolve Conflicts

Edit the file manually and retain the correct content.

Remove all conflict markers.

### Step 5: Stage Resolved Files

```bash
git add .
```

### Step 6: Complete Merge

```bash
git commit
```

Creates the merge commit when required.

### Step 7: Push Changes

```bash
git push
```

Uploads the resolved changes.

### Abort an Unfinished Merge

```bash
git merge --abort
```

Attempts to return to the pre-merge state.

---

# 9. Cloning Existing Repositories

### 9.1 Clone a Repository

```bash
git clone https://github.com/username/repository.git
```

Downloads a remote repository to the local machine.

### 9.2 Clone into a Custom Directory

```bash
git clone https://github.com/username/repository.git my-folder
```

Clones the repository into a directory named my-folder.

### 9.3 Clone a Specific Branch

```bash
git clone -b branch-name https://github.com/username/repository.git
```

Clones a repository and checks out the specified branch.

### 9.4 Clone Only Recent History

```bash
git clone --depth 1 https://github.com/username/repository.git
```

Creates a shallow clone containing only the latest commit history.

---

# 10. Undoing and Recovering Changes

### 10.1 Unstage Changes

```bash
git restore --staged filename.py
```

Removes a file from the staging area without discarding its working-directory changes.

### 10.2 Discard Unstaged Changes

```bash
git restore filename.py
```

Discards unstaged changes in a file.

### 10.3 Undo Last Commit but Keep Changes

```bash
git reset --soft HEAD~1
```

Removes the latest commit while keeping changes staged.

### 10.4 Undo Last Commit and Unstage Changes

```bash
git reset --mixed HEAD~1
```

Moves the branch backward while keeping changes in the working directory.

### 10.5 Revert a Commit

```bash
git revert commit-hash
```

Creates a new commit that reverses a previous commit.

### 10.6 Recover a Previous HEAD Position

```bash
git reflog
```

Displays the history of changes to HEAD and branch references.

Useful for locating commits after accidental resets or branch movements.

---

# 11. Stashing Changes

Stashing temporarily saves working-directory changes without creating a commit.

### 11.1 Stash Current Changes

```bash
git stash
```

Temporarily saves tracked-file modifications and staged changes.

### 11.2 Stash with a Description

```bash
git stash push -m "Work in progress"
```

Saves changes with a descriptive message.

### 11.3 List Stashes

```bash
git stash list
```

Displays saved stashes.

### 11.4 Apply Latest St
