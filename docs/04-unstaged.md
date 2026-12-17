# Chapter 4: Mistake #3 - Unstaged Changes You Need to Save

## The Problem

You've made changes to files but haven't staged them yet (`git add`). Then you switch branches or run a command that overwrites your working directory. Your changes are gone!

**Real example:**
```bash
# You modified styles.css but forgot to stage it
# Now you switch branches and lose the changes:
$ git checkout main
# Warning: your local changes will be overwritten by checkout!
# Continue? [y/N] y
# Your changes to styles.css are now gone!
```

Or worse: you run `git clean -fd` or `git reset` and lose all uncommitted work.

## Why It Hurts

1. **No safety net:** Unstaged changes aren't in git's database at all
2. **Easy to lose:** Many git commands will overwrite them without warning
3. **Hard to recover:** If you lose them, you're recreating from scratch

## The Safe Fix

### Option A: stash - Save Your Work Temporarily (Recommended)

Git's stash is designed for exactly this situation.

**Step 1:** Stash your changes before switching branches.

```bash
git stash push -m "WIP: Working on new styling"
```

This saves your changes and reverts your working directory to the last commit.

**Step 2:** Do whatever you need to do (switch branches, pull updates, etc.)

```bash
git checkout main
# ... do other work ...
```

**Step 3:** Bring your changes back.

```bash
git checkout your-feature-branch
git stash pop  # or git stash apply
```

**`stash pop`** applies the stashed changes and removes them from stash.
**`stash apply`** applies them but keeps them in stash (useful if you want to apply to multiple branches).

### Option B: Create a "WIP" Commit (Alternative)

If you're nervous about stash:

```bash
git commit -m "WIP: Work in progress - will fix later"
# Later, when ready:
git reset HEAD~1  # removes the commit but keeps changes
```

This is safer but clutters your history with "WIP" commits.

### Option C: If You Already Lost Unstaged Changes

**Sorry, but you're probably out of luck.** Git only tracks staged changes and commits. Unstaged changes aren't saved anywhere unless:

1. Your editor has a recovery feature (VS Code: File > Reopen Closed Editor, or check `.vscode` folder)
2. You have a system backup
3. You use an IDE with local history (WebStorm, IntelliJ, etc.)

## How to Avoid It

**Build these habits:**
1. Run `git status` before every command - if you see unstaged changes, think twice
2. Use `git stash` liberally - it's safe and designed for this
3. Commit frequently, even if it's just a "save point" commit

**Best practice workflow:**
```bash
# Start working
# ... make changes ...
git status  # check what's changed
git add .   # stage what you want
git commit -m "Save point"
git stash   # stash remaining work if switching branches
```

## The Git Concept

**Stash is a stack of patches.** When you run `git stash`:
1. Git saves your staged and unstaged changes as a patch
2. Resets your working directory to HEAD
3. Saves the patch on a stack (LIFO - last in, first out)

You can have multiple stashes:
```bash
git stash list
# stash@{0}: WIP on feature: abc1234...
# stash@{1}: On main: def5678...

git stash apply stash@{1}  # apply a specific stash
```

---

## Visual: Stash Workflow

**Before stashing:**
```
Working:  modified file.js
Staging:  (empty)
Commit:   A [main]
```

**After `git stash push`:**
```
Working:  file.js reverted to commit A
Staging:  (empty)
Commit:   A [main]
Stash:    [patch of changes]
```

**After `git stash pop`:**
```
Working:  modified file.js (changes restored)
Staging:  (empty)
Commit:   A [main]
Stash:    (empty - removed)
```

## Test Yourself

**Scenario:** You stashed changes, did some work, and now you have 5 stashes. How do you know which one has your feature work?

**Answer:** Run `git stash list` to see all stashes with their messages, then `git stash show -p stash@{n}` to see the contents of a specific stash before applying it.

---

**Next:** [Mistake #4: Accidentally Committed Sensitive Data](./05-sensitive-data.md)