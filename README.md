## Python Practice & GitHub Commands

### Python Fundamentals
1. Variables
2. Conditional Execution
3. Functions
   * Error Handling (`try`/`except`)
4. Files
5. Lists
6. Dictionaries

---

### **22/09/2026**
* **Pull the latest changes while on a different branch**
```bash
git fetch origin
git merge origin/main
```

* **Create a new branch from `main`**
```bash
git checkout main
git pull origin main
git checkout -b feature/your-branch-name
```

---

### **14/10/2026**
* **Revert to a working commit after a bad commit**
View the last 8 working commits:
```bash
git log --oneline -8
```

| **Command** | **Purpose** |
| :--- | :--- |
| `git log --oneline -10` | See recent commits and their hashes |
| `git status` | See staged, unstaged, and untracked files |
| `git reset --hard <hash>` | Move branch and working tree to a previous commit |
| `git push origin main --force` | Overwrite remote history (use carefully) |
| `git rm -r --cached <folder>` | Stop tracking a folder but keep it on disk |
| `git add .gitignore` | Start tracking the ignore rules |
| `git commit -m "message"` | Create a new commit |
| `git push origin main` | Publish the commit to GitHub |

---

### **31/10/2026**
* **Create a focused branch**
```bash
git switch main
git pull --ff-only
git switch -c research/56-data-architecture-recommendation
```

* **Commit to a focused branch**
*Always specify your files—avoid using `git add .`:*
```bash
git add docs/research
git commit -m "docs(research): add behavioral event contract for recommendation platform"
git push -u origin research/56-data-architecture-recommendation
```

* **Unstage files if you already ran `git add .`**
> **Error:** *Updates were rejected because the tip of your current branch is behind its remote counterpart.*

```bash
git restore --staged .
```

* **Pull remote changes when you have unstaged local edits**
  1. Stash your modified files to get a clean working directory:
```bash
git stash
```
  2. Pull the latest changes from GitHub:
```bash
git pull --rebase origin main
```
  3. Bring back your unstaged work:
```bash
git stash pop
```
  4. Push your changes to GitHub:
```bash
git push origin main
```

* **Sync when local files are behind GitHub (and GitHub has the right version)**
  * **Method 1:** Clear local changes and overwrite with GitHub files
```bash
git reset --hard HEAD
git clean -fd
git pull origin main
```
  * **Method 2:** Merge remote and local changes safely
    1. Stash your current VS Code edits:
```bash
git stash -u
```
    2. Pull the commits made on GitHub:
```bash
git pull origin main
```
    3. Reapply your VS Code edits on top:
```bash
git stash pop
```
  * **Method 3:** Simply pull the latest changes from remote
```bash
git pull
```

---

### **11/11/2026**
* **Fix a typo in the last commit message**
```bash
git commit --amend -m "Fixed commit message"
git push origin HEAD --force-with-lease
```

* **Create a Python requirements file**
```bash
pip freeze > requirements.txt
```

* **Run file quality checks before committing (CI/CD & DevOps)**
  1. Check if the file matches official style rules (spacing, naming, indentation):
```bash
npx prettier --check docs/research/behavioral-event-contract.md
```
  2. Format the file to required standards if inconsistencies exist:
```bash
npx prettier --write docs/research/behavioral-event-contract.md
```

---

### **23/11/2026**
* **Create `.gitignore` and exclude items on the fly**
  * **Exclude a folder:**
```bash
echo .ipynb_checkpoints/ >> .gitignore
git add .gitignore
```
  * **Exclude a single file:**
```bash
echo hello.py >> .gitignore
```

---

### **02/12/2026**
* **Switch to a desired branch and pull the latest changes**
  1. List all current local branches:
```bash
git branch
```
  2. Switch to the target branch:
```bash
git checkout branchname
```
  3. Pull the latest changes from remote:
```bash
git pull origin main
```

---

### **19/12/2026**
* **Remove an entire folder tree in Windows CMD (inside VS Code)**
```cmd
rmdir /s /q _site
```
*or*
```cmd
rd /s /q _site
```
  * `rmdir` / `rd`: Removes a directory
  * `/s`: Deletes the entire directory tree
  * `/q`: Quiet mode (skips the `Are you sure (Y/N)?` prompt)

---

### **22/12/2026**
* **Rename the current branch**
```bash
git branch -m chore/4-repo-hygiene
```

* **Delete a branch**
  1. Switch to a different branch first:
```bash
git switch main
```
  2. Delete the target branch:
```bash
git branch -d chore/4-rsacqc
```
