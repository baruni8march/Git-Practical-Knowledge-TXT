# Git Practical Notes for Hackathon Team Work

## Basic Meaning

Git = saves code history
GitHub = online code storage
Commit = saved version/checkpoint
Push = upload code to GitHub
Pull = download latest code from GitHub
Branch = separate safe working line
Merge = combine branch code into main
Conflict = two people edited same place, Git asks to fix manually

---

## Daily Team Workflow

### 1. Start from latest main

```bash
git checkout main
git pull
```

### 2. Create your own branch

```bash
git checkout -b feature-ai-model
```

Example branch names:

```txt
feature-frontend
feature-backend
feature-ai-model
feature-database
```

### 3. Work and save code

```bash
git status
git add .
git commit -m "Add AI model API"
```

### 4. Push your branch

```bash
git push origin feature-ai-model
```

### 5. Team merge process

On GitHub:

```txt
Compare & pull request
↓
Team checks code
↓
Merge pull request
```

### 6. After someone merges into main

Everyone should run:

```bash
git checkout main
git pull
```

---

## Go Back to Previous Code

### See commit history

```bash
git log --oneline
```

### View old version temporarily

```bash
git checkout abc1234
```

### Return to latest main

```bash
git checkout main
```

### Restore one file from old commit

```bash
git checkout abc1234 -- README.md
```

Then save that restored file:

```bash
git add README.md
git commit -m "Restore README from old version"
```

### Safe undo for team

```bash
git revert abc1234
```

Meaning: creates a new commit that cancels the old commit. Safe for team work.

---

## Branch Commands

### See branches

```bash
git branch
```

### Create new branch

```bash
git checkout -b feature-name
```

### Go to existing branch

```bash
git checkout branch-name
```

### Go to main

```bash
git checkout main
```

---

## Conflict Basic Idea

Conflict happens when two people edit the same file/line differently.

Git may show:

```txt
<<<<<<< HEAD
your code
=======
teammate code
>>>>>>> branch-name
```

Fix the file manually, then run:

```bash
git add .
git commit -m "Resolve merge conflict"
```

---

## Golden Rule for Hackathon

Do not work directly on main.

Use this flow:

```txt
main → create feature branch → work → commit → push branch → pull request → merge
```
