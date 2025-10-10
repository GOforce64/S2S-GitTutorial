# Exercise 3: Branch and Merge

**Goal:** Learn to work on multiple versions at the same time

**What you'll learn:**
- How to create a new branch (`git switch -c`)
- How to switch between branches (`git switch`)
- How to combine branches (`git merge`)
- How to handle merge conflicts

**Analogy:** Branches are like alternate timelines. You can try something new without affecting your main work. If you like it, you merge it back!

---

## Steps

### 1. See what branch you're on

```bash
git branch
```

You'll see a list of branches. The one with a `*` is your current branch (probably `main`).

### 2. Create a new branch and switch to it

```bash
git switch -c my-experiment
```

This creates a new branch called `my-experiment` and moves you to it.

💡 **Old way:** `git checkout -b my-experiment`
💡 **New way:** `git switch -c my-experiment` (clearer!)

### 3. Make changes in this branch

- Open `exercises/exercise_3_branch_merge.txt`
- Add text like "I'm working in the my-experiment branch!"
- Save it

### 4. Commit your changes

```bash
git add exercises/exercise_3_branch_merge.txt
git commit -m "Add experiment text"
```

### 5. Switch back to the main branch

```bash
git switch main
```

Now open `exercises/exercise_3_branch_merge.txt` - your changes are gone! Because they only exist in the `my-experiment` branch.

### 6. View all your branches

```bash
git branch
```

The `*` shows which branch you're currently on.

### 7. Merge your experiment into main

```bash
git merge my-experiment
```

Git will combine the changes from `my-experiment` into `main`!

Now open `exercises/exercise_3_branch_merge.txt` - your changes are back!

### 8. Delete the experiment branch (optional)

```bash
git branch -d my-experiment
```

Since you merged it, you don't need it anymore.

---

## Common Branch Commands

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

---

## Handling Merge Conflicts

Sometimes Git can't automatically merge because both branches changed the same line. You'll see:

```
Auto-merging exercises/exercise_3_branch_merge.txt
CONFLICT (content): Merge conflict in exercises/exercise_3_branch_merge.txt
```

**Don't panic!** Open the file and you'll see:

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

1. **Edit the file** to keep what you want
2. **Delete the conflict markers** (`<<<<<<<`, `=======`, `>>>>>>>`)
3. **Stage the file:**
   ```bash
   git add exercises/exercise_3_branch_merge.txt
   ```
4. **Finish the merge:**
   ```bash
   git commit -m "Merge my-experiment into main"
   ```

---

## Why Use Branches?

**Scenario 1: Experiment safely**
- Create a branch to try a new feature
- If it works, merge it
- If it doesn't, just delete the branch!

**Scenario 2: Work on multiple features**
- Branch `feature-login` for login system
- Branch `feature-ui` for UI updates
- Work on them separately, merge when ready

**Scenario 3: Collaboration**
- Each team member works on their own branch
- Merge when features are complete
- No one overwrites anyone else's work!

---

## Visual Example

```
main:     A---B---C---D---E
                   \       /
my-experiment:      F---G
```

- Commits A, B, C are on `main`
- Created branch at C
- Added commits F, G on `my-experiment`
- Merged back into `main` at E
- Commit D was added to `main` while you were working on the branch

---

## Verify You Succeeded

- ✓ You created a branch, made changes, and switched back and forth
- ✓ You merged your branch into main
- ✓ You understand that branches let you work on multiple things at once
- ✓ You know how to resolve merge conflicts

---

## 🎉 Congratulations!

You now know the core Git workflow used by professional developers!

**Key Takeaways:**
- `git switch -c <name>` - Create and switch to a new branch
- `git switch <name>` - Switch to an existing branch
- `git branch` - List all branches
- `git merge <branch>` - Merge another branch into current branch
- `git branch -d <name>` - Delete a branch

**You now know the 20% of Git commands that you'll use for 80% of your career!**

---

[← Previous: Exercise 2](GUIDE_2_checkout_reset.md) | [Back to Main README](../README.md) | [Next: Pull Requests →](GUIDE_4_pull_requests.md)
