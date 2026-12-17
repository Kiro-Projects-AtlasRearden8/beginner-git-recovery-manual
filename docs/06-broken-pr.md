# Chapter 6: Mistake #5 - Broken PR from Main Branch

## The Problem

You created a pull request from `main` instead of a feature branch. Now your PR includes everything that's been merged to main, not just your feature.

**Real example:**
```bash
# You should have:
$ git checkout -b feature-login
# ... work on login feature ...
$ git push -u origin feature-login
# Then create PR from feature-login

# But you did:
$ git checkout main
$ git pull  # pulled in everyone else's work
$ git push -u origin main
# Created PR from main - includes 50 commits, not just yours
```

## Why It Hurts

1. **Review nightmare:** Reviewers have to look at 50 commits instead of your 3
2. **Merge conflicts:** Your PR will conflict with everything else
3. **Rollback risk:** If your PR breaks things, you might need to rollback everything
4. **Hard to undo:** GitHub doesn't let you "change the base" of an existing PR easily

## The Safe Fix

### Option A: Close the PR and Create a New One (Simplest)

**Step 1:** Close the existing PR (you can reopen it later if needed)

**Step 2:** Create a proper feature branch from main.

```bash
git checkout main
git pull  # make sure you have the latest
git checkout -b feature-login
```

**Step 3:** Cherry-pick your feature commits onto the new branch.

```bash
git log --oneline  # find your commit hashes
git cherry-pick abc1234  # your first commit
git cherry-pick def5678  # your second commit
# ... etc
```

**Step 4:** Push the new branch and create a new PR.

```bash
git push -u origin feature-login
```

### Option B: If Your Branch Already Exists

If you did create a branch but pointed it wrong, or if the branch exists but was based on old main:

**Step 1:** Rebase your branch onto latest main.

```bash
git checkout feature-login
git fetch origin main
git rebase origin/main
```

**Step 2:** Force push the rebased branch (this updates your PR's base).

```bash
git push --force-with-lease origin feature-login
```

Now the PR will show only the commits you added since the last main.

## How to Avoid It

**The PR checklist (before clicking "Create PR"):**
1. [ ] Am I on a feature branch, not main?
2. [ ] Does my branch name describe the work? (feature-login, fix-header-bug)
3. [ ] Have I pulled the latest main?
4. [ ] Have I reviewed the "Commits" tab to see what's included?

**Better:** Set up a default branch in your repo settings to prevent accidental pushes.

## The Git Concept

**PR base = branch comparison.** When you create a PR, GitHub compares two branches: the base (where you want to merge) and the head (what you're merging). If you select main as the head, you're asking to merge main into main, which includes everything.

**`git rebase`** takes your commits and "replays" them on top of another branch. It's like: "Take my changes from when I started, and apply them now on top of the latest main."

---

## Visual: Good PR vs Bad PR

**Good PR (from feature branch):**
```
main:    A --- B --- C
              \
feature:       D --- E --- F

PR shows: D, E, F (3 commits)
```

**Bad PR (from main):**
```
main:    A --- B --- C --- D --- E --- F
feature: A --- B --- C --- D --- E --- F  (same thing!)

PR shows: B, C, D, E, F (5 commits - everything since A)
```

## Test Yourself

**Scenario:** You created a PR from main, closed it, and now want to create a new one from a branch. But GitHub says "This branch is 50 commits ahead and 10 commits behind." What's happening?

**Answer:** Your local main is behind the remote main. Run `git fetch origin && git checkout main && git pull origin main` to update your local main, then create your feature branch from there.

---

**Next:** [Mistake #6: Lost Work After Reset](./07-lost-work.md)