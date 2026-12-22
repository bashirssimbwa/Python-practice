## Python-practice & Github Commands
Python Fundamentals 
1. Variables
2. Conditional Execution
3. Functions
    - Error Handling(Try/Except)
4. Files
5. Lists
6. Dictionaries 

**22/09/2026**

**- Incase we want to pull latest changes but we are on a diffrent branch**
  - git fetch origin
  - git merge origin/main
- How to create a branch from main branch
   - git checkout main
   - git pull origin main
   - git checkout -b feature/your-branch-name

**14/10/2026**

**- In case you want to revert to a good working commit after a bad commit.**
   - git log --oneline -8 (8 last working commits)
   
| Command | Purpose |
| :--- | :--- |
| `git log --oneline -10` | See recent commits and their hashes |
| `git status` | See staged, unstaged and untracked files |
| `git reset --hard <hash>` | Move branch + working tree to a previous commit |
| `git push origin main --force` | Overwrite remote history (use carefully) |
| `git rm -r --cached <folder>` | Stop tracking a folder but keep it on disk |
| `git add .gitignore` | Start tracking the ignore rules |
| `git commit -m "message"` | Create a new commit |
| `git push origin main` | Publish the commit to GitHub |



 **31/10/2026**

**- Creating a focussed Branch**
  - git switch main
  - git pull --ff-only
  - git switch -c research/56-data-architecture-recommendation
    
**- Committing to a Focussed Branch**
 - **Always specify your work , avoid using git add .**
      - git add docs/research
      - git commit -m "docs(research): add behavioral event contract for recommendation platform"
      - git push -u origin research/56-data-architecture-recommendation
 
- **Incase u had already run git add . and u want to revert to the last working state**
  - **Error⚠: Updates were rejected because the tip of your current branch is behind
hint: its remote counterpart. If you want to integrate the remote changes,**
  -  git restore --staged
- **Incase u had unstaged Changes but still want to revert to the last working state**
  - **Step 1:** Stash; temporarily shelves your modified files and leaves you with a clean working directory
      - git stash
   - **step 2:** Pull the latest changes from github
        - git pull --rebase origin main
   - **Step 3:** Bring back your unstaged work
           - git stash pop
   - **Step 4:** Push your changes Github
      - git push origin  main

- **Incase the files in the Local folder are behind the ones in Github , and the ones in github are the most relevant**
 - **Method 1:**(clear the local files , consider the github files)
    - git reset --hard HEAD
    - git clean -fd
    - git pull origin main 
- **Method 2:** (Incase u want to merge the remote and local changes)
    - **Step 1:** stash your current VS code edits to a safe place
      - git stash -u
    - **step 2:** Pull the 3 commits you made on github:
      -  git pull origin main 
    - **step 3:** Bring your VS code edits back on top
      - git stash pop

  - **Method 3:**(Just pull the latest changes from remote)
    - git pull 

**11/11/2026**
  - **Incase of a typho in the commit message**
      - git commit --amend -m "Fixed commit message"
      - git push origin HEAD --force-with-lease
  
  - **Creating a Requirements File**
    - pip freeze > requirements.txt


  - **File Quality Checks before commit in CI-CD and DevOps**
    - **Checking if the file matches our project's official style /rules(Spacing , naming conventions, or identation)**
    - **Step1: Check/scan for if style rules were adered to**
        - npx prettier --check docs/research/behavioral-event-contract.md
    - **Step 2: Incase of Inconsistencies, Format the file to required standards**  
      - npx prettier --write docs/research/behavioral-event-contract.md


**23/11/2026**
  - **To create gitignore and add a file to exclude on the fly**
  
  - **Incase its a folder:**
    - echo .ipynb_checkpoints/ >> .gitignore
    - **Step 2:** git add .ignore

   - **Incase its just a single file:**
      - echo .hello.py >> .gitignore

**2/12/2026**
  - **To get to a desired branch and pull the Latest Remote changes**
    - **step 1: List all the current Local branches**
      - git branch
    - **Step 2: Get to the desired branch**
      - git checkout branchname
    - **step 3: Pull the latest changes from remote**
      - git pull origin main

**19/12/2026**
  - **Removing an entire sub tree folder in cmd(Working in Vscode)**  
    - rmdir /s /q _site   or    
    - rd /s /q _site

      - **rmdir** Removes a directory
      - **/s** Deletes the entire directory tree
      - **/q**: Quiet mode; Skips the Are sure(Y/N)? 

**22/12/2026**
   - **Renaming a branch**
     - git branch -m chore/4-repo-hygiene

  - **Deleting a branch**
    - **Step 1: First swicth to a different branch**
        - git switch main
    - **Step 2: Delete  the Branch**
        - git branch -d chore/4-rsacqc
     








