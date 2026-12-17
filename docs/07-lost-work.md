# Chapter 7: Mistake #6 - Lost Work After Reset

## The Problem

You ran `git reset` (or `git checkout`, `git rebase`, etc.) and now your work is "gone." You can't see your changes, your commits, your branch pointers. Panic!

**Real example:**
```bash
# You meant to do:
$ git reset --soft HEAD~1  # keep changes, just unstage

# But you did:
$ git reset --hard HEAD~1  # removes changes entirely
# Your work is now "lost"
```

## Why It Hurts

1. **Git says "reset" but doesn't delete** - the work is usually recoverable
2. **Hard to find:** Lost commits aren't in your normal view
3. **Scary:** Git doesn't show an obvious "here's your lost work" message

## The Safe Fix: The Reflog - Your Safety Net

Git's reflog (reference log) keeps track of where HEAD and branch pointers have been. It's your recovery tool.

### Step 1: Find Your Lost Work

```bash
git reflog
```

This shows a history of where HEAD has pointed:
```
abc1234 HEAD@{0}: reset: moving to HEAD~1
def5678 HEAD@{1}: commit: Add new feature
ghi9012 HEAD@{2}: commit: Fix bug
```

Look for your last known good commit (usually the one with your recent message).

### Step 2: Recover Your Work

**Option A: Reset back to the lost commit**

```bash
git reset --hard HEAD@{1}  # use the hash from reflog
```

**Option B: Create a branch at that point**

```bash
git branch recovered-branch HEAD@{1}
git checkout recovered-branch
```

**Option C: Cherry-pick specific commits**

```bash
git cherry-pick def5678  # the commit hash from reflog
```

## Alternative: If Reflog Doesn't Help

Git keeps objects (commits, blobs, trees) for 30 days by default, even if they're not reachable from any branch.

**Find unreachable commits:**

```bash
git fsck --lost-found
```

This shows dangling commits. You can then inspect them:

```bash
git show <commit-hash>
```

If you find your work, you can cherry-pick or create a branch from it.

## How to Avoid It

**The `--soft` vs `--hard` rule:**
- **`--soft`**: Moves HEAD, keeps staging area, keeps working directory (safest)
- **`--mixed`** (default): Moves HEAD, resets staging area, keeps working directory
- **`--hard`**: Moves HEAD, resets staging area, resets working directory (DANGEROUS)

**Rule of thumb:** Only use `--hard` when you're sure you want to lose changes. Use `--soft` or `--mixed` first.

**Always check `git status` after any reset command.**

## The Git Concept

**Reflog is temporary history.** Git's reflog keeps a 30-day record of where HEAD and branch pointers have been. It's separate from your commit history.

**Objects exist until garbage collection.** Even unreachable commits exist in `.git/objects/` for 30 days (configurable with `gc.reflogExpire`). They're just not visible in normal operations.

---

## Visual: Reflog in Action

**Before reset:**
```
HEAD -> main (def5678)
```

**After `git reset --hard HEAD~1`:**
```
HEAD -> main (abc1234)
```

**Reflog shows:**
```
def5678 HEAD@{0}: reset: moving to HEAD~1
abc1234 HEAD@{1}: commit: Previous commit
```

**Recovery with `git reset --hard HEAD@{1}`:**
```
HEAD -> main (def5678)  # back to where you were!
```

## Test Yourself

**Scenario:** You ran `git reset --hard` and your work is gone. You run `git reflog` but it only shows 10 entries. What do you do?

**Answer:** Use `git reflog expire --expire=now --all` to clear the reflog, then `git fsck --lost-found` to find dangling objects. Or check `.git/logs/HEAD` directly - the reflog file might have more entries.

---

**Next:** [Mistake #7: Pushed a Mistake to Remote](./08-pushed-mistake.md)