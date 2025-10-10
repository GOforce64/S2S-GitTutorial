# Git First Year Challenge

Welcome! This is a hands-on tutorial to help you learn Git from scratch, co-authored by Zicheng and Claude. 

If you're using VSCode, you can turn on Preview mode (top-right area, book with a magnifying glass icon) to read the rendered edition of this file. (Trust me, it's much better)

## Table of Contents
- [What Problem Does Git Solve?](#what-problem-does-git-solve)
- [How Git Works: A Simple Mental Model](#how-git-works-a-simple-mental-model)
- [Exercises](#exercises)
  - [Install Git](#install-git)
  - [Exercise 1: Add and Commit](#exercise-1-add-and-commit)
  - [Exercise 2: Checkout and Reset](#exercise-2-checkout-and-reset)
  - [Exercise 3: Branch and Merge](#exercise-3-branch-and-merge)
  - [Extra: GitHub Pull Requests](#extra-github-pull-requests)
- [More Learning Resources](#more-learning-resources)

---

## What Problem Does Git Solve?

### The Problem

Imagine you're writing a paper for class. You make changes every day. One day you realize: "Oh no! The version from 3 days ago was better!" But you already deleted that old version.

Or imagine working on a group project. Everyone is editing the same document. Person A's changes accidentally delete Person B's work. Chaos!

### Solution Without Git

Some people solve this by saving multiple copies:
```
my_paper.doc
my_paper_v2.doc
my_paper_v3_final.doc
my_paper_v3_final_ACTUALLY_FINAL.doc
my_paper_v3_final_ACTUALLY_FINAL_for_real_this_time.doc
```

For group work, people might:
- Email files back and forth
- Use "track changes" in Word
- Take turns editing (only one person can work at a time!)

**Problems with these solutions:**
- Too many files! Which one is actually the latest?
- Hard to see what changed between versions
- Easy to lose work or overwrite someone else's changes
- Wastes a lot of time and space

### Analogy: Git is Like a Video Game Save System

Think about playing a video game:
- You can **save your progress** at any point (this is like a "commit" in Git)
- You can **load an old save** if you make a mistake (this is like "checkout" or "reset")
- You can create **multiple save files** to try different strategies (this is like "branches")
- You can **combine progress** from different saves (this is like "merge")

### Solution With Git

Git automatically:
- **Saves snapshots** of your work whenever you want (called "commits")
- **Remembers all old versions** - you can go back to any point in history
- **Shows you exactly what changed** between any two versions
- **Lets multiple people work together** without overwriting each other's work
- **Takes up very little space** (it's smart about how it stores things!)

Git is like having a time machine for your files!

---

## How Git Works: A Simple Mental Model

Think of Git as having **three special places** where your files can be:

| Place | What It Is | Analogy |
|-------|-----------|---------|
| **Working Directory** | The files you see and edit on your computer | Your desk where you're working on papers |
| **Staging Area** | Files you've marked as "ready to save" | A box where you put papers you want to file away |
| **Repository** | Permanent saved snapshots of your files | A filing cabinet with all your saved versions |

**The workflow:**
1. You edit files in your **Working Directory** (like writing on paper at your desk)
2. You add files to the **Staging Area** when they're ready (like putting papers in a "to file" box)
3. You commit to save everything in the **Repository** (like filing papers in the cabinet permanently)

```
Working Directory  →  Staging Area  →  Repository
   (your desk)         (to-file box)     (filing cabinet)
```

Why have a Staging Area? Because sometimes you change 10 files, but only want to save 3 of them together. The Staging Area lets you choose exactly what to save!

---

## Exercises

### Install Git

First, you need to install Git on your computer.

**For macOS:**
1. Open Terminal (press `Cmd + Space`, type "Terminal", press Enter)
2. Type this command and press Enter:
   ```bash
   git --version
   ```
3. If Git is not installed, macOS will prompt you to install it. Follow the instructions!

**For Windows:**
1. Download Git from: https://git-scm.com/download/win
2. Run the installer
3. Use all default settings (just keep clicking "Next")
4. Open "Git Bash" from the Start menu

**For Linux (Ubuntu/Debian):**
```bash
sudo apt-get update
sudo apt-get install git
```

**Verify Installation:**
```bash
git --version
```
You should see something like `git version 2.39.0`

---

### Exercise 1: Add and Commit

**Goal:** Learn to save your work (create a commit)

**What you'll learn:**
- How to see what files changed (`git status`)
- How to choose what to save (`git add`)
- How to save a snapshot (`git commit`)
- How to see your save history (`git log`)

**Steps:**

1. **Open a terminal and go to this project folder**
   ```bash
   cd path/to/Git-First-Year-Challenge
   ```

2. **See what files have changed**
   ```bash
   git status
   ```
   You'll see a list of files that are "untracked" or "modified"

3. **Open the file `exercises/exercise_1_add_commit.txt` and add your name to it**
   - Use any text editor (Notepad, TextEdit, VS Code, etc.)
   - Save the file

4. **Tell Git you want to save this file (add it to the Staging Area)**
   ```bash
   git add exercises/exercise_1_add_commit.txt
   ```

   💡 **Tip:** You can add multiple files at once:
   ```bash
   git add file1.txt file2.txt
   ```

   Or add all changed files:
   ```bash
   git add .
   ```

5. **Check the status again**
   ```bash
   git status
   ```
   Now the file should be listed under "Changes to be committed" (it's in the Staging Area!)

6. **Save a snapshot (make a commit)**
   ```bash
   git commit -m "Add my name to exercise 1"
   ```

   The `-m` means "message". The message should describe what you changed.

   ✅ **Good commit messages:**
   - "Add my name to exercise 1"
   - "Fix typo in README"
   - "Complete exercise 2"

   ❌ **Bad commit messages:**
   - "asdf"
   - "changes"
   - "stuff"

7. **See your save history**
   ```bash
   git log --oneline
   ```
   You'll see a list of all commits (saves). Each has:
   - A unique ID (like `a3f5d21`)
   - Your commit message

**Verify you succeeded:**
- Run `git log --oneline` and you should see your new commit message!
- Run `git status` and it should say "nothing to commit, working tree clean"

**🎉 Congratulations!** You just made your first commit! You've created a snapshot that you can always come back to.

---

### Exercise 2: Checkout and Reset

**Goal:** Learn to travel through time (go back to old versions)

**What you'll learn:**
- How to look at old versions (`git checkout`)
- How to undo changes (`git reset`)
- How to see what changed (`git diff`)

**Scenario:** Sometimes you make changes and think "actually, I don't want these changes." Git can help!

**Steps:**

1. **Make a change to the exercise 2 file**
   - Open `exercises/exercise_2_checkout_reset.txt`
   - Add some text
   - Save it

2. **See what changed**
   ```bash
   git diff
   ```
   This shows you exactly what's different! Lines you added are green with `+`, lines you deleted are red with `-`

3. **Undo your changes (throw away everything you just typed)**
   ```bash
   git checkout -- exercises/exercise_2_checkout_reset.txt
   ```
   Now open the file again - your changes are gone! Git brought back the last committed version.

4. **Make another change and add it to the Staging Area**
   ```bash
   # Edit the file again
   git add exercises/exercise_2_checkout_reset.txt
   git status
   ```
   The file is now "staged" (ready to commit)

5. **Unstage the file (remove it from the Staging Area, but keep your changes)**
   ```bash
   git reset exercises/exercise_2_checkout_reset.txt
   git status
   ```
   Now the file is back to "modified" but not "staged"

6. **Time travel: Look at an old commit**
   ```bash
   git log --oneline
   ```
   Pick a commit ID (like `a3f5d21`) and:
   ```bash
   git checkout a3f5d21
   ```

   Look at your files - they're now how they were at that save point!

   ⚠️ **You're in "detached HEAD" state** - you're just looking around, not making changes.

7. **Come back to the present**
   ```bash
   git checkout main
   ```
   (or `git checkout master` if your main branch is called `master`)

**Common Reset Options:**

```bash
# Undo the last commit, but keep your changes in the Staging Area
git reset --soft HEAD~1

# Undo the last commit, keep your changes in Working Directory (not staged)
git reset --mixed HEAD~1
# (--mixed is the default, so "git reset HEAD~1" does the same thing)

# Undo the last commit and DELETE all changes (be careful!)
git reset --hard HEAD~1
```

💡 **What does `HEAD~1` mean?**
- `HEAD` = where you are now
- `~1` = go back 1 commit
- `~2` = go back 2 commits
- etc.

**Verify you succeeded:**
- You successfully went back to an old commit and returned to the present
- You understand the difference between `checkout` (time travel) and `reset` (undo commits)

---

### Exercise 3: Branch and Merge

**Goal:** Learn to work on multiple versions at the same time

**What you'll learn:**
- How to create a new branch (`git switch -c`)
- How to switch between branches (`git switch`)
- How to combine branches (`git merge`)

**Analogy:** Branches are like alternate timelines. You can try something new without affecting your main work. If you like it, you merge it back!

**Scenario:** You want to try adding a new feature, but you don't want to mess up your working code.

**Steps:**

1. **See what branch you're on**
   ```bash
   git branch
   ```
   You'll see a list of branches. The one with a `*` is your current branch (probably `main`)

2. **Create a new branch and switch to it**
   ```bash
   git switch -c my-experiment
   ```

   This creates a new branch called `my-experiment` and moves you to it.

   💡 **The old way to do this was:** `git checkout -b my-experiment`
   💡 **The new, clearer way is:** `git switch -c my-experiment`

3. **Make changes in this branch**
   - Open `exercises/exercise_3_branch_merge.txt`
   - Add text like "I'm working in the my-experiment branch!"
   - Save it

4. **Commit your changes**
   ```bash
   git add exercises/exercise_3_branch_merge.txt
   git commit -m "Add experiment text"
   ```

5. **Switch back to the main branch**
   ```bash
   git switch main
   ```

   Now open `exercises/exercise_3_branch_merge.txt` - your changes are gone! Because they only exist in the `my-experiment` branch.

6. **See all your branches**
   ```bash
   git branch
   ```

7. **Merge your experiment into main**
   ```bash
   git merge my-experiment
   ```

   Git will combine the changes from `my-experiment` into `main`!

   Now open `exercises/exercise_3_branch_merge.txt` - your changes are back!

8. **Delete the experiment branch (optional)**
   ```bash
   git branch -d my-experiment
   ```
   Since you merged it, you don't need it anymore.

**Common Branch Commands:**

```bash
# Create a new branch
git switch -c new-branch-name

# Switch to an existing branch
git switch branch-name

# See all branches
git branch

# Delete a branch
git branch -d branch-name

# Merge another branch into your current branch
git merge other-branch-name
```

**What if there's a merge conflict?**

Sometimes Git can't automatically merge because both branches changed the same line. You'll see:

```
Auto-merging exercises/exercise_3_branch_merge.txt
CONFLICT (content): Merge conflict in exercises/exercise_3_branch_merge.txt
```

Don't panic! Open the file and you'll see:

```
Normal text here
<<<<<<< HEAD
Your changes in the current branch
=======
Changes from the other branch
>>>>>>> my-experiment
More normal text
```

**To fix it:**
1. Edit the file to keep what you want (delete the `<<<<<<<`, `=======`, `>>>>>>>` lines)
2. `git add` the file
3. `git commit` to finish the merge

**Verify you succeeded:**
- You created a branch, made changes, switched back and forth
- You merged your branch into main
- You understand that branches let you work on multiple things at once

---

### Extra: GitHub Pull Requests

**Goal:** Learn how to collaborate with others on GitHub

**What is a Pull Request (PR)?**

A Pull Request is a way to say: "Hey, I made some changes to the code. Can you review them and add them to the main project?"

**Why use Pull Requests?**
- Let others review your code before merging
- Discuss changes and suggest improvements
- Keep a history of why changes were made
- Prevent bugs from getting into the main code

**The Pull Request Workflow:**

1. **Fork the repository** (on GitHub)
   - Click the "Fork" button to make your own copy

2. **Clone your fork to your computer**
   ```bash
   git clone https://github.com/YOUR-USERNAME/Git-First-Year-Challenge.git
   cd Git-First-Year-Challenge
   ```

3. **Create a new branch for your changes**
   ```bash
   git switch -c fix-typo
   ```

4. **Make your changes and commit them**
   ```bash
   git add .
   git commit -m "Fix typo in README"
   ```

5. **Push your branch to GitHub**
   ```bash
   git push origin fix-typo
   ```

6. **Create a Pull Request on GitHub**
   - Go to your fork on GitHub
   - Click "Compare & pull request"
   - Write a description of your changes
   - Click "Create pull request"

7. **Wait for review**
   - The project owner will review your PR
   - They might ask you to make changes
   - Once approved, they'll merge it!

**You've now contributed to an (very simple) open source project!**

---

## More Learning Resources

### Interactive Visual Learning

**Learn Git Branching** - An amazing interactive game that visualizes Git:
- 🔗 https://learngitbranching.js.org/
- Learn by doing in a fun, visual way
- See exactly what each Git command does
- Highly recommended for visual learners!

### Build Your Own Git (Advanced)

Want to really understand how Git works under the hood?

**Gitlet** - A project where you build your own simplified version of Git:
- Understand how Git stores data
- Learn how commits, branches, and merges actually work

---

## Questions?

If you get stuck:
1. Read the error message carefully (Git usually tells you what's wrong)
2. Try `git status` to see what state you're in
3. Search online: "git [your problem]" - millions of people have had the same issue!
4. Send me an email (liangzi@tcd.ie)
5. Open an issue in the Github issue area

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
