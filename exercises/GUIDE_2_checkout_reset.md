# Exercise 2: Checkout and Reset

**Goal:** Learn to travel through time (go back to old versions)

**What you'll learn:**
- How to see what changed (`git diff`)
- How to undo changes in your working directory (`git checkout`)
- How to unstage files (`git reset`)
- How to look at old commits (`git checkout`)
- Different types of reset (`--soft`, `--mixed`, `--hard`)

---

## Steps

### 1. Make a change to the exercise file

Open `exercises/exercise_2_checkout_reset.txt`, add some text, and save it.

### 2. See what changed

```bash
git diff
```

This shows exactly what's different:
- Green lines with `+` = added
- Red lines with `-` = deleted

### 3. Undo your changes (discard everything you just typed)

```bash
git checkout -- exercises/exercise_2_checkout_reset.txt
```

Now open the file again - your changes are gone! Git brought back the last committed version.

💡 **Modern alternative:** `git restore exercises/exercise_2_checkout_reset.txt`

### 4. Make another change and stage it

```bash
# Edit the file again (add some text)
git add exercises/exercise_2_checkout_reset.txt
git status
```

The file is now "staged" (ready to commit).

### 5. Unstage the file (but keep your changes)

```bash
git reset exercises/exercise_2_checkout_reset.txt
git status
```

Now the file is back to "modified" but not "staged". Your changes are still there!

💡 **Modern alternative:** `git restore --staged exercises/exercise_2_checkout_reset.txt`

### 6. Time travel: Look at an old commit

```bash
git log --oneline
```

Pick a commit ID (the first 7 characters, like `a3f5d21`) and:

```bash
git checkout a3f5d21
```

Look at your files - they're now how they were at that save point!

⚠️ **You're in "detached HEAD" state** - you're just looking around, not making changes.

### 7. Come back to the present

```bash
git switch main
```

Or if your main branch is called `master`:
```bash
git switch master
```

---

## Understanding Reset Options

```bash
# Undo the last commit, keep changes in Staging Area
git reset --soft HEAD~1

# Undo the last commit, keep changes in Working Directory (unstaged)
git reset --mixed HEAD~1
# (--mixed is the default)

# Undo the last commit and DELETE all changes (⚠️ be careful!)
git reset --hard HEAD~1
```

💡 **What does `HEAD~1` mean?**
- `HEAD` = where you are now
- `~1` = go back 1 commit
- `~2` = go back 2 commits

---

## Visual Summary

```
Scenario: You made a commit but want to undo it

git reset --soft HEAD~1
Working Directory: [your changes] ✓
Staging Area:      [your changes] ✓
Repository:        [commit undone]

git reset --mixed HEAD~1  (default)
Working Directory: [your changes] ✓
Staging Area:      [empty]
Repository:        [commit undone]

git reset --hard HEAD~1
Working Directory: [empty - changes deleted!]
Staging Area:      [empty]
Repository:        [commit undone]
```

---

## Verify You Succeeded

- ✓ You successfully went back to an old commit and returned to the present
- ✓ You understand the difference between `checkout` (time travel/discard) and `reset` (undo commits)
- ✓ You know when to use `--soft`, `--mixed`, and `--hard`

---

## 🎉 Congratulations!

You now know how to undo mistakes in Git - one of its most powerful features!

**Key Takeaways:**
- `git diff` - See what changed
- `git checkout -- <file>` or `git restore <file>` - Discard changes
- `git reset <file>` or `git restore --staged <file>` - Unstage files
- `git checkout <commit>` - Time travel to old commits
- `git reset --soft/mixed/hard HEAD~1` - Undo commits with different levels

---

[← Previous: Exercise 1](GUIDE_1_add_commit.md) | [Back to Main README](../README.md) | [Next: Exercise 3 →](GUIDE_3_branch_merge.md)
