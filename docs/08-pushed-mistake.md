# Chapter 8: Mistake #7 - Pushed a Mistake to Remote

## The Problem

You pushed a commit (or commits) to a remote repository (GitHub, GitLab, etc.) and now realize it's wrong. Maybe you pushed sensitive data, maybe you pushed incomplete work, maybe you just messed up.

**Real example:**
```bash
# You pushed a commit that breaks production
$ git push origin main
# Oh no! Now everyone has your broken code
```

## Why It Hurts

1. **Shared history:** Others may have pulled your mistake
2. **Production impact:** Broken code might be deployed
3. **Recovery is harder:** You can't just reset locally - you have to deal with remote
4. **Team coordination:** You might need to notify teammates

## The Safe Fix

### If You're the Only One Using This Branch (Solo Builder)

You can rewrite history on your branch, then force push.

**Step 1:** Fix the mistake locally.

```bash
# Option A: Reset back to good commit
git reset --hard HEAD~1  # or HEAD~2, etc.

# Option B: Amend the bad commit
git reset --soft HEAD~1  # keep changes staged
# ... fix the issue ...
git commit -m "Corrected commit message"
```

**Step 2:** Force push to update remote.

```bash
git push --force-with-lease origin main
```

**`--force-with-lease` is safer than `--force`.** It only works if no one else has pushed to the branch since you last fetched.

### If Others Might Have Pulled Your Mistake (Team Project)

**DO NOT rewrite history.** Instead, revert the bad commit.

**Step 1:** Create a revert commit.

```bash
git revert HEAD  # creates a new commit that undoes the bad commit
```

**Step 2:** Push the revert.

```bash
git push origin main
```

This keeps history intact (everyone's history still matches) but undoes the bad changes.

## How to Avoid It

**The pre-push checklist:**
1. [ ] Run tests locally: `npm test`, `pytest`, etc.
2. [ ] Review your commit: `git show`
3. [ ] Check what you're pushing: `git log origin/main..HEAD`
4. [ ] If main: make sure it's stable
5. [ ] If feature: make sure it's ready for review

**Best practice:** Always work on feature branches, not main.

## The Git Concept

**Force push = rewrite remote history.** When you `git push --force`, you're telling the remote: "Ignore what's here, use my version instead."

**`--force-with-lease` = conditional force push.** It checks if the remote branch is where you think it is. If someone else pushed in the meantime, the push fails (protecting their work).

**Revert = safe undo.** `git revert` creates a new commit that undoes changes, preserving history. It's the "undo" button that keeps the record.

---

## Visual: Force Push vs Revert

**Force Push (rewrite):**
```
Remote: A --- B --- C
Local:  A --- B           (reset to B)

git push --force-with-lease

Remote: A --- B           (C is gone!)
```

**Revert (safe undo):**
```
Remote: A --- B --- C
Local:  A --- B --- C --- C'  (C' undoes C)

git push

Remote: A --- B --- C --- C'  (both exist)
```

## Test Yourself

**Scenario:** You force pushed, but then realized someone else pushed to the branch. Your `--force-with-lease` succeeded, but now their work is gone. How do you recover?

**Answer:** Check `git reflog` on your machine to see where the branch was before your force push. Then you can cherry-pick their commits back. In the future, always `git fetch` before force pushing.

---

**Next:** [Mistake #8: Merged Something Wrong](./09-wrong-merge.md)