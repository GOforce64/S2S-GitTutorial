# Exercise 1: Add and Commit

**Goal:** Learn to save your work (create a commit)

**What you'll learn:**
- How to see what files changed (`git status`)
- How to choose what to save (`git add`)
- How to save a snapshot (`git commit`)
- How to see your save history (`git log`)

---

## Steps

### 1. Navigate to the project folder

Open a terminal and go to this project:
```bash
cd path/to/S2S-GitTutorial
```

### 2. Check what files have changed

```bash
git status
```

You'll see a list of files that are "untracked" or "modified". This command is your best friend - use it often!

### 3. Make your first edit

Open the file `exercises/exercise_1_add_commit.txt` in any text editor (Notepad, TextEdit, VS Code, etc.) and add your name to it. Save the file.

### 4. Stage the file (add it to the Staging Area)

```bash
git add exercises/exercise_1_add_commit.txt
```

💡 **Tip:** You can add multiple files:
```bash
git add file1.txt file2.txt

# Or add all changed files:
git add .
```

### 5. Check status again

```bash
git status
```

Now the file should be listed under "Changes to be committed" - it's in the Staging Area!

### 6. Create a commit (save a snapshot)

```bash
git commit -m "Add my name to exercise 1"
```

The `-m` flag means "message". Always write clear commit messages that describe what you changed.

✅ **Good commit messages:**
- "Add my name to exercise 1"
- "Fix typo in README"
- "Complete exercise 2"

❌ **Bad commit messages:**
- "asdf"
- "changes"
- "stuff"

### 7. View your commit history

```bash
git log --oneline
```

You'll see all commits with:
- A unique ID (like `a3f5d21`)
- Your commit message

---

## Verify You Succeeded

Run these commands:
```bash
git log --oneline    # Should show your new commit
git status           # Should say "nothing to commit, working tree clean"
```

---

## 🎉 Congratulations!

You just made your first commit! You've created a snapshot that you can always come back to.

**Key Takeaways:**
- `git status` - See what's changed
- `git add <file>` - Stage files for commit
- `git commit -m "message"` - Save a snapshot
- `git log` - View commit history

---

[← Back to Main README](../README.md) | [Next: Exercise 2 →](GUIDE_2_checkout_reset.md)
