# Chapter 12: PRs as a Solo Builder

## The Problem

You're working alone, so you think "I don't need pull requests." But PRs (pull requests) are useful even for solo builders - they're like a self-review process.

**Real example:**
```bash
# You're tempted to do:
$ git push origin main
# ... commit directly to main and push

# But you should do:
$ git checkout -b feature-login
$ git push -u origin feature-login
$ # Create PR on GitHub
$ # Review your own work in the PR
$ # Merge when ready
```

## Why PRs Help Solo Builders

1. **Self-review:** GitHub's diff view makes it easier to spot mistakes
2. **Documentation:** PR descriptions document what you changed and why
3. **Safe testing:** You can test the PR branch before merging to main
4. **Branch protection:** GitHub can require tests pass before merging
5. **Backup:** The PR is a backup of your work in case something goes wrong

## How to Use PRs Solo (The 5-Step Process)

### Step 1: Always Work on Feature Branches

```bash
git checkout -b feature-name
# ... do your work ...
git commit -am "Work in progress"
git push -u origin feature-name
```

### Step 2: Create a PR (Even if You're the Only One)

On GitHub:
1. Go to your repository
2. Click "Compare & pull request"
3. Select your feature branch as the compare branch
4. Select main as the base branch

### Step 3: Write a PR Description (Even for Yourself)

Use this template:
```markdown
## What
What did you change?

## Why
Why did you make this change?

## How to Test
How can you verify this works?

## Related
Links to issues or other context
```

### Step 4: Review Your Own Work

Before merging:
1. Read your own description
2. Look at the diff - does it look right?
3. Run tests locally if you can
4. Check for obvious mistakes

### Step 5: Merge When Ready

Click "Merge pull request" when you're confident.

## Branch Protection (Even for Solo)

GitHub lets you protect main from direct pushes:

1. Go to Repository Settings > Branches
2. Add rule for main branch
3. Check "Require pull request reviews before merging"
4. Check "Include administrators" (if you want to enforce it for yourself)

This forces you to use PRs, which is good discipline.

## The Git Concept

**A PR is a request to merge one branch into another.** It's just a feature request with code. GitHub shows you:
- The diff (what changed)
- The commit history
- Any comments or reviews
- Test status

Even as a solo builder, this review process catches mistakes before they reach main.

---

## Test Yourself

**Scenario:** You created a PR, but then made more changes to the feature branch. Do you need to create a new PR?

**Answer:** No! The PR automatically updates when you push more commits to the feature branch. Just push your changes and they'll appear in the existing PR.

**Scenario:** You merged a PR, but now want to make more changes. Do you use the same branch?

**Answer:** No! Create a new branch for each feature. Delete the old branch after merging (or keep it for reference).

---

**Next:** [Glossary: Git Terms Explained Plain](./13-glossary.md)