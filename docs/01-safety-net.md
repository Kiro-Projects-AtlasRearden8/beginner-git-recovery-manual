# Chapter 1: The Git Safety Net - Before You Make Things Worse

## The Problem

You see an error. Your code is broken. You did something, and now it's worse. Your instinct is to panic and try *something* - anything - to fix it. You type random commands you found on Stack Overflow. You might make things worse.

**This is the most dangerous moment.** Panic + git = lost work.

## Why It Hurts

Git is designed to be safe. It keeps a history of everything. But when you're panicking, you forget the safety features. You might:
- Delete files thinking "I'll recreate them" (but you won't)
- Force push and break your remote history
- Reset and lose hours of work
- Confuse yourself more with every command

## The Safe Fix: The 3-Step Panic Protocol

Follow this *every single time* you make a mistake:

### Step 1: Stop. Breathe. Run `git status`.

```bash
cd /path/to/your/project
git status
```

**What you're looking for:**
- `On branch main` - where you are
- `Changes to be committed` - what you've staged
- `Changes not staged for commit` - what you've changed but not staged
- `Untracked files` - new files git doesn't know about

This one command tells you the current state. **Everything else depends on this.**

### Step 2: Run `git log` to see recent history.

```bash
git log --oneline --graph --all --decorate -10
```

This shows:
- `* abc1234` - commit hash and message
- `main` - where your main branch points
- `HEAD` - where you currently are
- Branches - any other branches

### Step 3: Google the *specific* problem, not generic "git fix".

Bad search: "git broke"
Good search: "git unstaged changes lost after reset"

Why? Because 99% of git "problems" are normal operations that feel scary until you understand them.

## How to Avoid It

**Build these habits:**
1. Run `git status` before every command when confused
2. Commit frequently (even "wip" commits) - you can clean them later
3. Never use `--force` without understanding what it does
4. When in doubt, create a backup branch: `git branch backup-before-reset`

## The Git Concept

Git has **three trees**:

1. **Working Directory** - Your actual files on disk
2. **Staging Area (Index)** - What you've marked to commit
3. **Repository (History)** - Your saved commits

Most mistakes happen because you lose track of which tree you're in. `git status` shows you this clearly.

## Visual: What `git status` Tells You

```
$ git status
On branch main
Changes to be committed:
  (use "git reset HEAD <file>..." to unstage)
        modified:   index.html

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
        modified:   styles.css

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        new-file.js
```

This means:
- `index.html` is staged (ready to commit)
- `styles.css` is changed but not staged
- `new-file.js` is new and untracked

**Your recovery depends on which category the problem falls into.**

---

## Test Yourself

**Scenario:** You run `git status` and see "Your branch is ahead of 'origin/main' by 3 commits." What does this mean?

**Answer:** You've made 3 commits locally that haven't been pushed to the remote repository (like GitHub). This is normal and expected for solo builders who push infrequently.

---

**Next:** [Mistake #1: Committed to the Wrong Branch](./02-wrong-branch.md)