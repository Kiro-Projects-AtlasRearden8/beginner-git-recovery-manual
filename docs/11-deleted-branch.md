# Chapter 11: Mistake #10 - Deleted the Wrong Branch

## The Problem

You ran `git branch -d branch-name` and deleted a branch you still needed. Or you accidentally deleted main.

**Real example:**
```bash
# You meant to delete old-branch
$ git branch -d old-branch

# But you typed:
$ git branch -d feature-login
# Oh no! That branch had your latest work!
```

## Why It Hurts

1. **Branch deletion is permanent** (but not really - git keeps the commits)
2. **The commits might still exist** but aren't on any branch
3. **If you pushed, others might have pulled** the branch

## The Safe Fix

### Option A: Recover from Local Reflog (Best if you just deleted it)

**Step 1:** Find the deleted branch in the reflog.

```bash
git reflog
# Look for "branch: Deleted feature-login"
```

**Step 2:** Find the commit hash from when the branch existed.

```bash
git reflog show feature-login  # if the reflog still has it
# or
git log --oneline --all --decorate
# look for commits that look like your work
```

**Step 3:** Recreate the branch.

```bash
git branch feature-login <commit-hash>
```

### Option B: If You Haven't Pushed (Local Only)

Git keeps objects for 30 days even if they're not on a branch.

**Step 1:** Find unreachable commits.

```bash
git fsck --lost-found
```

This shows dangling commits. Look for commits that match your work.

**Step 2:** Recreate the branch.

```bash
git branch feature-login <commit-hash>
```

### Option C: If You Pushed to Remote (GitHub/GitLab)

Check the remote for the branch history. GitHub shows deleted branches in the API for a while.

If you have a backup or if the branch was on GitHub, you might be able to restore it from GitHub's interface or API.

## How to Avoid It

**The delete checklist:**
1. [ ] Is this branch merged? (`git branch --merged` shows merged branches)
2. [ ] Do I have the latest version locally?
3. [ ] Do I need this branch for future reference?

**Better:** Use `git branch -D` only when you're sure. The lowercase `-d` tries to be safe by refusing to delete unmerged branches.

```bash
git branch -d branch-name  # safe - only deletes if merged
git branch -D branch-name  # force delete - use with caution
```

## The Git Concept

**Branches are pointers.** When you delete a branch, you're just deleting the pointer, not the commits themselves.

**`--merged` flag:** Shows branches that are fully contained in your current branch (safe to delete).

```bash
git branch --merged    # safe to delete
git branch --no-merged # NOT safe to delete (contains unique work)
```

---

## Visual: Before and After Delete

**Before delete:**
```
main: A --- B --- C
feature:       D --- E [HEAD]
```

**After `git branch -d feature`:**
```
main: A --- B --- C
feature:       D --- E (pointer gone, commits still exist)

git reflog shows:
feature@{0}: branch deleted: moved from E
```

**After recovery:**
```
main: A --- B --- C
feature:       D --- E [HEAD]
```

## Test Yourself

**Scenario:** You deleted a branch that was ahead of main. You run `git branch --merged` and don't see it. How do you find it?

**Answer:** Run `git reflog` to see where the branch pointer was, or run `git fsck --lost-found` to find dangling commits that might be your branch's work.

---

**Next:** [PRs as a Solo Builder](./12-prs-solo.md)