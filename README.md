# AI


---

## Experiment 1: Initialize a Repository, Stage, and Commit
* **Step 1:** `mkdir mydirectory`
* **Step 2:** `cd mydirectory`
* **Step 3:** `git init`
* **Step 4:** `git config user.name "Your Name"`
* **Step 5:** `git config user.email "your_email@example.com"`
* **Step 6:** `echo "Hello Git" > file.txt`
* **Step 7:** `git status`
* **Step 8:** `git add file.txt`
* **Step 9:** `git commit -m "Add file.txt to repo"`
* **Step 10:** `git status`

---

## Experiment 2: Create a Branch, Switch, and Merge into `master`
* **Step 1:** `git branch`
* **Step 2:** `git branch feature-branch`
* **Step 3:** `git switch feature-branch`
* **Step 4:** `echo "i am working on login module" > login.txt`
* **Step 5:** `git add login.txt`
* **Step 6:** `git commit -m "adding login module"`
* **Step 7:** `git switch master`
* **Step 8:** `git merge feature-branch`
* **Step 9:** `ls`

---

## Experiment 3: Stash Changes, Switch Branches, and Apply Stash
* **Step 1:** `mkdir GitStashLab && cd GitStashLab && git init`
* **Step 2:** `echo "My College Project" > project.txt`
* **Step 3:** `git add project.txt && git commit -m "Initial project"`
* **Step 4:** `git branch feature-branch`
* **Step 5:** `git switch feature-branch`
* **Step 6:** `echo "Login Module - Work in Progress" >> project.txt`
* **Step 7:** `git status`
* **Step 8:** `git stash`
* **Step 9:** `git switch master`
* **Step 10:** `git switch feature-branch`
* **Step 11:** `git stash apply`
* **Step 12:** `git status`

---

## Experiment 4: Clone a Remote Git Repository
* **Step 1:** `git clone <repository_url>`
* **Step 2:** `cd <repository-name>`
* **Step 3:** `ls`
* **Step 4:** `git remote -v`

---

## Experiment 5: Fetch Latest Changes and Rebase Local Branch
* **Step 1:** `cd <repository-name>`
* **Step 2:** `git fetch origin`
* **Step 3:** `git rebase origin/<branch-name>`
* **Step 4:** `git rebase --continue` *(only if conflicts occur)*
* **Step 5:** `git log --oneline --graph --all`
* **Step 6:** `git push origin <branch-name>` *(optional, to update remote)*

---

## Experiment 6: Merge `feature-branch` into `master` with Custom Commit Message
* **Step 1:** `mkdir collegewebsite && cd collegewebsite && git init`
* **Step 2:** `echo "College Management System" > README.md`
* **Step 3:** `git add README.md && git commit -m "Initial project commit"`
* **Step 4:** `git remote add origin <repository_url>`
* **Step 5:** `git push -u origin master`
* **Step 6:** `git switch -c feature-branch`
* **Step 7:** `echo "Login Module developed by Student 1" > login.txt`
* **Step 8:** `git add login.txt && git commit -m "Added login module"`
* **Step 9:** `git push -u origin feature-branch`
* **Step 10:** `git switch master`
* **Step 11:** `git fetch origin`
* **Step 12:** `git merge --no-ff feature-branch -m "Merged feature-branch into master"`
* **Step 13:** `git push origin master`
* **Step 14:** `git log --oneline --graph --all`

---

## Experiment 7: Create a Lightweight Git Tag (`v1.0`)
* **Step 1:** `mkdir student-project && cd student-project && git init`
* **Step 2:** `echo "Student Management System" > project.txt`
* **Step 3:** `git add project.txt && git commit -m "Complete version 1.0"`
* **Step 4:** `git tag v1.0`
* **Step 5:** `git tag`
* **Step 6:** `git show v1.0`
* **Step 7:** `echo "Feature: Student Login" >> project.txt`
* **Step 8:** `git add project.txt && git commit -m "Add student login feature"`
* **Step 9:** `git log --oneline`

---

## Experiment 8: Cherry-Pick a Range of Commits from `source-branch`
* **Step 1:** `mkdir cherry-pick-demo && cd cherry-pick-demo && git init`
* **Step 2:** `echo "Student Management System" > project.txt`
* **Step 3:** `git add project.txt && git commit -m "Initial project setup"`
* **Step 4:** `git switch -c source-branch`
* **Step 5:** `echo "Student Registration" >> project.txt && git add project.txt && git commit -m "Add student registration"`
* **Step 6:** `echo "Student Login" >> project.txt && git add project.txt && git commit -m "Add student login"`
* **Step 7:** `echo "Student Search" >> project.txt && git add project.txt && git commit -m "Add student search"`
* **Step 8:** `git switch master`
* **Step 9:** `git log --oneline source-branch`
* **Step 10:** `git cherry-pick <start-commit-id>^..<end-commit-id>`
* **Step 11:** `git log --oneline`

---

## Experiment 9: View Details of a Specific Commit
* **Step 1:** `mkdir commit-demo && cd commit-demo && git init`
* **Step 2:** `echo "Student Management System" > project.txt && git add project.txt && git commit -m "Create student management project"`
* **Step 3:** `echo "Add student registration" >> project.txt && git add project.txt && git commit -m "Add student registration"`
* **Step 4:** `git log --oneline`
* **Step 5:** `git show <commit-id>`
* **Step 6:** `git log -1 --format=fuller <commit-id>`

---

## Experiment 10: Filter Commits by Author and Date Range
* **Step 1:** `mkdir author-filter-demo && cd author-filter-demo && git init`
* **Step 2:** `git config user.name "JohnDoe" && git config user.email "john@example.com"`
* **Step 3:** `echo "Attendance module" >> project.txt && git add project.txt`
* **Step 4:** `GIT_AUTHOR_DATE="2025-01-10T10:00:00" GIT_COMMITTER_DATE="2025-01-10T10:00:00" git commit -m "Add attendance module"`
* **Step 5:** `git log --oneline`
* **Step 6:** `git log --author="JohnDoe"`
* **Step 7:** `git log --author="JohnDoe" --since="2025-01-01" --until="2025-12-31"`
* **Step 8:** `git log --author="JohnDoe" --since="2025-01-01" --before="2026-01-01" --oneline`

---

## Experiment 11: Display the Last Five Commits
* **Step 1:** `mkdir commit-history-demo && cd commit-history-demo && git init`
* **Step 2:** Make 5 commits (e.g., `echo "v1" > project.txt && git add project.txt && git commit -m "Commit 1"`, repeat 5 times)
* **Step 3:** `git log -5`
* **Step 4:** `git log -n 5`
* **Step 5:** `git log -5 --oneline`

---

## Experiment 12: Undo Changes Introduced by a Specific Commit (`abc123`)
* **Step 1:** `mkdir revert-demo && cd revert-demo && git init`
* **Step 2:** `echo "Student Management System" > project.txt && git add project.txt && git commit -m "Initial project setup"`
* **Step 3:** `echo "Student Login Feature" >> project.txt && git add project.txt && git commit -m "Add student login"`
* **Step 4:** `git log --oneline`
* **Step 5:** `git revert <commit-id>` *(or `git revert abc123`)*
* **Step 6:** `git revert --no-edit <commit-id>` *(skips opening the editor)*
* **Step 7:** `git add project.txt && git revert --continue` *(only if conflicts occur)*
* **Step 8:** `git revert --abort` *(only to cancel an in-progress revert)*
* **Step 9:** `git log --oneline`
