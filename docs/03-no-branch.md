# Chapter 3: Mistake #2 - Forgot to Create a Branch

## The Problem

You started working on a new feature but forgot to create a branch first. You've already made several commits on `main`. Now you realize you need a branch, but you don't want to mess up your main branch history.

**Real example:**
```bash
# You meant to do this first:
$ git checkout -b new-feature

# But you did this instead:
$ git commit -m "Start new feature"
$ git commit -m "Add more work"
$ git commit -m "Almost done"
# Now you have 3 commits on main that should be on a branch
```

## Why It Hurts

1. **Main should be stable:** Main (or master) should represent production-ready code
2. **Branching late is messy:** If you push main, you're publishing incomplete work
3. **Team confusion:** If others pull main, they get your work-in-progress

## The Safe Fix

### The Branch-and-Rebase Method (Best for Solo Builders)

This moves your commits from main to a new branch cleanly.

**Step 1:** Create the new branch from the current state.

```bash
git checkout -b new-feature
```

Now you have two branches pointing to the same commit:
```
main:    A --- B --- C [HEAD]
new-feature: A --- B --- C [HEAD]
```

**Step 2:** Reset main back to where it should be.

```bash
git checkout main
git reset --hard HEAD~3  # go back 3 commits
```

Now:
```
main:    A [HEAD]
new-feature: A --- B --- C
```

**Step 3:** Push the new branch (if you use remote).

```bash
git push -u origin new-feature
```

## Alternative: If You've Already Pushed Main

If you've already pushed main to remote, you have two choices:

### Choice A: Keep main as-is, just use the branch (Simplest)

If the commits on main aren't causing problems (no one else is using main, or they're harmless):

```bash
git checkout -b new-feature
git push -u origin new-feature
# Leave main as-is
```

This keeps main pointing to an older commit, which is confusing but safe.

### Choice B: Force push main (Riskier)

Only do this if you're sure no one else is pulling from your main branch.

```bash
git checkout main
git reset --hard HEAD~3
git push --force-with-lease origin main
```

**`--force-with-lease` is safer than `--force`** - it only works if no one else has pushed to main since you last fetched.

## How to Avoid It

**The 10-second rule:** Before making any change, run:

```bash
git branch --show-current
```

If it says `main` or `master`, stop and create a branch:

```bash
git checkout -b feature-name-here
```

**Better:** Configure git to warn you when committing on main:

```bash
git config branch.main.autoSetupMerge never
```

## The Git Concept

**HEAD is a pointer.** When you run `git checkout -b new-feature`, git:
1. Creates a new branch `new-feature` pointing to the current commit
2. Sets `HEAD` to point to `new-feature`

When you run `git reset --hard HEAD~3`, git:
1. Moves the current branch pointer back 3 commits
2. Updates the working directory to match

**The commits still exist!** They're just not on any branch anymore. Git's reflog keeps them for 30 days by default.

---

## Visual: Before and After

**Before:**
```
main:    A --- B --- C [HEAD, new-feature]
```

**Step 1 - Create branch:**
```
main:    A --- B --- C [HEAD]
new-feature: A --- B --- C [HEAD]
```

**Step 2 - Reset main:**
```
main:    A [HEAD]
new-feature: A --- B --- C [HEAD]
```

## Test Yourself

**Scenario:** You ran `git checkout -b new-feature` and then `git reset --hard HEAD~2` on main, but now `git log` on main shows 5 commits instead of the expected 2 fewer. What went wrong?

**Answer:** You ran `git reset` while still on the `new-feature` branch (or the branches weren't what you thought). The reset moved the branch you were *on*, not necessarily main. Always verify with `git branch` before running reset.

---

**Next:** [Mistake #3: Unstaged Changes You Need to Save](./04-unstaged.md)