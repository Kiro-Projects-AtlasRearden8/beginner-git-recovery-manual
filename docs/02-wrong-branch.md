# Chapter 2: Mistake #1 - Committed to the Wrong Branch

## The Problem

You're working on feature branch `new-ui`, but you accidentally run your commit while on `main`. Now your feature work is in main, and the actual `new-ui` branch is behind.

**Real example:**
```bash
$ git branch
* main
  new-ui

$ git add .
$ git commit -m "Add new UI components"
[main abc1234] Add new UI components
```

Now `main` has your feature work, and `new-ui` is missing it. This is especially bad if you push main to production before realizing the mistake.

## Why It Hurts

1. **Production risk:** If you push main and deploy, your feature might go live prematurely
2. **History mess:** The commit is in the wrong place in history
3. **Confusion:** Future you (or teammates) will wonder why this commit is in main

## The Safe Fix

### Option A: Move the Commit to the Correct Branch (Recommended)

This keeps your history clean and the commit in the right place.

**Step 1:** Stay on main and create a temporary branch pointing to the current commit.

```bash
git branch temp-fix
```

**Step 2:** Reset main back to where it should be (usually the previous commit).

```bash
git reset --hard HEAD~1
```

**Step 3:** Checkout the correct branch.

```bash
git checkout new-ui
```

**Step 4:** Cherry-pick the commit onto the correct branch.

```bash
git cherry-pick temp-fix
```

**Step 5:** Delete the temporary branch.

```bash
git branch -d temp-fix
```

**Result:** The commit is now on `new-ui`, and `main` is back to normal.

### Option B: If You Haven't Pushed Yet (Simpler)

If your main is *only* behind by this one commit (no one else pushed to main):

```bash
# On main, move the branch pointer back
git reset --hard HEAD~1

# On new-ui, merge or cherry-pick
git checkout new-ui
git cherry-pick main  # cherry-pick the commit from main
git reset main  # move main back to where it was
```

## How to Avoid It

**Best practice:** Always check your branch before committing.

```bash
git branch  # shows current branch with asterisk
git status  # also shows current branch
```

**Even better:** Add this to your `.gitconfig` to show the current branch in your prompt:

```bash
git config --global core.pager cat  # optional: disable pager
```

Then create a bash alias:

```bash
alias gbranch='git branch --show-current'
```

Run `gbranch` before every commit until it becomes habit.

## The Git Concept

**Branches are just pointers.** A branch name (like `main` or `new-ui`) is just a label pointing to a specific commit. When you commit, git:
1. Creates a new commit with your changes
2. Updates the current branch pointer to point to this new commit

When you `reset --hard HEAD~1`, you're moving the branch pointer back one commit. The old commit still exists in git's object database until garbage collection.

**Cherry-pick** applies a commit from one branch to another by creating a new commit with the same changes but a new commit hash.

---

## Visual: Before and After

**Before (wrong branch):**
```
main:  A --- B --- C [HEAD]
new-ui: A --- B
```

**Step 1 - Create temp branch:**
```
main:  A --- B --- C [HEAD] [temp-fix]
new-ui: A --- B
```

**Step 2 - Reset main:**
```
main:  A --- B [HEAD]
temp-fix:          C
new-ui: A --- B
```

**Step 3 - Cherry-pick to new-ui:**
```
main:  A --- B [HEAD]
temp-fix:          C
new-ui: A --- B --- C' [HEAD]
```

**Step 4 - Delete temp branch:**
```
main:  A --- B [HEAD]
new-ui: A --- B --- C' [HEAD]
```

---

## Test Yourself

**Scenario:** You committed to main, created a temp branch, reset main, but now `git checkout feature` shows "Already on 'feature'". What's wrong?

**Answer:** You're already on the feature branch, so `git checkout` did nothing. You need to cherry-pick the temp branch commit onto wherever you actually want it. Run `git log --oneline` to see the commit hash and `git cherry-pick <hash>`.

---

**Next:** [Mistake #2: Forgot to Create a Branch](./03-no-branch.md)