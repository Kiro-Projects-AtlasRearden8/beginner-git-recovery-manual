# Chapter 9: Mistake #8 - Merged Something Wrong

## The Problem

You merged a branch that shouldn't have been merged. Maybe it was incomplete, maybe it broke things, maybe you merged the wrong branch entirely.

**Real example:**
```bash
# You meant to merge feature-login
$ git merge feature-login

# But you accidentally merged feature-login-BROKEN
$ git merge feature-login-BROKEN
# Oh no! Now main has broken code
```

## Why It Hurts

1. **Main is now broken:** Your production branch has bad code
2. **Merge commit is permanent:** The merge creates a new commit that's hard to undo
3. **Team impact:** Others might pull your broken main

## The Safe Fix

### Option A: Revert the Merge (Recommended)

This creates a new commit that undoes the merge, keeping history intact.

**Step 1:** Find the merge commit.

```bash
git log --oneline --graph --all --decorate
# Look for "Merge branch" commits
```

**Step 2:** Revert the merge commit.

```bash
git revert -m 1 <merge-commit-hash>
```

The `-m 1` tells git to keep the main branch as the "parent" and revert changes from the merged branch.

**Step 3:** Push the revert.

```bash
git push origin main
```

Now main is back to how it was before the merge, and the revert is documented.

### Option B: Reset Main Back (If You're Solo)

If you're the only one using main and haven't pushed:

**Step 1:** Reset main back to before the merge.

```bash
git reset --hard HEAD~1  # or use git log to find the right commit
```

**Step 2:** If you already pushed, force push.

```bash
git push --force-with-lease origin main
```

## How to Avoid It

**The merge checklist:**
1. [ ] Is this the right branch?
2. [ ] Have I tested it locally?
3. [ ] Are the tests passing?
4. [ ] Does it merge cleanly (no conflicts)?

**Better:** Use pull requests even as a solo builder - it gives you a review step.

## The Git Concept

**Merge commits have multiple parents.** A regular commit has one parent (the previous commit). A merge commit has two parents (the tip of each branch being merged).

**`-m 1` in revert:** When reverting a merge, you must specify which parent to keep. `1` is the main branch, `2` is the merged branch.

---

## Visual: Merge and Revert

**Before merge:**
```
main:    A --- B
feature:       C --- D

git merge feature
```

**After merge:**
```
main:    A --- B --- M
feature:       C --- D
               \     /
                merge commit M (has parents B and D)
```

**After revert:**
```
main:    A --- B --- M --- M'
feature:       C --- D

M' undoes the changes from M
```

## Test Yourself

**Scenario:** You reverted a merge, but now when you try to merge the branch again, git says "Already up to date" or "Everything up-to-date." What's happening?

**Answer:** Git remembers the merge. The merge commit M is in main's history, so git thinks the feature is already merged. You need to revert the revert first, or use `git merge --no-ff feature` to force a new merge.

---

**Next:** [Mistake #9: Detached HEAD State](./10-detached-head.md)