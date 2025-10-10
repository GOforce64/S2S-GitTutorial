# Extra: GitHub Pull Requests

**Goal:** Learn how to collaborate with others on GitHub

**What is a Pull Request (PR)?**

A Pull Request is a way to say: "Hey, I made some changes to the code. Can you review them and add them to the main project?"

**Why use Pull Requests?**
- 👀 Let others review your code before merging
- 💬 Discuss changes and suggest improvements
- 📝 Keep a history of why changes were made
- 🐛 Prevent bugs from getting into the main code

---

## The Pull Request Workflow

```
Fork → Clone → Branch → Commit → Push → Pull Request
```

### 1. Fork the repository (on GitHub)

Click the "Fork" button on GitHub to make your own copy of the repository.

### 2. Clone your fork to your computer

```bash
git clone https://github.com/YOUR-USERNAME/S2S-GitTutorial.git
cd S2S-GitTutorial
```

### 3. Create a new branch for your changes

```bash
git switch -c fix-typo
```

Always work in a branch, never directly on `main`!

### 4. Make your changes and commit them

```bash
# Edit files
git add .
git commit -m "Fix typo in README"
```

### 5. Push your branch to GitHub

```bash
git push origin fix-typo
```

This uploads your branch to your forked repository on GitHub.

### 6. Create a Pull Request on GitHub

1. Go to your fork on GitHub
2. Click "Compare & pull request" (GitHub will show this automatically)
3. Write a clear description of your changes
4. Click "Create pull request"

### 7. Wait for review

- The project owner will review your PR
- They might ask you to make changes
- Once approved, they'll merge it!

---

## Pull Request Best Practices

**Good PR Title:**
- ✓ "Fix typo in Exercise 2 instructions"
- ✓ "Add example for merge conflicts"
- ✓ "Update installation guide for Windows"

**Bad PR Title:**
- ✗ "Update"
- ✗ "Changes"
- ✗ "asdf"

**Good PR Description:**
```
## What changed
Fixed a typo in Exercise 2 where "panick" should be "panic"

## Why
This was confusing for students reading the instructions

## Testing
Verified the spelling is now correct
```

---

## Making Changes After Creating a PR

If the reviewer asks you to make changes:

1. Make the changes in your local branch
2. Commit them:
   ```bash
   git add .
   git commit -m "Address review feedback"
   ```
3. Push to GitHub:
   ```bash
   git push origin fix-typo
   ```

The PR will automatically update with your new commits!

---

## Common GitHub Commands

```bash
# Clone a repository
git clone <repository-url>

# See your remote repositories
git remote -v

# Push a branch to GitHub
git push origin <branch-name>

# Pull latest changes from GitHub
git pull origin main

# Add the original repository as "upstream" (for forks)
git remote add upstream <original-repo-url>

# Sync your fork with the original repository
git fetch upstream
git merge upstream/main
```

---

## Fork vs Clone

**Clone:**
- Makes a local copy on your computer
- You can only push if you have write access
- Use for your own projects

**Fork:**
- Makes a copy under your GitHub account
- You can push to your fork anytime
- Use for contributing to others' projects

---

## Visual Workflow

```
Original Repo (ZichengLiang/S2S-GitTutorial)
    |
    | Fork (creates copy)
    ↓
Your Fork (YourName/S2S-GitTutorial)
    |
    | Clone (download to computer)
    ↓
Your Computer
    |
    | Make changes, commit, push
    ↓
Your Fork (updated)
    |
    | Create Pull Request
    ↓
Original Repo (reviewer merges if approved)
```

---

## 🎉 Congratulations!

You now understand the complete GitHub collaboration workflow used by millions of developers!

**Key Takeaways:**
- Fork creates your own copy of a repository
- Always work in branches, never directly on `main`
- Push your branch to GitHub
- Create a Pull Request to propose changes
- Respond to review feedback by pushing more commits

**You've now contributed to open source!** (Well, this tutorial at least!)

---

[← Previous: Exercise 3](GUIDE_3_branch_merge.md) | [Back to Main README](../README.md)
