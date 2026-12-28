# AI

$content = Get-Content F:\babe_babe\frontend\src\styles.css -Raw

$replacement = @"
.center-core {
  grid-column: 2;
  grid-row: 1 / span 2;
  display: flex;
  align-items: center;
  justify-content: center;
  background: transparent;
  border: none;
  position: relative;
  perspective: 1000px;
  overflow: hidden;
}
.hologram-container {
  width: 100%;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
  transform-style: preserve-3d;
}
.globe-overlay {
  transition: opacity 0.5s;
  position: relative;
  width: 100%;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
}
.globe-orb {
  width: min(40vh, 250px);
  height: min(40vh, 250px);
  border-radius: 50%;
  border: 2px dashed rgba(0, 212, 255, 0.4);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  box-shadow: inset 0 0 60px rgba(0, 212, 255, 0.3), 0 0 60px rgba(0, 212, 255, 0.3);
  animation: spinOrb 20s linear infinite, popupOrb 1.5s cubic-bezier(0.175, 0.885, 0.32, 1.275) forwards;
  position: absolute;
}
.globe-orb::before {
  content: '';
  position: absolute;
  width: min(50vh, 320px);
  height: min(50vh, 320px);
  border: 1px solid rgba(0, 212, 255, 0.15);
  border-radius: 50%;
  animation: spinReverse 15s linear infinite;
  transform: rotateX(75deg);
  box-shadow: 0 0 20px rgba(0,212,255,0.1);
}
.globe-orb::after {
  content: '';
  position: absolute;
  width: min(30vh, 200px);
  height: min(30vh, 200px);
  border: 2px dotted rgba(59, 130, 246, 0.5);
  border-radius: 50%;
  animation: spinOrb 10s linear infinite;
}
.globe-text {
  position: absolute;
  text-align: center;
  z-index: 10;
  animation: popupText 2s cubic-bezier(0.175, 0.885, 0.32, 1.275) forwards;
}
.globe-text h1 {
  font-size: min(3rem, 5vw);
  font-weight: 800;
  letter-spacing: 8px;
  color: #fff;
  text-shadow: 0 0 30px var(--accent-cyan), 0 0 10px var(--accent-cyan);
}
.globe-text p {
  font-size: 1rem;
  letter-spacing: 4px;
  color: var(--accent-cyan);
  font-weight: 600;
}
.hologram-girl {
  width: 100%;
  height: 100%;
  object-fit: contain;
  opacity: 0;
  transition: opacity 0.5s;
  z-index: 20;
  filter: drop-shadow(0 0 20px rgba(0, 212, 255, 0.6));
}
.hologram-girl.active {
  opacity: 1;
}
.globe-overlay.hidden {
  opacity: 0;
}

/* WAKE POPUP */
.wake-popup {
  position: fixed;
  bottom: 80px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 12px;
  z-index: 9999;
  animation: popupText 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275) forwards;
}
.wake-ring {
  width: 60px;
  height: 60px;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(0,212,255,0.8), rgba(0,212,255,0.2));
  box-shadow: 0 0 30px var(--accent-cyan);
  animation: pulse 1s infinite alternate;
}
.wake-text {
  font-size: 1.2rem;
  font-weight: 700;
  color: #fff;
  text-shadow: 0 0 10px var(--accent-cyan);
  letter-spacing: 2px;
}
"@

$content = $content -replace '(?s)\.center-core \{.*?(?=\.live-feed \{)', ($replacement + "`n")
Set-Content F:\babe_babe\frontend\src\styles.css $content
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













































# Complete Git Lab Manual (Experiments 1 to 12)

**Main Directory:** `Shiru`  
**Environment:** Ubuntu Terminal (`bash`)

---

## Global Setup (Run Once Before Experiment 1)

**Step 1:**
```bash
git --version
```
Output:
```text
git version 2.x.x
```

**Step 2:**
```bash
git config --global user.name "Shrirang Nemagoudar"
```
Output:
*(No output — saved globally)*

**Step 3:**
```bash
git config --global user.email "nemagoudarshrirang@gmail.com"
```
Output:
*(No output — saved globally)*

**Step 4:**
```bash
git config --global --list
```
Output:
```text
user.name=Shrirang Nemagoudar
user.email=nemagoudarshrirang@gmail.com
```

---

## Experiment 1: Initialize a Repository, Stage, and Commit

**Step 1:**
```bash
mkdir Shiru
```
Output:
*(No output — directory `Shiru` created)*

**Step 2:**
```bash
cd Shiru
```
Output:
*(Prompt changes to `~/Shiru$`)*

**Step 3:**
```bash
git init
```
Output:
```text
Initialized empty Git repository in /home/ubuntu/Shiru/.git/
```

**Step 4:**
```bash
echo "Hello Git" > file.txt
```
Output:
*(No output — `file.txt` created)*

**Step 5:**
```bash
git status
```
Output:
```text
On branch master

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        file.txt

nothing added to commit but untracked files present (use "git add" to track)
```

**Step 6:**
```bash
git add file.txt
```
Output:
*(No output — `file.txt` staged)*

**Step 7:**
```bash
git commit -m "Add file.txt to repo"
```
Output:
```text
[master (root-commit) e77f2fd] Add file.txt to repo
 1 file changed, 1 insertion(+)
 create mode 100644 file.txt
```

**Step 8:**
```bash
git status
```
Output:
```text
On branch master
nothing to commit, working tree clean
```

---

## Experiment 2: Create a Branch, Switch, and Merge into `master`

**Step 1:**
```bash
git branch
```
Output:
```text
* master
```

**Step 2:**
```bash
git branch feature-branch
```
Output:
*(No output — `feature-branch` created)*

**Step 3:**
```bash
git branch
```
Output:
```text
  feature-branch
* master
```

**Step 4:**
```bash
git switch feature-branch
```
Output:
```text
Switched to branch 'feature-branch'
```

**Step 5:**
```bash
echo "i am working on login module" > login.txt
```
Output:
*(No output — `login.txt` created)*

**Step 6:**
```bash
git add login.txt
```
Output:
*(No output — `login.txt` staged)*

**Step 7:**
```bash
git commit -m "adding login module"
```
Output:
```text
[feature-branch 21a99ad] adding login module
 1 file changed, 1 insertion(+)
 create mode 100644 login.txt
```

**Step 8:**
```bash
ls
```
Output:
```text
file.txt  login.txt
```

**Step 9:**
```bash
git switch master
```
Output:
```text
Switched to branch 'master'
```

**Step 10:**
```bash
ls
```
Output:
```text
file.txt
```

**Step 11:**
```bash
git merge feature-branch
```
Output:
```text
Updating e77f2fd..21a99ad
Fast-forward
 login.txt | 1 +
 1 file changed, 1 insertion(+)
 create mode 100644 login.txt
```

**Step 12:**
```bash
ls
```
Output:
```text
file.txt  login.txt
```

---

## Experiment 3: Stash Changes, Switch Branches, and Apply Stash

**Step 1:**
```bash
git switch feature-branch
```
Output:
```text
Switched to branch 'feature-branch'
```

**Step 2:**
```bash
echo "working on registration module" > reg.txt
```
Output:
*(No output — `reg.txt` created)*

**Step 3:**
```bash
git add reg.txt
```
Output:
*(No output — `reg.txt` staged)*

**Step 4:**
```bash
git status
```
Output:
```text
On branch feature-branch
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        new file:   reg.txt
```

**Step 5:**
```bash
git stash
```
Output:
```text
Saved working directory and index state WIP on feature-branch: 21a99ad adding login module
```

**Step 6:**
```bash
git status
```
Output:
```text
On branch feature-branch
nothing to commit, working tree clean
```

**Step 7:**
```bash
git switch master
```
Output:
```text
Switched to branch 'master'
```

**Step 8:**
```bash
git switch feature-branch
```
Output:
```text
Switched to branch 'feature-branch'
```

**Step 9:**
```bash
ls
```
Output:
```text
file.txt  login.txt
```

**Step 10:**
```bash
git stash apply
```
Output:
```text
On branch feature-branch
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        new file:   reg.txt
```

**Step 11:**
```bash
ls
```
Output:
```text
file.txt  login.txt  reg.txt
```

**Step 12:**
```bash
git status
```
Output:
```text
On branch feature-branch
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        new file:   reg.txt
```

---

## Experiment 4: Clone a Remote Git Repository

**Step 1:**
```bash
cd ~/Shiru
```
Output:
*(Prompt is `~/Shiru$`)*

**Step 2:**
```bash
git clone https://github.com/username/repo-name.git
```
Output:
```text
Cloning into 'repo-name'...
remote: Enumerating objects: 46, done.
remote: Counting objects: 100% (46/46), done.
remote: Compressing objects: 100% (40/40), done.
Receiving objects: 100% (46/46), done.
```

**Step 3:**
```bash
cd repo-name
```
Output:
*(Prompt changes to `~/Shiru/repo-name$`)*

**Step 4:**
```bash
ls
```
Output:
```text
README.md  pgm1.txt
```

**Step 5:**
```bash
git remote -v
```
Output:
```text
origin  https://github.com/username/repo-name.git (fetch)
origin  https://github.com/username/repo-name.git (push)
```

---

## Experiment 5: Fetch Latest Changes and Rebase Local Branch

**Step 1:**
```bash
cd ~/Shiru/repo-name
```
Output:
*(Prompt is `~/Shiru/repo-name$`)*

**Step 2:**
```bash
git fetch origin
```
Output:
```text
remote: Enumerating objects: 5, done.
From https://github.com/username/repo-name
   9d47b90..664a4af  main       -> origin/main
```

**Step 3:**
```bash
git rebase origin/main
```
Output:
```text
Successfully rebased and updated refs/heads/main.
```

**Step 4:** *(Only if conflicts occur)*
```bash
git rebase --continue
```
Output:
```text
Applying: your commit message
```

**Step 5:**
```bash
cat pgm1.txt
```
Output:
```text
new update
latest update
```

**Step 6:**
```bash
git log --oneline --graph --all
```
Output:
```text
* 027efa4 (HEAD -> main) added hello message
* 664a4af (origin/main, origin/HEAD) Update pgm1.txt
* 9d47b90 Update pgm1.txt
```

**Step 7:** *(Optional — update remote)*
```bash
git push origin main
```
Output:
```text
To https://github.com/username/repo-name.git
   664a4af..027efa4  main -> main
```

---

## Experiment 6: Merge `feature-branch` into `master` with Custom Commit Message

**Step 1:**
```bash
cd ~/Shiru
```
Output:
*(Prompt is `~/Shiru$`)*

**Step 2:**
```bash
echo "College Management System" > README.md
```
Output:
*(No output — `README.md` created)*

**Step 3:**
```bash
git add README.md
```
Output:
*(No output — `README.md` staged)*

**Step 4:**
```bash
git commit -m "Initial project commit"
```
Output:
```text
[master 3a86217] Initial project commit
 1 file changed, 1 insertion(+)
 create mode 100644 README.md
```

**Step 5:**
```bash
git remote add origin https://github.com/username/college-website-project.git
```
Output:
*(No output — remote `origin` added)*

**Step 6:**
```bash
git remote -v
```
Output:
```text
origin  https://github.com/username/college-website-project.git (fetch)
origin  https://github.com/username/college-website-project.git (push)
```

**Step 7:**
```bash
git push -u origin master
```
Output:
```text
To https://github.com/username/college-website-project.git
 * [new branch]      master -> master
branch 'master' set up to track 'origin/master'.
```

**Step 8:**
```bash
git switch -c feature-branch
```
Output:
```text
Switched to a new branch 'feature-branch'
```

**Step 9:**
```bash
echo "Login Module developed by Student 1" > login.txt
```
Output:
*(No output — `login.txt` updated)*

**Step 10:**
```bash
git add login.txt
```
Output:
*(No output — `login.txt` staged)*

**Step 11:**
```bash
git commit -m "Added login module"
```
Output:
```text
[feature-branch e9f422a] Added login module
 1 file changed, 1 insertion(+)
```

**Step 12:**
```bash
git push -u origin feature-branch
```
Output:
```text
To https://github.com/username/college-website-project.git
 * [new branch]      feature-branch -> feature-branch
branch 'feature-branch' set up to track 'origin/feature-branch'.
```

**Step 13:**
```bash
git switch master
```
Output:
```text
Switched to branch 'master'
```

**Step 14:**
```bash
git fetch origin
```
Output:
*(Downloads remote updates silently if already up to date)*

**Step 15:**
```bash
git merge --no-ff feature-branch -m "Merged feature-branch into master"
```
Output:
```text
Merge made by the 'ort' strategy.
 login.txt | 1 +
 1 file changed, 1 insertion(+)
```

**Step 16:**
```bash
git push origin master
```
Output:
```text
To https://github.com/username/college-website-project.git
   3a86217..b1c2d3e  master -> master
```

**Step 17:**
```bash
git log --oneline --graph --all
```
Output:
```text
*   b1c2d3e (HEAD -> master, origin/master) Merged feature-branch into master
|\
| * e9f422a (origin/feature-branch, feature-branch) Added login module
|/
* 3a86217 Initial project commit
```

---

## Experiment 7: Create a Lightweight Git Tag (`v1.0`)

**Step 1:**
```bash
cd ~/Shiru
```
Output:
*(Prompt is `~/Shiru$`)*

**Step 2:**
```bash
echo "Student Management System" > project.txt
```
Output:
*(No output)*

**Step 3:**
```bash
echo "Feature: Add student" >> project.txt
```
Output:
*(No output)*

**Step 4:**
```bash
echo "Feature: Display student" >> project.txt
```
Output:
*(No output)*

**Step 5:**
```bash
git add project.txt
```
Output:
*(No output)*

**Step 6:**
```bash
git commit -m "Complete version 1.0"
```
Output:
```text
[master 23ed309] Complete version 1.0
 1 file changed, 3 insertions(+)
 create mode 100644 project.txt
```

**Step 7:**
```bash
git tag v1.0
```
Output:
*(No output — lightweight tag `v1.0` created)*

**Step 8:**
```bash
git tag
```
Output:
```text
v1.0
```

**Step 9:**
```bash
git show v1.0
```
Output:
```text
commit 23ed3097c5fc6170d3ea8df5347521aa335b04fb (HEAD -> master, tag: v1.0)
Author: Shrirang Nemagoudar <nemagoudarshrirang@gmail.com>

    Complete version 1.0

diff --git a/project.txt b/project.txt
new file mode 100644
+Student Management System
+Feature: Add student
+Feature: Display student
```

**Step 10:**
```bash
echo "Feature: Student Login" >> project.txt
```
Output:
*(No output)*

**Step 11:**
```bash
git add project.txt
```
Output:
*(No output)*

**Step 12:**
```bash
git commit -m "Add student login feature"
```
Output:
```text
[master c2da1c3] Add student login feature
 1 file changed, 1 insertion(+)
```

**Step 13:**
```bash
git log --oneline
```
Output:
```text
c2da1c3 (HEAD -> master) Add student login feature
23ed309 (tag: v1.0) Complete version 1.0
```

---

## Experiment 8: Cherry-Pick a Range of Commits from `source-branch`

**Step 1:**
```bash
cd ~/Shiru
```
Output:
*(Prompt is `~/Shiru$`)*

**Step 2:**
```bash
echo "Student Management System" > cherry.txt
```
Output:
*(No output)*

**Step 3:**
```bash
git add cherry.txt
```
Output:
*(No output)*

**Step 4:**
```bash
git commit -m "Initial project setup"
```
Output:
```text
[master 00a1b2c] Initial project setup
 1 file changed, 1 insertion(+)
 create mode 100644 cherry.txt
```

**Step 5:**
```bash
git switch -c source-branch
```
Output:
```text
Switched to a new branch 'source-branch'
```

**Step 6:**
```bash
echo "Student Registration" >> cherry.txt && git add cherry.txt && git commit -m "Add student registration"
```
Output:
```text
[source-branch a1a1a1a] Add student registration
 1 file changed, 1 insertion(+)
```

**Step 7:**
```bash
echo "Student Login" >> cherry.txt && git add cherry.txt && git commit -m "Add student login"
```
Output:
```text
[source-branch b2b2b2b] Add student login
 1 file changed, 1 insertion(+)
```

**Step 8:**
```bash
echo "Student Search" >> cherry.txt && git add cherry.txt && git commit -m "Add student search"
```
Output:
```text
[source-branch c3c3c3c] Add student search
 1 file changed, 1 insertion(+)
```

**Step 9:**
```bash
git log --oneline source-branch
```
Output:
```text
c3c3c3c (source-branch) Add student search
b2b2b2b Add student login
a1a1a1a Add student registration
```

**Step 10:**
```bash
git switch master
```
Output:
```text
Switched to branch 'master'
```

**Step 11:**
```bash
git cherry-pick b2b2b2b^..c3c3c3c
```
Output:
```text
[master d4d4d4d] Add student login
 1 file changed, 1 insertion(+)
[master e5e5e5e] Add student search
 1 file changed, 1 insertion(+)
```

**Step 12:**
```bash
cat cherry.txt
```
Output:
```text
Student Management System
Student Login
Student Search
```

**Step 13:**
```bash
git log --oneline
```
Output:
```text
e5e5e5e (HEAD -> master) Add student search
d4d4d4d Add student login
```

---

## Experiment 9: View Details of a Specific Commit

**Step 1:**
```bash
cd ~/Shiru
```
Output:
*(Prompt is `~/Shiru$`)*

**Step 2:**
```bash
git log --oneline
```
Output:
```text
c3d4e5f Add student login
b2c3d4e Add student registration
a1b2c3d Create student management project
```

**Step 3:**
```bash
git show b2c3d4e
```
Output:
```text
commit b2c3d4e...
Author: Shrirang Nemagoudar <nemagoudarshrirang@gmail.com>
Date:   Mon Dec 28 12:00:00 2026 +0530

    Add student registration

diff --git a/project.txt b/project.txt
+Add student registration feature
```

**Step 4:**
```bash
git log -1 --format=fuller b2c3d4e
```
Output:
```text
commit b2c3d4e...
Author:     Shrirang Nemagoudar <nemagoudarshrirang@gmail.com>
AuthorDate: Mon Dec 28 12:00:00 2026 +0530
Commit:     Shrirang Nemagoudar <nemagoudarshrirang@gmail.com>
CommitDate: Mon Dec 28 12:00:00 2026 +0530

    Add student registration
```

---

## Experiment 10: Filter Commits by Author and Date Range

**Step 1:**
```bash
cd ~/Shiru
```
Output:
*(Prompt is `~/Shiru$`)*

**Step 2:**
```bash
git config user.name "JohnDoe"
```
Output:
*(No output — local author name set)*

**Step 3:**
```bash
git config user.email "john@example.com"
```
Output:
*(No output — local author email set)*

**Step 4:**
```bash
echo "Add attendance module" >> author.txt && git add author.txt
```
Output:
*(No output)*

**Step 5:**
```bash
GIT_AUTHOR_DATE="2025-01-10T10:00:00" GIT_COMMITTER_DATE="2025-01-10T10:00:00" git commit -m "Add attendance module"
```
Output:
```text
[master f1e2d3c] Add attendance module
 1 file changed, 1 insertion(+)
 create mode 100644 author.txt
```

**Step 6:**
```bash
git config user.name "Smith"
```
Output:
*(No output)*

**Step 7:**
```bash
git config user.email "smith@example.com"
```
Output:
*(No output)*

**Step 8:**
```bash
echo "Add marks module" >> author.txt && git add author.txt
```
Output:
*(No output)*

**Step 9:**
```bash
GIT_AUTHOR_DATE="2025-02-15T10:00:00" GIT_COMMITTER_DATE="2025-02-15T10:00:00" git commit -m "Add marks module"
```
Output:
```text
[master g4h5i6j] Add marks module
 1 file changed, 1 insertion(+)
```

**Step 10:**
```bash
git log --author="JohnDoe"
```
Output:
```text
commit f1e2d3c...
Author: JohnDoe <john@example.com>
Date:   Fri Jan 10 10:00:00 2025 +0530

    Add attendance module
```

**Step 11:**
```bash
git log --author="JohnDoe" --since="2025-01-01" --until="2025-12-31"
```
Output:
```text
commit f1e2d3c...
Author: JohnDoe <john@example.com>
Date:   Fri Jan 10 10:00:00 2025 +0530

    Add attendance module
```

**Step 12:**
```bash
git log --author="JohnDoe" --since="2025-01-01" --before="2026-01-01" --oneline
```
Output:
```text
f1e2d3c Add attendance module
```

---

## Experiment 11: Display the Last Five Commits

**Step 1:**
```bash
cd ~/Shiru
```
Output:
*(Prompt is `~/Shiru$`)*

**Step 2:**
```bash
git log -5
```
Output:
```text
commit e5f6g7h...
    Add logout feature
commit d4e5f6g...
    Add search feature
commit c3d4e5f...
    Add registration feature
commit b2c3d4e...
    Add login feature
commit a1b2c3d...
    Initial project setup
```

**Step 3:**
```bash
git log -n 5
```
Output:
*(Same 5 most recent commits displayed)*

**Step 4:**
```bash
git log -5 --oneline
```
Output:
```text
e5f6g7h Add logout feature
d4e5f6g Add search feature
c3d4e5f Add registration feature
b2c3d4e Add login feature
a1b2c3d Initial project setup
```

---

## Experiment 12: Undo Changes Introduced by a Specific Commit (`abc123`)

**Step 1:**
```bash
cd ~/Shiru
```
Output:
*(Prompt is `~/Shiru$`)*

**Step 2:**
```bash
echo "Student Management System" > revert.txt && git add revert.txt && git commit -m "Initial project setup"
```
Output:
```text
[master a1b2c3d] Initial project setup
 1 file changed, 1 insertion(+)
 create mode 100644 revert.txt
```

**Step 3:**
```bash
echo "Student Login Feature" >> revert.txt && git add revert.txt && git commit -m "Add student login"
```
Output:
```text
[master b2c3d4e] Add student login
 1 file changed, 1 insertion(+)
```

**Step 4:**
```bash
echo "Student Registration Feature" >> revert.txt && git add revert.txt && git commit -m "Add student registration"
```
Output:
```text
[master c3d4e5f] Add student registration
 1 file changed, 1 insertion(+)
```

**Step 5:**
```bash
git log --oneline
```
Output:
```text
c3d4e5f Add student registration
b2c3d4e Add student login
a1b2c3d Initial project setup
```

**Step 6:**
```bash
git revert b2c3d4e
```
Output:
*(Opens text editor to confirm the revert commit message, then saves the new revert commit)*

**Step 7:** *(Alternative: skips opening the editor)*
```bash
git revert --no-edit b2c3d4e
```
Output:
```text
[master d4e5f6g] Revert "Add student login"
 1 file changed, 1 deletion(-)
```

**Step 8:**
```bash
cat revert.txt
```
Output:
```text
Student Management System
Student Registration Feature
```

**Step 9:**
```bash
git log --oneline
```
Output:
```text
d4e5f6g Revert "Add student login"
c3d4e5f Add student registration
b2c3d4e Add student login
a1b2c3d Initial project setup
```

**Step 10:** *(Only if a conflict occurs while reverting)*
```bash
git add revert.txt && git revert --continue
```
Output:
```text
[master xxxxxxx] Revert "Original commit message"
```

**Step 11:** *(Only to cancel an in-progress revert)*
```bash
git revert --abort
```
Output:
*(Cancels the revert and restores the repository to its previous state)*
