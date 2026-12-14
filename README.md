<div align="center">

```text
 ██████╗ ██╗████████╗    ███╗   ███╗ █████╗ ███████╗████████╗███████╗██████╗ ██╗   ██╗
██╔════╝ ██║╚══██╔══╝    ████╗ ████║██╔══██╗██╔════╝╚══██╔══╝██╔════╝██╔══██╗╚██╗ ██╔╝
██║  ███╗██║   ██║       ██╔████╔██║███████║███████╗   ██║   █████╗  ██████╔╝ ╚████╔╝ 
██║   ██║██║   ██║       ██║╚██╔╝██║██╔══██║╚════██║   ██║   ██╔══╝  ██╔══██╗  ╚██╔╝  
╚██████╔╝██║   ██║       ██║ ╚═╝ ██║██║  ██║███████║   ██║   ███████╗██║  ██║   ██║   
 ╚═════╝ ╚═╝   ╚═╝       ╚═╝     ╚═╝╚═╝  ╚═╝╚══════╝   ╚═╝   ╚══════╝╚═╝  ╚═╝   ╚═╝   
```

### `>>> PRESS START: FROM ZERO TO TEAM WORKFLOW <<<`

![Git](https://img.shields.io/badge/GIT-WORKFLOWS-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GITHUB-TEAM_PLAY-181717?style=for-the-badge&logo=github&logoColor=white)
![Mode](https://img.shields.io/badge/MODE-BEGINNER_FRIENDLY-2EA44F?style=for-the-badge)
![Quests](https://img.shields.io/badge/LEVELS-00_TO_10-8957E5?style=for-the-badge)
![License](https://img.shields.io/badge/LICENSE-MIT-0969DA?style=for-the-badge)
![Status](https://img.shields.io/badge/SAVE_FILE-IN_PROGRESS-D29922?style=for-the-badge)

</div>

```text
╔══════════════════════════════════════════════════════════════════════════════╗
║  PLAYER 1: YOU            CLASS: GIT APPRENTICE         HP: ♥ ♥ ♥            ║
║  XP: [████░░░░░░░░░░░░░░░░] 200 / 1,100 XP              LEVELS CLEARED: 2/11 ║
╚══════════════════════════════════════════════════════════════════════════════╝
```

Welcome, **Player 1**! 🕹️

Most Git tutorials dump a wall of commands on you and wish you luck. **Git Mastery** turns Git and GitHub into an **11-level retro RPG campaign**—the exact workflows engineering teams use every day—taught through safe, throwaway sandbox labs, real terminal output, and clear mental models.

Every level answers **three core quest questions**:
1. **👾 What problem does this solve?** *(The Quest)*
2. **⌨️ What are the exact commands, and what do they output?** *(The Walkthrough)*
3. **🛡️ When should I use it, and when should I avoid it?** *(The Strategy)*

---

## 📜 Table of Contents

- [🪙 Insert Coin: How the Game Works](#-insert-coin-how-the-game-works)
- [🗺️ World Map: All 11 Levels](#️-world-map-all-11-levels)
- [👾 Level-by-Level Quest Guide](#-level-by-level-quest-guide)
- [🎒 Item Shop: Quick-Decision Cheat Sheet](#-item-shop-quick-decision-cheat-sheet)
- [❤️ 1-UP: Emergency Recovery Kit](#️-1-up-emergency-recovery-kit)
- [🏰 Dungeon Map: Repository Layout](#-dungeon-map-repository-layout)
- [📏 Guild Rules: House Conventions](#-guild-rules-house-conventions)
- [🕹️ Press Start: Quick Start in 60 Seconds](#️-press-start-quick-start-in-60-seconds)
- [🏆 High Score & Quest Log (Progress Tracker)](#-high-score--quest-log-progress-tracker)
- [⚡ Skill Tree: Skills Unlocked](#-skill-tree-skills-unlocked)
- [📚 Strategy Guides & License](#-strategy-guides--license)

---

## 🪙 Insert Coin: How the Game Works

### 🎖️ XP & Rank Progression

Clear each level to earn **+100 XP** (max **1,100 XP** across Levels `00`–`10`). Level up your rank as you progress:

| XP Bar | Total XP | Rank Title | Levels |
|---|---|---|---|
| `████░░░░░░░░░░░░░░░░` | `0 – 200 XP` | 🌱 **Git Apprentice** | `00` – `01` |
| `█████████░░░░░░░░░░░` | `201 – 500 XP` | 🛠️ **Branch Tactician** | `02` – `04` |
| `██████████████░░░░░░` | `501 – 800 XP` | ⚔️ **History Weaver** | `05` – `07` |
| `████████████████████` | `801 – 1,100 XP` | 🚀 **Release Commander** | `08` – `10` |

### 🛡️ Three Golden Player Rules

1. **Always Play in a Sandbox:** Run every experiment inside a throwaway folder (like `~/git-lab`), never inside a real project. If anything breaks, delete the folder and respawn in 5 seconds.
2. **Predict Before You Execute:** Before running `git status` or `git log`, guess what Git will say. That habit builds real instinct.
3. **Never Rewrite Shared History:** Rebase or reset your own local, unpushed commits freely—never rewrite commits teammates have already pulled.

### 🔧 Pre-Flight Check (Character Setup)

Before entering **Level 00**, verify Git is installed and configure your player tag:

```bash
git --version                                    # confirms Git is installed
git config --global user.name "Your Name"
git config --global user.email "you@example.com" # match your GitHub email
git config --global init.defaultBranch main
```

---

## 🗺️ World Map: All 11 Levels

```text
[W0: Tutorial] ──▶ [W1: Branches] ──▶ [W2: Merge/Conflict] ──▶ [W3: Refactor] ──▶ [W4: Time Travel] ──▶ [W5: Team & CI]
```

| World | Level | Folder | Quest Name | Difficulty | XP | Status |
|---|---|---|---|---|---|---|
| **0. Tutorial** | `LVL 00` | [00-foundations](./00-foundations) | Repos, Commits & The 3 Areas | `★☆☆☆☆` | `+100` | `✅ CLEARED` |
| **1. Organize** | `LVL 01` | [01-branching-strategy](./01-branching-strategy) | Branch Lanes & Naming Rules | `★☆☆☆☆` | `+100` | `🟨 LAB READY` |
| **2. Combine** | `LVL 02` | [02-merge-vs-rebase](./02-merge-vs-rebase) | Merge vs Rebase (Hashes & Graphs) | `★★☆☆☆` | `+100` | `✅ CLEARED` |
| **2. Combine** | `LVL 03` | [03-merge-conflict-resolution](./03-merge-conflict-resolution) | Boss Fight: Merge Conflicts | `★★☆☆☆` | `+100` | `🟨 LAB READY` |
| **3. Refactor** | `LVL 04` | [04-interactive-rebase](./04-interactive-rebase) | History Cleanup & Squashing | `★★★☆☆` | `+100` | `🟨 LAB READY` |
| **3. Refactor** | `LVL 05` | [05-cherry-pick](./05-cherry-pick) | Porting a Single Fix | `★★☆☆☆` | `+100` | `🟨 LAB READY` |
| **3. Refactor** | `LVL 06` | [06-stash](./06-stash) | Shelving Unfinished Work | `★☆☆☆☆` | `+100` | `🟨 LAB READY` |
| **4. Time Travel** | `LVL 07` | [07-reset-vs-revert](./07-reset-vs-revert) | Safe Undo & `git reflog` | `★★★☆☆` | `+100` | `🟨 LAB READY` |
| **4. Time Travel** | `LVL 08` | [08-tags-and-releases](./08-tags-and-releases) | SemVer Tags & Releases | `★★☆☆☆` | `+100` | `🟨 LAB READY` |
| **5. Team & CI** | `LVL 09` | [09-github-workflow](./09-github-workflow) | Issues, PRs & Code Review | `★★☆☆☆` | `+100` | `🟨 LAB READY` |
| **5. Team & CI** | `LVL 10` | [10-github-actions](./10-github-actions) | Automated CI Bot (Actions) | `★★★☆☆` | `+100` | `🟨 LAB READY` |

> **Save-State Legend:**
> - `✅ CLEARED` — Full explanation, commands, real terminal output, and author notes are complete.
> - `🟨 LAB READY` — Problem, strategy, and runnable lab commands are ready for you to play; author's real-run output logs are being filled in.

---

## 👾 Level-by-Level Quest Guide

### 🟩 WORLD 0 — THE TUTORIAL

#### `LVL 00` · Foundations (`00-foundations`) · `+100 XP`
- **👾 The Problem:** Without version control, you end up with `project_final_v2_REAL_final.zip`. Running `git add .` blindly leads to messy commits and leaked secrets.
- **📖 What You Learn:** Git's **Three Areas** (Working Directory, Staging Area, Repository), file states, `HEAD`, `.gitignore`, chunk-by-chunk staging with `git add -p`, and reading history with `git log` and `git diff`.
- **🎁 Bonus Loot:** Includes a full **guided lab**, **5 homework quests** (10-point rubric), a **10-question checkpoint quiz + answer key**, and a **self-assessment checklist**.
- **⌨️ Key Commands:** `git init`, `git status`, `git add -p`, `git diff --staged`, `git rm --cached`, `git log --oneline --graph --all`
- **🛡️ Golden Rule:** Never commit secrets (`.env`, API keys). If leaked, deleting the file isn't enough—rotate the key!

---

### 🟦 WORLD 1 — ORGANIZE YOUR WORK

#### `LVL 01` · Branching Strategy (`01-branching-strategy`) · `+100 XP`
- **👾 The Problem:** Everyone committing straight to `main` creates half-finished features, broken builds, and no safe lane for urgent fixes.
- **📖 What You Learn:** Give every change its own lane—`feature/*`, `bugfix/*`, `release/*`, `hotfix/*`—all branching from an up-to-date `main`.
- **⌨️ Key Commands:** `git switch -c`, `git push -u origin`, `git branch -a`, `git branch -d`
- **🛡️ Golden Rule:** Branches are lowercase, hyphen-separated, short-lived, and deleted after merging.

---

### 🟦 WORLD 2 — COMBINE BRANCHES

#### `LVL 02` · Merge vs Rebase (`02-merge-vs-rebase`) · `+100 XP`
- **👾 The Problem:** `main` moved forward while your feature branch was in progress, and the two timelines must be combined.
- **📖 What You Learn:** `git merge` keeps parallel history with a merge commit; `git rebase` replays your commits onto the target branch for a clean straight line (and new hashes).
- **⌨️ Key Commands:** `git merge`, `git rebase`, `git log --graph --oneline`
- **🛡️ Golden Rule:** Never rebase commits that teammates have already pulled.

#### `LVL 03` · Merge Conflict Resolution (`03-merge-conflict-resolution`) · `+100 XP`
- **👾 The Problem:** Two branches edited the same line of the same file, so Git pauses and asks you to choose the winner.
- **📖 What You Learn:** Intentionally trigger a conflict, read `<<<<<<<`, `=======`, `>>>>>>>` markers, keep the right code, delete all markers, and commit.
- **⌨️ Key Commands:** `git merge`, `git status`, `git add`, `git commit`, `git merge --abort`
- **🛡️ Golden Rule:** Never blindly accept one side without reading both.

---

### 🟪 WORLD 3 — REFACTOR & MOVE WORK

#### `LVL 04` · Interactive Rebase (`04-interactive-rebase`) · `+100 XP`
- **👾 The Problem:** Rapid `wip`, `fix typo`, and `oops forgot file` commits make history noisy for reviewers.
- **📖 What You Learn:** Clean up local commits before opening a PR using `pick`, `reword`, `squash`, `fixup`, `drop`, and reordering.
- **⌨️ Key Commands:** `git rebase -i main`, `git rebase --abort`, `git reflog`
- **🛡️ Golden Rule:** Only rewrite commits that exist locally and haven't been pushed/shared.

#### `LVL 05` · Cherry-Pick (`05-cherry-pick`) · `+100 XP`
- **👾 The Problem:** A bug fix lives on an unfinished feature branch, and `release/v1.0` needs *only* that fix right now.
- **📖 What You Learn:** Copy a single commit onto your current branch without dragging the rest of the feature branch along.
- **⌨️ Key Commands:** `git cherry-pick -x <hash>`, `git cherry-pick --continue`, `git cherry-pick --abort`
- **🛡️ Golden Rule:** Use `-x` to record the source hash; if you need most of a branch, merge or rebase instead.

#### `LVL 06` · Stash (`06-stash`) · `+100 XP`
- **👾 The Problem:** You're mid-feature with uncommitted changes when an urgent hotfix arrives, and Git refuses to switch branches.
- **📖 What You Learn:** Shelve tracked and untracked changes with a clear label, handle the urgent task, and pop your work back cleanly.
- **⌨️ Key Commands:** `git stash push -u -m "label"`, `git stash list`, `git stash pop`, `git stash apply`, `git stash drop`
- **🛡️ Golden Rule:** Stashes are local only (never pushed), and untracked files require `-u`.

---

### 🟧 WORLD 4 — TIME TRAVEL & RELEASES

#### `LVL 07` · Reset vs Revert (`07-reset-vs-revert`) · `+100 XP`
- **👾 The Problem:** A buggy commit landed in history and must be undone without breaking your team's repos.
- **📖 What You Learn:** `git revert` adds a new undo commit (safe for shared branches). `git reset` (`--soft`, `--mixed`, `--hard`) moves the branch pointer back locally—and `git reflog` rescues lost commits.
- **⌨️ Key Commands:** `git revert`, `git reset --soft|--mixed|--hard`, `git reflog`
- **🛡️ Golden Rule:** Pushed or shared = **revert**. Local and unpushed = **reset** is fine.

#### `LVL 08` · Tags and Releases (`08-tags-and-releases`) · `+100 XP`
- **👾 The Problem:** Commit hashes like `f76149e` are unmemorable and carry zero meaning about what changed.
- **📖 What You Learn:** Create annotated tags (`v1.0.0`), follow **Semantic Versioning** (`MAJOR.MINOR.PATCH`), inspect past releases safely in detached `HEAD`, and publish GitHub Releases.
- **⌨️ Key Commands:** `git tag -a v1.0.0 -m "..."`, `git push origin --tags`, `git switch --detach v1.0.1`
- **🛡️ Golden Rule:** Tags aren't pushed by default—push them explicitly.

---

### 🟥 WORLD 5 — TEAM PLAY & AUTOMATION

#### `LVL 09` · GitHub Workflow (`09-github-workflow`) · `+100 XP`
- **👾 The Problem:** Git records *what* changed, but teams also need to know *why* it changed and *who* approved it.
- **📖 What You Learn:** Run the full team loop: **Issue → Branch → Commits → Pull Request → Review → Merge → Auto-close Issue** (`Closes #N`), and choose between Merge Commit, Squash, and Rebase.
- **⌨️ Key Tools:** GitHub Issues, Pull Requests, `Closes #N`
- **🛡️ Golden Rule:** No change goes straight to `main` without review.

#### `LVL 10` · GitHub Actions (`10-github-actions`) · `+100 XP`
- **👾 The Problem:** Humans forget to run checks before merging.
- **📖 What You Learn:** Configure a CI bot in `.github/workflows/markdown-lint.yml` that automatically lints all Markdown files on every push to `main` and every pull request.
- **⌨️ Key Concepts:** Workflow, Trigger (`on`), Job, Runner (`ubuntu-latest`), Step
- **🛡️ Golden Rule:** Automated checks should catch bugs *before* merge, not after.

---

## 🎒 Item Shop: Quick-Decision Cheat Sheet

Need the right power-up fast? Match your situation:

| Situation | Equip Command | Why It Works |
|---|---|---|
| Check current state of your repo | `git status` | Shows branch, staged, unstaged & untracked files |
| Update a shared or pushed branch | `git merge` | Keeps existing commits and hashes untouched |
| Tidy a local branch before a PR | `git rebase` | Gives a clean, linear commit history |
| Combine noisy `wip` / `fix typo` commits | `git rebase -i` | Squash, reword, reorder, or drop commits |
| Grab one fix from another branch | `git cherry-pick -x <hash>` | Copies only that commit & logs its origin |
| Park unfinished work for an urgent task | `git stash push -u -m "label"` | Saves tracked + untracked edits without a fake commit |
| Undo a commit that's already pushed | `git revert <hash>` | Adds an undo commit and preserves shared history |
| Undo local, unpushed commits | `git reset` | Moves branch pointer back (`--hard` wipes edits!) |
| Rescue commits after a bad reset | `git reflog` | Shows every recent position of `HEAD` |
| Mark a production release | `git tag -a vX.Y.Z -m "..."` | Permanent, human-readable version marker |

---

## ❤️ 1-UP: Emergency Recovery Kit

Hit a trap? Don't panic—use these escape hatches:

| Trap / Mistake | Rescue Command |
|---|---|
| Started a merge and hit scary conflicts | `git merge --abort` |
| Interactive rebase went sideways mid-way | `git rebase --abort` |
| Cherry-pick conflicted and you want out | `git cherry-pick --abort` |
| Committed to the wrong branch (unpushed) | `git reset --soft HEAD~1` → switch branch → commit |
| Ran `git reset --hard` and lost commits | `git reflog` → copy old hash → `git reset --hard <hash>` |
| Committed a file you meant to ignore | `git rm --cached <file>` → add to `.gitignore` → commit |
| Trapped inside `git log` or `git diff` | Press `q` to quit the pager |

---

## 🏰 Dungeon Map: Repository Layout

```text
Git-Demo/
├── 00-foundations/                  # LVL 00 · Full beginner lesson, lab, homework & quiz
├── 01-branching-strategy/           # LVL 01 · Branch naming & lifecycle
├── 02-merge-vs-rebase/              # LVL 02 · Merge vs rebase (complete with real output)
├── 03-merge-conflict-resolution/    # LVL 03 · Conflict markers & resolution
├── 04-interactive-rebase/           # LVL 04 · History cleanup
├── 05-cherry-pick/                  # LVL 05 · Porting single commits
├── 06-stash/                        # LVL 06 · Shelving uncommitted work
├── 07-reset-vs-revert/              # LVL 07 · Safe undoing & reflog
├── 08-tags-and-releases/            # LVL 08 · Tags, SemVer & releases
├── 09-github-workflow/              # LVL 09 · Issues & pull requests
├── 10-github-actions/               # LVL 10 · CI markdown-lint workflow
├── .gitignore
├── LICENSE.md
└── README.md
```

### Room Anatomy

- **`00-foundations/`** is a complete 12-part beginner course (mental model, guided lab, commit rules, history reading, common mistakes, cheat sheet, homework with rubric, quiz, and answer key).
- **`01` through `10`** follow a consistent **6-part lab template** so you can compare workflows side by side:
  1. **The problem** — why the workflow exists
  2. **The approach** — comparison table or key terms
  3. **Setup** — a throwaway scratch repo
  4. **The experiment** — commands in order, with output
  5. **What I observed** — explanation of what happened
  6. **Gotchas and notes** — surprises and edge cases

---

## 📏 Guild Rules: House Conventions

| Rule | Convention | Example |
|---|---|---|
| **Branch names** | `type/short-description` (lowercase, hyphens) | `feature/add-login-page` |
| **Commit messages** | [Conventional Commits](https://www.conventionalcommits.org/) | `docs: add stash README` |
| **Versions** | [Semantic Versioning](https://semver.org/) | `v1.2.0` |
| **Practice labs** | Run in a scratch folder under `~/`, never in this repo | `~/git-lab` |
| **Repo changes** | Made on a branch and merged via Pull Request | `Issue → Branch → PR` |

---

## 🕹️ Press Start: Quick Start in 60 Seconds

```bash
# 1. Clone the campaign
git clone https://github.com/yashvardhansingh442-dev/Git-Demo.git
cd Git-Demo

# 2. Begin at Level 00 (or jump to any level)
cat 00-foundations/README.md

# 3. Inspect this repo's real commit graph
git log --graph --oneline --all
```

To play any level yourself, copy its **Setup** commands into a new scratch folder (e.g., `mkdir ~/git-lab && cd ~/git-lab`) and run them line by line. You can also explore the live branch structure on GitHub's [Network Graph](https://github.com/yashvardhansingh442-dev/Git-Demo/network).

---

## 🏆 High Score & Quest Log (Progress Tracker)

```text
CURRENT SCORE: 200 / 1,100 XP  [████░░░░░░░░░░░░░░░░]  RANK: 🌱 GIT APPRENTICE
```

- [x] **LVL 00** — Foundations: complete lesson, guided lab, homework & quiz (`+100 XP`)
- [ ] **LVL 01** — Branching strategy: add real branch list and PR link (`+100 XP`)
- [x] **LVL 02** — Merge vs rebase: commands, real output and notes (`+100 XP`)
- [ ] **LVL 03** — Merge conflict resolution: add real conflict output and reasoning (`+100 XP`)
- [ ] **LVL 04** — Interactive rebase: add before and after history (`+100 XP`)
- [ ] **LVL 05** — Cherry-pick: add hashes and graph (`+100 XP`)
- [ ] **LVL 06** — Stash: add refusal message and stash list output (`+100 XP`)
- [ ] **LVL 07** — Reset vs revert: add logs and reflog output (`+100 XP`)
- [ ] **LVL 08** — Tags and releases: add tag output and a published release link (`+100 XP`)
- [ ] **LVL 09** — GitHub workflow: add real issue and pull request links (`+100 XP`)
- [ ] **LVL 10** — GitHub Actions: commit workflow files and add the run link (`+100 XP`)

Check the commit history and [Issues](https://github.com/yashvardhansingh442-dev/Git-Demo/issues) for the next quest in progress.

---

## ⚡ Skill Tree: Skills Unlocked

| Skill Unlocked | Level |
|---|---|
| Three areas, chunk staging (`git add -p`), `.gitignore`, reading history | `LVL 00` |
| Branch management and naming conventions | `LVL 01` |
| Choosing between merge and rebase | `LVL 02` |
| Reading and resolving merge conflicts | `LVL 03` |
| Cleaning commit history with interactive rebase | `LVL 04` |
| Porting single commits across branches | `LVL 05` |
| Context switching cleanly with stash | `LVL 06` |
| Safe undo on shared history and `git reflog` recovery | `LVL 07` |
| Semantic versioning, tags, and GitHub Releases | `LVL 08` |
| Pull request workflow, reviews, and issue tracking | `LVL 09` |
| Continuous integration with GitHub Actions | `LVL 10` |

---

## 📚 Strategy Guides & License

- [Git Official Documentation](https://git-scm.com/doc)
- [Pro Git Book (Free Online)](https://git-scm.com/book/en/v2)
- [Conventional Commits](https://www.conventionalcommits.org/)
- [Semantic Versioning](https://semver.org/)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)

Released under the [MIT License](./LICENSE.md).
