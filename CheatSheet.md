# Bash & Git Command Cheat Sheet

> **Quick reference for Git Bash commands**  
> For Windows users using Git Bash terminal

---

## 📁 **File & Directory Management**

### **Navigation**

```bash
# Print current directory (where am I?)
pwd

# List files in current directory
ls

# List with details (permissions, size, date)
ls -l

# List including hidden files (files starting with .)
ls -a

# List with details AND hidden files
ls -la

# Change directory
cd folder_name

# Go up one level
cd ..

# Go to home directory
cd ~

# Go to previous directory
cd -

# Go to root of drive (in Git Bash on Windows)
cd /c/     # C drive
cd /d/     # D drive
```

---

### **Creating Files & Directories**

```bash
# Create empty file
touch filename.txt

# Create multiple files at once
touch file1.py file2.py file3.py

# Create directory
mkdir folder_name

# Create nested directories (parent + child)
mkdir -p parent/child/grandchild

# Create file with content (single line)
echo "Hello World" > file.txt

# Append to existing file
echo "More text" >> file.txt
```

---

### **Viewing Files**

```bash
# Display entire file contents
cat filename.txt

# Display first 10 lines
head filename.txt

# Display first 5 lines
head -n 5 filename.txt

# Display last 10 lines
tail filename.txt

# Display last 20 lines
tail -n 20 filename.txt

# View file with scrolling (q to quit)
less filename.txt

# Count lines, words, characters
wc filename.txt

# Count just lines
wc -l filename.txt
```

---

### **Copying, Moving, Renaming**

```bash
# Copy file
cp source.txt destination.txt

# Copy file to directory
cp file.txt folder/

# Copy directory (recursive)
cp -r source_folder/ destination_folder/

# Move/rename file
mv oldname.txt newname.txt

# Move file to directory
mv file.txt folder/

# Move multiple files
mv file1.txt file2.txt folder/
```

---

### **Deleting**

```bash
# Delete file
rm filename.txt

# Delete multiple files
rm file1.txt file2.txt file3.txt

# Delete directory (must be empty)
rmdir folder_name

# Delete directory and all contents (BE CAREFUL!)
rm -r folder_name

# Delete with confirmation prompt for each file
rm -i file.txt

# Force delete without prompts (VERY DANGEROUS!)
rm -rf folder_name

# Delete all .txt files in current directory
rm *.txt

# Delete all files starting with "test"
rm test*
```

---

### **Searching & Finding**

```bash
# Find files by name (case-insensitive)
find . -iname "*.py"

# Find all Python files
find . -name "*.py"

# Search for text inside files
grep "search_term" filename.txt

# Search recursively in all files
grep -r "search_term" .

# Search case-insensitive
grep -i "search_term" filename.txt

# Count matches
grep -c "search_term" filename.txt

# Show line numbers
grep -n "search_term" filename.txt
```

---

### **File Permissions (Less common on Windows)**

```bash
# Make file executable
chmod +x script.sh

# View detailed permissions
ls -l

# Change ownership (Linux/Mac mainly)
chown user:group filename
```

---

## 🔧 **System & Process Commands**

```bash
# Clear terminal screen
clear

# Show command history
history

# Exit terminal
exit

# Print text to screen
echo "Hello World"

# Show current user
whoami

# Show environment variables
env

# Show specific environment variable
echo $PATH
echo $HADOOP_HOME

# Set environment variable (current session)
export HADOOP_HOME=/c/hadoop

# Run previous command
!!

# Run command from history (number from history command)
!123

# Create alias (shortcut)
alias ll='ls -la'
```

---

## 🌳 **Git Basics**

### **Setup & Configuration**

```bash
# Set your name (first time setup)
git config --global user.name "Your Name"

# Set your email (first time setup)
git config --global user.email "your.email@example.com"

# View all config settings
git config --list

# View specific setting
git config user.name

# Set default editor
git config --global core.editor "code"
```

---

### **Creating & Cloning Repositories**

```bash
# Initialize new Git repository in current folder
git init

# Clone existing repository
git clone https://github.com/username/repo-name.git

# Clone to specific folder name
git clone https://github.com/username/repo-name.git my-folder
```

---

### **Checking Status**

```bash
# Show status (changed files, staged files, branch)
git status

# Short status (compact view)
git status -s

# Show commit history
git log

# Show last 5 commits
git log -n 5

# Show compact log (one line per commit)
git log --oneline

# Show log with graph
git log --oneline --graph

# Show changes in files (what you've modified)
git diff

# Show staged changes
git diff --staged
```

---

### **Staging & Committing**

```bash
# Stage single file
git add filename.txt

# Stage all files in current directory
git add .

# Stage all Python files
git add *.py

# Stage specific directory
git add src/

# Stage all modified files (not new files)
git add -u

# Unstage file (keep changes)
git restore --staged filename.txt

# Commit staged changes
git commit -m "Your commit message"

# Stage and commit in one command (only tracked files)
git commit -am "Your message"

# Amend last commit (add forgotten files or fix message)
git add forgotten_file.txt
git commit --amend -m "New message"
```

---

### **Branches**

```bash
# List all branches (* shows current)
git branch

# List remote branches too
git branch -a

# Create new branch
git branch branch-name

# Switch to branch
git checkout branch-name

# Create and switch to new branch (one command)
git checkout -b branch-name

# Rename current branch
git branch -m new-name

# Delete branch (must not be on it)
git branch -d branch-name

# Force delete branch (even if unmerged)
git branch -D branch-name

# Merge branch into current branch
git merge branch-name
```

---

### **Remote Repositories**

```bash
# List remote repositories
git remote -v

# Add remote repository
git remote add origin https://github.com/username/repo.git

# Change remote URL
git remote set-url origin https://github.com/username/new-repo.git

# Remove remote
git remote remove origin

# Fetch changes from remote (don't merge)
git fetch origin

# Pull changes from remote (fetch + merge)
git pull

# Pull from specific branch
git pull origin main

# Push to remote
git push

# Push to specific remote and branch
git push origin main

# Push new branch to remote
git push -u origin branch-name

# Force push (DANGEROUS - overwrites remote)
git push --force

# Delete remote branch
git push origin --delete branch-name
```

---

### **Undoing Changes**

```bash
# Discard changes in file (revert to last commit)
git restore filename.txt

# Discard all changes in directory
git restore .

# Unstage file (keep changes)
git restore --staged filename.txt

# Reset to last commit (keep changes unstaged)
git reset HEAD~1

# Reset to last commit (DISCARD all changes)
git reset --hard HEAD~1

# Reset to specific commit
git reset --hard abc123

# Revert commit (creates new commit that undoes changes)
git revert abc123

# View file from different commit
git show abc123:filename.txt

# Restore file from previous commit
git restore --source=abc123 filename.txt
```

---

### **Stashing (Temporarily Save Changes)**

```bash
# Save current changes temporarily
git stash

# Save with description
git stash save "Work in progress"

# List all stashes
git stash list

# Apply most recent stash (keep in stash)
git stash apply

# Apply specific stash
git stash apply stash@{2}

# Apply and remove from stash
git stash pop

# Delete specific stash
git stash drop stash@{0}

# Delete all stashes
git stash clear

# Show what's in a stash
git stash show
```

---

### **Tags**

```bash
# List tags
git tag

# Create tag
git tag v1.0.0

# Create annotated tag (with message)
git tag -a v1.0.0 -m "Version 1.0.0 release"

# Push tag to remote
git push origin v1.0.0

# Push all tags
git push origin --tags

# Delete local tag
git tag -d v1.0.0

# Delete remote tag
git push origin --delete v1.0.0
```

---

### **Viewing History & Differences**

```bash
# Show commit history
git log

# Show compact history
git log --oneline

# Show last 5 commits
git log -n 5

# Show history with file changes
git log --stat

# Show history with actual changes
git log -p

# Show who changed each line in file
git blame filename.txt

# Search commits by message
git log --grep="bug fix"

# Show commits by author
git log --author="John"

# Show commits in date range
git log --since="2024-01-01" --until="2024-12-31"
```

---

### **Ignoring Files (.gitignore)**

Create `.gitignore` file in root of repository:

```bash
# Create .gitignore file
touch .gitignore

# Example .gitignore contents:
# Ignore Python cache
__pycache__/
*.pyc

# Ignore virtual environments
venv/
env/

# Ignore IDE files
.vscode/
.idea/

# Ignore OS files
.DS_Store
Thumbs.db

# Ignore data files
data/
*.csv
*.parquet

# Ignore logs
*.log

# But track specific file (exception)
!important.log
```

---

## 🔄 **Common Workflows**

### **Daily Workflow**

```bash
# 1. Check status
git status

# 2. Pull latest changes
git pull

# 3. Make changes to files...

# 4. Check what changed
git status
git diff

# 5. Stage changes
git add .

# 6. Commit
git commit -m "Descriptive message about what you did"

# 7. Push to remote
git push
```

---

### **Starting New Feature**

```bash
# 1. Make sure main is up to date
git checkout main
git pull

# 2. Create feature branch
git checkout -b feature/new-feature

# 3. Make changes and commit
git add .
git commit -m "Add new feature"

# 4. Push feature branch
git push -u origin feature/new-feature

# 5. Create Pull Request on GitHub (via web interface)

# 6. After merge, delete local branch
git checkout main
git pull
git branch -d feature/new-feature
```

---

### **Fix Mistake in Last Commit**

```bash
# Made a typo in commit message or forgot a file?

# Add forgotten file
git add forgotten_file.txt

# Amend last commit
git commit --amend -m "Fixed commit message"

# Force push (if already pushed)
git push --force
```

---

### **Undo Last Commit (Keep Changes)**

```bash
# Undo commit but keep changes staged
git reset --soft HEAD~1

# Undo commit and unstage changes
git reset HEAD~1

# Undo commit and discard all changes (CAREFUL!)
git reset --hard HEAD~1
```

---

### **Restore Files from Last Commit**

```bash
# Restore single file
git restore filename.txt

# Restore all files
git restore .

# Restore from specific commit
git restore --source=abc123 filename.txt

# Restore entire directory
git restore src/
```

---

## 🎯 **Bash Shortcuts & Tips**

### **Keyboard Shortcuts**

```bash
# Auto-complete (press Tab)
cd Do[Tab]  # Autocompletes to "Documents/"

# Previous command
↑ (Up arrow)

# Clear line
Ctrl + U

# Clear screen
Ctrl + L  (or type: clear)

# Stop running command
Ctrl + C

# Search command history
Ctrl + R  (then type to search)

# End of line
Ctrl + E

# Beginning of line
Ctrl + A
```

---

### **Wildcards & Patterns**

```bash
# * matches any characters
ls *.py        # All Python files
rm test_*.txt  # All files starting with "test_"

# ? matches single character
ls file?.txt   # file1.txt, file2.txt, etc.

# [] matches characters in range
ls file[1-3].txt  # file1.txt, file2.txt, file3.txt

# {} for multiple patterns
cp *.{py,txt} backup/  # Copy all .py and .txt files
```

---

### **Command Chaining**

```bash
# Run commands sequentially (regardless of success)
mkdir new_folder; cd new_folder; touch readme.md

# Run next command only if previous succeeds
git add . && git commit -m "Update" && git push

# Run next command only if previous fails
git pull || echo "Pull failed!"

# Redirect output to file (overwrite)
ls -la > files.txt

# Append output to file
ls -la >> files.txt

# Pipe output to another command
cat file.txt | grep "error" | wc -l
```

---

### **Useful Aliases (Add to ~/.bashrc)**

```bash
# Common Git aliases
alias gs='git status'
alias ga='git add'
alias gc='git commit -m'
alias gp='git push'
alias gl='git log --oneline'
alias gd='git diff'

# Directory shortcuts
alias ll='ls -la'
alias ..='cd ..'
alias ...='cd ../..'

# Safety aliases
alias rm='rm -i'  # Confirm before delete
alias cp='cp -i'  # Confirm before overwrite
```

---

## 🚨 **Dangerous Commands (Be Careful!)**

```bash
# Delete everything in directory
rm -rf *           # VERY DANGEROUS!

# Force push (overwrites remote)
git push --force   # Can lose others' work!

# Hard reset (loses uncommitted changes)
git reset --hard   # Cannot undo!

# Delete branch with unmerged changes
git branch -D branch-name  # Loses work!
```

---

## 💡 **Pro Tips**

1. **Use Tab for auto-complete** - Saves typing and prevents typos
2. **Use ↑ arrow** - Cycle through command history
3. **Use `git status` often** - Always know what's happening
4. **Commit small, commit often** - Easier to track changes
5. **Write good commit messages** - Future you will thank you
6. **Pull before you push** - Avoid merge conflicts
7. **Use branches** - Keep main/master stable
8. **Don't commit secrets** - API keys, passwords, etc.
9. **Use .gitignore** - Don't commit generated files
10. **Read error messages** - They usually tell you what's wrong!

---

## 📚 **Quick Reference Card**

### **Most Used Commands**

| Task | Command |
|------|---------|
| Where am I? | `pwd` |
| What's here? | `ls` or `ls -la` |
| Go somewhere | `cd folder` |
| Go up | `cd ..` |
| Create file | `touch file.txt` |
| Create folder | `mkdir folder` |
| View file | `cat file.txt` |
| Copy file | `cp src dest` |
| Move/rename | `mv old new` |
| Delete file | `rm file.txt` |
| Delete folder | `rm -r folder` |
| | |
| Git status | `git status` |
| Stage files | `git add .` |
| Commit | `git commit -m "msg"` |
| Push | `git push` |
| Pull | `git pull` |
| New branch | `git checkout -b name` |
| Switch branch | `git checkout name` |
| Undo changes | `git restore .` |
| View history | `git log --oneline` |

---

## 🆘 **Common Mistakes & Fixes**

### **"I committed to the wrong branch!"**
```bash
# Move commits to new branch
git branch new-branch
git reset --hard HEAD~1
git checkout new-branch
```

### **"I need to undo my last commit!"**
```bash
# Keep changes
git reset --soft HEAD~1

# Discard changes
git reset --hard HEAD~1
```

### **"I deleted a file I need!"**
```bash
# If not committed yet
git restore filename.txt

# If already committed
git checkout HEAD~1 -- filename.txt
```

### **"Merge conflict help!"**
```bash
# 1. See conflicted files
git status

# 2. Open files, fix conflicts (look for <<<<<<, ======, >>>>>>)

# 3. Stage resolved files
git add .

# 4. Complete merge
git commit -m "Resolved merge conflicts"
```

### **"I accidentally committed a large file!"**
```bash
# Remove from last commit
git rm --cached large_file.dat
git commit --amend -m "Remove large file"

# Add to .gitignore
echo "large_file.dat" >> .gitignore
```

---

*Keep this cheat sheet handy - you'll reference it constantly!*
