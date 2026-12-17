# Chapter 10: Mistake #9 - Detached HEAD State

## The Problem

You see this message:
```
Note: switching to 'abc1234'.
You are in 'detached HEAD' state.
```

You don't know what this means, and you're worried your work is lost.

**Real example:**
```bash
# You ran something like:
$ git checkout abc1234
# Now you see the warning above

# Or:
$ git log  # you check out an old commit to look at it
# Now you're in detached HEAD state
```

## Why It Hurts (or Doesn't)

**Good news:** This is usually harmless! It just means HEAD (your current position) isn't on a branch.

**Bad news:** Any commits you make in this state aren't on any branch, so they're easy to lose.

## The Safe Fix

### If You Made Commits in Detached HEAD (Oh no!)

**Step 1:** Note the commit hash of your work.

```bash
git log --oneline  # find your recent commits
```

**Step 2:** Create a branch pointing to that commit.

```bash
git branch recovered-branch  # or git checkout -b new-feature
```

**Step 3:** Switch back to a branch.

```bash
git checkout main
```

Now your commits are safe on the branch.

### If You Didn't Make Commits (Just Browsing)

**Step 1:** Switch back to your branch.

```bash
git checkout main  # or your feature branch
```

That's it! You were just looking, so there's nothing to recover.

## How to Avoid It

**Rule:** Only checkout branches, not individual commits (unless you know what you're doing).

**If you want to look at an old commit safely:**
```bash
git show abc1234  # just view it
# or
git checkout -b temp-view abc1234  # create a temporary branch
```

## The Git Concept

**HEAD is usually on a branch.** When you run `git checkout main`, HEAD points to `main`, and `main` points to a commit.

**In detached HEAD, HEAD points directly to a commit.** When you run `git checkout abc1234`, HEAD points to that commit, but no branch points to it.

**Any commits you make create orphan commits** - they exist but aren't on any branch, so they'll be garbage collected in 30 days.

---

## Visual: Normal vs Detached HEAD

**Normal (on branch):**
```
main: A --- B --- C [HEAD]
```

**Detached HEAD (on commit):**
```
main: A --- B
           \
            C [HEAD]
             \
              D (if you commit here, D is orphaned!)
```

**After creating branch:**
```
main: A --- B
           \
            C [HEAD] [recovered-branch]
             \
              D
```

## Test Yourself

**Scenario:** You created a commit in detached HEAD but forgot to note the hash. Now you've checked out main and don't see your commit. How do you find it?

**Answer:** Run `git reflog` - it will show the detached HEAD commits. Find your work and create a branch from it: `git branch my-work HEAD@{n}`.

---

**Next:** [Mistake #10: Deleted the Wrong Branch](./11-deleted-branch.md)