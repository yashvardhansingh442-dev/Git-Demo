# 🟩 LVL 00 · Tutorial Island: Repos, Commits & The Three Areas

```text
╔══════════════════════════════════════════════════════════════════════════════╗
║  WORLD 0: TUTORIAL     LEVEL: 00 / 10     REWARD: +100 XP     DIFFICULTY: ★  ║
║  TIME: ~90–120 MINS    PREREQUISITE: Git installed (git --version)           ║
╚══════════════════════════════════════════════════════════════════════════════╝
```

---

## 📜 Quest Map (Table of Contents)

1. [🎯 Mission Objectives](#1-mission-objectives)
2. [👾 Lore: Why Version Control?](#2-lore-why-version-control)
3. [🧠 The Mental Model](#3-the-mental-model)
4. [🕹️ Guided Lab (Main Quest)](#4-guided-lab-main-quest)
5. [📜 Scroll of Commit Rules](#5-scroll-of-commit-rules)
6. [🔍 Reading History in Depth](#6-reading-history-in-depth)
7. [💀 Common Traps](#7-common-traps)
8. [🎒 Item Shop: Cheat Sheet](#8-item-shop-cheat-sheet)
9. [⚔️ Side Quest: Homework 1](#9-side-quest-homework-1)
10. [❓ Boss Quiz: Checkpoint](#10-boss-quiz-checkpoint)
11. [🗝️ Answer Key](#11-answer-key)
12. [🏆 Level Clear Checklist](#12-level-clear-checklist)

---

## 1. Mission Objectives

By the end of this level you can:

- [ ] Explain what version control is and why Git is used
- [ ] Describe Git's three areas: working directory, staging area, repository
- [ ] Configure Git and create a repository
- [ ] Use the edit, stage, commit cycle
- [ ] Stage selectively, including individual chunks with `git add -p`
- [ ] Ignore files with `.gitignore` and stop tracking files committed by mistake
- [ ] Read project history with `git log`, `git show`, and `git diff`
- [ ] Write commit messages other people can understand

---

## 2. Lore: Why Version Control?

**Version control** is a system that records changes to files over time so you can:

| Need | How version control helps |
|---|---|
| Undo a mistake | Go back to any earlier snapshot |
| Understand history | See who changed what, when, and why |
| Work in parallel | Several people (or several ideas) without overwriting each other |
| Experiment safely | Try something risky, throw it away if it fails |
| Back up and share | Combine with a hosted remote such as GitHub |

**Without it** you get `project_final_v2_REAL_final.zip`. **With it** you get one folder and a complete, searchable history.

### Git vs other systems

- **Centralized** (older: SVN, CVS): one central server holds the history. No server, no history access.
- **Distributed** (Git, Mercurial): every clone has the **complete history**. You can commit, browse history, and branch offline.

### Git vs GitHub

| | Git | GitHub |
|---|---|---|
| What | A command-line tool | A website and service |
| Where it runs | Your computer | Hosted online |
| Job | Track history locally | Host repos, collaborate, automate |
| Needs internet? | No | Yes |

Alternatives to GitHub include GitLab and Bitbucket. They all speak Git.

---

## 3. The Mental Model

### 3.1 Snapshots, not differences

Git doesn't just store "what changed". Conceptually, each **commit** is a **snapshot** of your entire project at one moment. (Internally Git stores data efficiently and doesn't duplicate unchanged files.)

Every commit contains:

- a unique **ID** (a SHA-1 hash such as `a1b2c3d4...`; the first 7 characters usually suffice)
- the **author** and a **timestamp**
- a **message**
- a pointer to its **parent** commit (the one before it)

Chaining commits through parent pointers gives you history:

```text
A <--- B <--- C <--- D
```

Each arrow points to the parent. Everything else in Git (branches, merges, rebases) is built on this structure.

### 3.2 The three areas

```text
 Working Directory  --- git add --->  Staging Area  --- git commit --->  Repository
 (your files now)                     (next snapshot)                    (.git history)
```

| Area | What it is | Analogy |
|---|---|---|
| **Working directory** | The actual files you edit | Your desk |
| **Staging area** (index) | The changes you've selected for the next commit | A box you're packing |
| **Repository** (`.git`) | The permanent commit history | The sealed archive |

**Why a staging area?** So you can build clean, focused commits. You may edit 5 files for two unrelated reasons, then stage and commit them as two separate logical changes.

### 3.3 File states

```text
Untracked --add--> Staged --commit--> Committed (unmodified)
                                          |
                                        edit
                                          v
                                      Modified --add--> Staged
```

| State | Meaning |
|---|---|
| **Untracked** | Git has never seen this file |
| **Modified** | Tracked file changed since the last commit |
| **Staged** | Marked to go into the next commit |
| **Committed** | Safely stored in history |

### 3.4 HEAD

**HEAD** is a pointer meaning "where you are now". Usually it points at the latest commit of your current branch.

- `HEAD` is the current commit
- `HEAD~1` is its parent (one back)
- `HEAD~3` is three commits back

---

## 4. Guided Lab (Main Quest)

Work in a throwaway folder and type each command yourself. **Predict the output of `git status` before you run it.**

### Step 1: Configure Git (once per machine)

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
git config --global core.editor "code --wait"   # optional: VS Code as editor
git config --list                                # verify
```

**Config levels** (more specific wins):

| Flag | Applies to | Stored in |
|---|---|---|
| `--system` | Every user on the machine | system gitconfig |
| `--global` | Your user, all repos | `~/.gitconfig` |
| `--local` (default inside a repo) | This repo only | `.git/config` |

Tip: use the same email as your GitHub account so commits link to your profile.

### Step 2: Create a repository

```bash
mkdir git-lab && cd git-lab
git init
git status
```

`git init` creates a hidden `.git` folder. **That folder is the repository.** Deleting it deletes your history. Look at it:

```bash
ls -a        # Windows PowerShell: ls -Force
```

### Step 3: Your first commit

```bash
echo "# Git Lab" > README.md
git status            # README.md is untracked
git add README.md
git status            # staged: "Changes to be committed"
git commit -m "Add README"
git log
```

### Step 4: The edit, stage, commit cycle

```bash
echo "A repo for learning Git." >> README.md
git status            # modified
git diff              # what changed (unstaged)
git add README.md
git diff --staged     # what's queued (staged)
git commit -m "Describe the repo purpose"
```

Memorize this loop. It's 90% of daily Git:

```text
edit -> git status -> git diff -> git add -> git diff --staged -> git commit
```

### Step 5: Selective staging

```bash
echo "print('hello')" > app.py
echo "Notes to self" > notes.txt
git add app.py
git commit -m "Add hello script"
git status            # notes.txt is still untracked
```

`notes.txt` stayed out of the commit because you staged only what you chose.

**Staging chunks within a file** with `git add -p`:

```bash
# edit two different parts of one file, then:
git add -p
```

Git shows each chunk ("hunk") and asks what to do:

| Key | Action |
|---|---|
| `y` | stage this hunk |
| `n` | skip it |
| `s` | split into smaller hunks |
| `e` | manually edit the hunk |
| `q` | quit |
| `?` | help |

### Step 6: .gitignore

```bash
echo "notes.txt" > .gitignore
echo "*.log" >> .gitignore
echo "__pycache__/" >> .gitignore
git status            # notes.txt disappears from untracked
git add .gitignore
git commit -m "Add .gitignore"
```

**Pattern cheat sheet:**

| Pattern | Matches |
|---|---|
| `*.log` | any file ending in `.log` |
| `build/` | the `build` directory |
| `/secret.txt` | only `secret.txt` in the repo root |
| `!keep.log` | exception: do NOT ignore this |
| `# comment` | comment line |

**Important:** `.gitignore` only affects **untracked** files. If a file is already committed, ignoring it later won't stop tracking. Fix with:

```bash
git rm --cached filename        # stop tracking, keep the file on disk
echo "filename" >> .gitignore
git commit -m "Stop tracking filename"
```

Rule: ignore secrets and generated files **before** the first commit.

### Step 7: Move and delete files

```bash
git mv app.py main.py           # rename + stage in one step
git rm old_file.txt             # delete + stage
git commit -m "Rename app.py to main.py"
```

Git detects renames by comparing content, so moving a file doesn't lose its history.

---

## 5. Scroll of Commit Rules

A good message has:

1. A short **summary line**, about 50 characters or fewer, in the **imperative mood** ("Add", "Fix", "Remove", not "Added" or "Adds"). A handy test: it should complete the sentence *"If applied, this commit will ___."*
2. A **blank line**.
3. An optional **body** explaining **why** (the code already shows what), wrapped at about 72 characters.

```text
Fix crash when cart is empty

The checkout total divided by item count, which is zero for an empty
cart. Return 0 early instead of dividing.
```

| Bad | Good |
|---|---|
| `stuff` | `Add input validation to login form` |
| `fixed bug` | `Fix crash when cart is empty` |
| `update` | `Replace manual loop with list comprehension` |
| `wip wip wip` | `Add task deletion to CLI` |

**Atomic commits:** one logical change per commit. If your message needs the word "and", consider splitting the commit.

---

## 6. Reading History in Depth

```bash
git log                          # full format
git log --oneline                # one line per commit
git log --oneline --graph --all  # ASCII branch graph (use this one a lot)
git log -p -1                    # last commit with its diff
git log --stat                   # files changed per commit
git log -n 5                     # last 5 commits
git log --author="Your Name"
git log --since="2 weeks ago"
git log --grep="validation"      # search messages
git log -- main.py               # commits that touched a file
git log -S"def greet"            # commits that added/removed that exact text
git show HEAD                    # details of the latest commit
git show HEAD~1                  # the one before
git show a1b2c3d                 # any commit by hash
```

**Comparing:**

```bash
git diff                   # working dir vs staging (unstaged)
git diff --staged          # staging vs last commit
git diff HEAD              # working dir vs last commit (everything)
git diff HEAD~3 HEAD       # last three commits combined
git diff a1b2c3d e4f5g6h   # between any two commits
```

**Handy alias** (optional):

```bash
git config --global alias.lg "log --oneline --graph --all --decorate"
# now: git lg
```

---

## 7. Common Traps

| Mistake | Why it hurts | Fix |
|---|---|---|
| Committing secrets (`.env`, API keys) | Stays in history even after deletion | Ignore before committing; if leaked, **rotate the key** |
| Giant "everything" commits | Hard to review, hard to undo | Commit small, commit often |
| Vague messages | Future you can't tell what happened | Follow section 5 |
| Skipping `git status` | You lose track of what's staged | Run it constantly |
| `git add .` without looking | Stages junk files | Check `git status` first, or use `git add -p` |
| Deleting the `.git` folder | Destroys all history | Don't "clean up" hidden folders |
| Forgetting `.gitignore` initially | Build files and caches get tracked | Add one at project start |

---

## 8. Item Shop: Cheat Sheet

```bash
# Setup
git config --global user.name "Name"
git config --global user.email "me@example.com"

# Start
git init
git status

# The cycle
git add file          # stage a file
git add -p            # stage interactively, chunk by chunk
git commit -m "Msg"
git diff              # unstaged changes
git diff --staged     # staged changes

# History
git log --oneline --graph --all
git show HEAD
git log -- file

# Files
git mv old new
git rm file
git rm --cached file  # untrack but keep on disk
```

---

## 9. Side Quest: Homework 1

Use a **new folder** (not the lab folder). Aim for about 60 minutes.

### Task 1: Build a mini project history (required)

Create a repo called `todo-cli` with a simple Python script (or any language) that stores to-dos. Make **at least 8 commits**, each a single logical change. For example:

1. Initial README
2. Add data structure
3. Add "add task"
4. Add "list tasks"
5. Add "delete task"
6. Add `.gitignore`
7. Fix a bug
8. Update the README

Every message must follow section 5.

### Task 2: Selective staging (required)

Edit one file in **two unrelated places**. Use `git add -p` to commit them as **two separate commits**.

### Task 3: Fix a tracking mistake (required)

1. Create `secret.env` containing `API_KEY=12345` and commit it on purpose.
2. Stop tracking it **without deleting it from disk**.
3. Add it to `.gitignore` and commit.
4. Answer in writing: **Is the secret still in history? Why does that matter? What would you do in real life if this were a real key?**

### Task 4: History detective (required)

Using only `git log` options (and `git show`), produce:

1. A one-line-per-commit history
2. The diff of your third commit
3. All commits that touched your main file
4. All commits whose message contains the word "fix" (hint: `--grep`)

### Task 5: Stretch (optional)

Use `git diff HEAD~3 HEAD` to see everything that changed over the last three commits. Explain in one sentence what `HEAD~3` means. Then create the `git lg` alias from section 6.

### Submit by pasting

- Output of `git log --oneline --graph --all`
- Your answer to Task 3's question
- Anything that confused you

### Grading rubric (self-check)

| Criterion | Points |
|---|---|
| 8+ commits, each a single logical change | 3 |
| Clear imperative messages | 2 |
| `git add -p` used to split commits | 2 |
| Secret untracked correctly and explained | 2 |
| History detective commands correct | 1 |
| **Total** | **10** |

---

## 10. Boss Quiz: Checkpoint

Answer without looking back.

1. What's the difference between the working directory and the staging area?
2. Why does Git have a staging area at all?
3. You edited a file. Which command shows the changes *before* staging? Which shows them *after* staging?
4. You added `*.log` to `.gitignore`, but `debug.log` is still tracked. Why, and how do you fix it?
5. What does `HEAD~2` refer to?
6. What's the difference between Git and GitHub?
7. What makes Git "distributed"?
8. What is inside a commit?
9. Why is "Fixed stuff" a poor commit message? Rewrite it as a good one.
10. You committed an API key and then deleted the file in the next commit. Is it safe? Why or why not?

---

## 11. Answer Key

(Try the quiz first!)

1. The working directory holds your files as they are right now. The staging area holds the changes you've selected for the next commit.
2. It lets you build focused, logical commits from a messy set of edits, and review exactly what will be committed.
3. `git diff` (unstaged), then `git diff --staged` (staged).
4. `.gitignore` only affects untracked files, and the file was already tracked. Run `git rm --cached debug.log`, then commit.
5. The grandparent of the current commit: two commits back from where you are.
6. Git is the local version control tool. GitHub is a hosting and collaboration service for Git repositories.
7. Every clone contains the complete history, so most operations work offline and there's no single point of failure.
8. A snapshot of the project, author, timestamp, message, and pointer(s) to parent commit(s), identified by a hash.
9. It says nothing about what changed or why. Something like "Fix crash when cart is empty" is better.
10. No. The key remains in history. Rotate or revoke the key immediately; rewriting history is secondary.

---

## 12. Level Clear Checklist

Before moving on, you should be able to do each of these **without notes**:

- [ ] Initialize a repo and make a commit
- [ ] Explain the three areas out loud in 30 seconds
- [ ] Stage one file but not another
- [ ] Split changes inside one file into two commits
- [ ] Ignore a file, and un-track one that was already committed
- [ ] Find which commit touched a given file
- [ ] Write a message you'd be happy to read in six months

```text
[ +100 XP EARNED! ] ──▶ NEXT LEVEL: 01 - Branching Strategy
```

👉 **Next Quest:** [LVL 01 · Branching Strategy](../01-branching-strategy/README.md) | 🏠 [World Map](../README.md)
