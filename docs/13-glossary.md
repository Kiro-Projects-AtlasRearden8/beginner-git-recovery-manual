# Chapter 13: Glossary - Git Terms Explained Plain

## A

**Add** - `git add` tells git to track a file. Think "add to the list of things I want to save."

**Alias** - A shortcut command. Example: `git co` instead of `git checkout`.

**Append** - Add to the end. Git appends new commits to the history.

## B

**Branch** - A pointer to a commit. Think of it as a timeline. You can have multiple branches (main, feature, bugfix).

**Branch protection** - GitHub settings that prevent direct pushes to main, requiring PRs instead.

**Browse** - To look around without changing anything. `git browse` opens your repo in a browser.

## C

**Checkout** - `git checkout` switches branches or restores files. It's like "go to this version."

**Cherry-pick** - Take one specific commit and apply it to another branch. Like picking one apple from a tree.

**Clean** - `git clean` removes untracked files. Be careful - this deletes files permanently.

**Clone** - `git clone` copies a remote repo to your local machine.

**Commit** - `git commit` saves your staged changes as a permanent snapshot in history.

**Commit hash** - The unique ID for a commit (like `abc1234`). Git uses this to track commits.

**Config** - Settings that control how git works. `git config` changes them.

## D

**Detached HEAD** - When HEAD points directly to a commit instead of a branch. You can make commits, but they're not on any branch.

**Diff** - The differences between two versions of a file. `git diff` shows what changed.

**Directory** - A folder. Git tracks files inside directories.

## F

**Fetch** - `git fetch` downloads new commits from remote but doesn't merge them. Safe way to see what's new.

**File mode** - Whether a file is executable, read-only, etc. Git tracks this.

**Fork** - A copy of a repo on GitHub. Used for contributing to open source.

**Force push** - `git push --force` overwrites remote history. Dangerous - only use when you know what you're doing.

## G

**Garbage collection** - Git's cleanup process that removes old, unreachable objects. Runs automatically.

**Git** - The version control system. Tracks changes in your code over time.

**Gitignore** - A file (`.gitignore`) that tells git to ignore certain files (like secrets, dependencies).

## H

**HEAD** - A pointer to your current position in the repo. Usually points to the latest commit on your branch.

**Hash** - A unique identifier (like `abc1234`). Git uses hashes to identify commits, blobs, and trees.

**History** - The complete record of all commits in your repo. Git keeps this forever (unless you delete it).

## I

**Index** - The staging area. Files you've run `git add` on are here, waiting to be committed.

**Init** - `git init` creates a new git repo in the current directory.

**Integrate** - Merge changes from one branch into another.

## L

**Log** - `git log` shows the commit history. It's your timeline.

**Loop** - To repeat something. Git's reflog loops through history.

## M

**Main** - The default branch name in new git repos. Represents production-ready code.

**Merge** - `git merge` combines changes from one branch into another. Creates a merge commit.

**Master** - The old default branch name. New repos use `main` instead.

**Mixed** - A reset mode (`git reset --mixed`) that keeps your changes but unstages them.

## N

**Node** - In the git graph, a node is a commit.

**Non-interactive** - Git commands that don't ask for input. Good for scripts.

## O

**Object** - Git's internal data structure. Commits, blobs (files), and trees (directories) are all objects.

**Origin** - The default name for the remote repo you cloned from.

## P

**Patch** - A file showing differences. Git can apply patches to update code.

**Pull** - `git pull` fetches and merges in one step. It's `git fetch` + `git merge`.

**Push** - `git push` uploads your commits to a remote repo.

**Pull Request (PR)** - A request to merge changes. On GitHub, it's a web interface for code review.

## R

**Rebase** - `git rebase` moves or combines commits. It "replays" your commits on top of another branch.

**Reflog** - The reference log. Git's safety net that records where HEAD and branches have been.

**Remote** - A repo on another machine (like GitHub). Your local repo can push to and pull from remotes.

**Reset** - `git reset` moves the current branch pointer. Can be soft (keep changes), mixed (unstage), or hard (discard).

**Revert** - `git revert` creates a new commit that undoes changes. Safe way to undo public changes.

**Revoke** - To cancel access. GitHub can revoke personal access tokens.

## S

**Staging area** - Also called the index. Files you've run `git add` on are here, waiting to be committed.

**Stash** - `git stash` saves your uncommitted changes temporarily. Like a clipboard for your work.

**Status** - `git status` shows the current state of your working directory and staging area.

**Submodule** - A git repo inside another git repo. Used for dependencies.

## T

**Tag** - A marker for a specific commit. Used for releases (like `v1.0.0`).

**Tree** - Git's representation of a directory structure. Trees point to files and other trees.

**Trunk** - Old term for main branch. Not used much anymore.

## U

**Unstage** - Remove a file from the staging area. `git reset HEAD file.js`.

**Upstream** - The remote repo your local branch is tracking.

## V

**Verify** - Check that something is correct. Git has `git verify-commit` to check GPG signatures.

**Version** - A specific state of your code. Git tracks versions as commits.

## W

**Working directory** - Your actual files on disk. This is where you edit code.

**WIP** - "Work in progress." A commit that's not finished but you want to save.

## Z

**Zero** - Git uses zero SHA-1 hashes to represent "no value" in some contexts.

---

## Quick Reference: Most Important Commands

```bash
git status        # What's changed?
git log           # See history
git add .         # Stage all changes
git commit -m "Message"  # Save changes
git push          # Upload to remote
git pull          # Download from remote
git branch        # List branches
git checkout -b new-branch  # Create and switch to new branch
git merge branch-name       # Merge another branch
git stash         # Save uncommitted changes
git stash pop     # Restore stashed changes
git reset --hard HEAD~1     # Undo last commit (dangerous)
git reset --soft HEAD~1     # Undo last commit (keep changes)
```

---

**This is the end of the manual.** But your git journey is just beginning!

Remember: Git is designed to be safe. When you make a mistake, stop, breathe, and use `git status` and `git reflog` - they're your best friends.

For more help:
- [Git Official Documentation](https://git-scm.com/doc)
- [Pro Git Book](https://git-scm.com/book/en/v2)
- [Learn Git Branching](https://learngitbranching.js.org/)