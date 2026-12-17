# Chapter 5: Mistake #4 - Accidentally Committed Sensitive Data

## The Problem

You committed a file with secrets: passwords, API keys, AWS credentials, private keys, or other sensitive data. Now it's in your git history forever.

**Real example:**
```bash
# You added .env file by accident
$ echo "API_KEY=sk-1234567890abcdef" > .env
$ git add .env
$ git commit -m "Add environment config"
# Oh no! Now the API key is in git history
```

## Why It Hurts

1. **History is permanent:** Git keeps every commit forever
2. **Remote exposure:** If you push to GitHub, anyone can see it
3. **Even after deletion:** Simply deleting the file doesn't remove it from history
4. **Security risk:** If the key was valid, it could be exploited

## The Safe Fix

**STOP. Do not push if you haven't already.** If you pushed, assume the key is compromised and rotate it immediately (generate a new one).

### If You Haven't Pushed Yet (Good News!)

You can erase it completely from history:

**Step 1:** Remove the file from the commit.

```bash
git rm --cached path/to/file.js  # --cached keeps the file on disk
git commit --amend -m "Fix: remove sensitive file"
```

**Step 2:** Force overwrite your local history (since you haven't pushed).

```bash
git push --force-with-lease origin main  # if you had pushed before
```

Now the commit no longer exists, and the sensitive data is gone.

### If You've Already Pushed (Bad News, But Fixable)

You need to remove the file from history. This rewrites history, so **only do this if you're the only one using this repo** or coordinate with your team.

**Option A: BFG Repo-Cleaner (Recommended - Fastest)**

Download BFG: https://rtyley.github.io/bfg-repo-cleaner/

```bash
# Download and run
java -jar bfg.jar --delete-files .env your-repo.git

# Then clean up
git reflog expire --expire=now --all && git gc --prune=now --aggressive
git push --force
```

**Option B: git filter-branch (Built-in but slower)**

```bash
git filter-branch --force --index-filter \
'git rm --cached --ignore-unmatch path/to/file.js' \
--prune-empty --tag-name-filter cat -- --all

git push --force --all --tags
```

**Step 3:** Rotate your secrets!

No matter what you do, assume the key is compromised and generate a new one.

## How to Avoid It

**Build these habits:**
1. **Always have a `.gitignore`** - commit one to your repo
2. **Check before committing:** `git status` and `git diff --cached`
3. **Test your `.gitignore`:** `git check-ignore -v path/to/file`
4. **Use environment variables** - never commit secrets

**Standard `.gitignore` for most projects:**
```gitignore
# Environment files
.env
.env.local
.env.*.local

# IDE files
.vscode/
.idea/
*.swp
*.swo

# Node
node_modules/
npm-debug.log

# Python
__pycache__/
*.pyc
*.egg-info/
```

## The Git Concept

**Git tracks content, not files.** When you commit, git stores the file content. Even if you delete the file in a later commit, the old version still exists in history.

**`--cached` flag:** This tells git to remove the file from the staging area (and future commits) but keep it on your disk. Without it, `git rm` would delete the file from your filesystem too.

---

## Visual: Before and After

**Before (with sensitive data):**
```
Commit C: Add .env with API key
Commit B: Add more features
Commit A: Initial commit
```

**After `git commit --amend`:**
```
Commit C': Remove .env (new commit with same message)
Commit B: Add more features
Commit A: Initial commit
```

Commit C (with the secret) is gone from the history.

## Test Yourself

**Scenario:** You used BFG to remove a file, pushed, but someone else already pulled the old history. What do you do?

**Answer:** You have a distributed problem. That person still has the old history with the secret. You need to coordinate with them to reset their local repo, or assume the secret is out and rotate it.

**Scenario:** You committed a secret, pushed, then removed it with BFG. Is it truly gone?

**Answer:** No. The commit still exists in GitHub's backups for up to a year. If it was public, assume it's public forever. Always rotate secrets that were accidentally exposed.

---

**Next:** [Mistake #5: Broken PR from Main Branch](./06-broken-pr.md)