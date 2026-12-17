# Git Recovery Manual for Solo Builders

A plain-English, step-by-step guide to fixing git mistakes, managing branches, and sending pull requests when you're working alone.

**By Asdale Dynamics, LLC** | [dylanasdale.github.io](https://dylanasdale.github.io)

---

## What This Is

This is a manual for solo developers who make git mistakes. Not for teams. Not for experts. For you - the self-taught programmer, the hobbyist, the beginner who works alone and needs clear, safe answers.

**You'll learn:**
- How to recover from the 10 most common git mistakes (without panic)
- How to create branches safely, even after you've already committed
- How to send pull requests as a solo builder (yes, it works)
- When to use each recovery command and why it's safe (or not)

**This is NOT:**
- A comprehensive git reference (there are other docs for that)
- A team collaboration guide (different rules apply)
- A theoretical primer (we learn by fixing things that broke)

---

## Why Solo Builders Need This

When you work alone, you don't have teammates to ask "hey, did I break something?" or "how do I undo this?" Git mistakes become personal emergencies. This manual gives you the exact steps to recover.

---

## MIT LICENSE

Copyright (c) 2026 Asdale Dynamics, LLC

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

---

## Quick Start: The 5 Commands Every Solo Builder Should Know

Don't read everything? Just want to fix something broken right now? Here are the 5 most useful recovery commands:

```bash
# 1. See what you've done (before you panic)
git log --oneline --graph --all --decorate

# 2. Unstage a file you staged by accident
git reset HEAD path/to/file.js

# 3. Undo the last commit but keep changes
git reset --soft HEAD~1

# 4. Create a branch from the current commit
git branch new-feature-branch

# 5. Move a commit from main to a new branch
git checkout -b new-branch-name && git reset --hard HEAD~1
```

**But please read the full manual.** These commands are powerful, and understanding when and why to use each one prevents more mistakes.

---

## How to Use This Guide

Each section follows the same pattern:

1. **The Problem** - What actually broke (with real examples)
2. **Why It Hurts** - Why this is worse than it seems
3. **The Safe Fix** - Step-by-step recovery
4. **How to Avoid It** - Prevention tips
5. **The Git Concept** - What you just learned about how git works

**Always run `git status` first** before trying any fix. It tells you the current state and often suggests the right command.

---

## Table of Contents

1. [The Git Safety Net: Before You Make Things Worse](docs/01-safety-net.md)
2. [Mistake #1: Committed to the Wrong Branch](docs/02-wrong-branch.md)
3. [Mistake #2: Forgot to Create a Branch](docs/03-no-branch.md)
4. [Mistake #3: Unstaged Changes You Need to Save](docs/04-unstaged.md)
5. [Mistake #4: Accidentally Committed Sensitive Data](docs/05-sensitive-data.md)
6. [Mistake #5: Broken PR from Main Branch](docs/06-broken-pr.md)
7. [Mistake #6: Lost Work After Reset](docs/07-lost-work.md)
8. [Mistake #7: Pushed a Mistake to Remote](docs/08-pushed-mistake.md)
9. [Mistake #8: Merged Something Wrong](docs/09-wrong-merge.md)
10. [Mistake #9: Detached HEAD State](docs/10-detached-head.md)
11. [Mistake #10: Deleted the Wrong Branch](docs/11-deleted-branch.md)
12. [PRs as a Solo Builder](docs/12-prs-solo.md)
13. [Glossary: Git Terms Explained Plain](docs/13-glossary.md)

---

## Resources

- [Git Official Documentation](https://git-scm.com/doc) - The complete reference
- [Pro Git Book](https://git-scm.com/book/en/v2) - Free comprehensive guide
- [Learn Git Branching](https://learngitbranching.js.org/) - Interactive visual tutor

---

## About the Author

**Dylan Asdale** is a registered nurse turned AI author and founder of ASDALE DYNAMICS, LLC (Indiana, formed Oct 2026). His book *The Massive AI Manual* and hub site [dylanasdale.github.io](https://dylanasdale.github.io) explain AI "like a friend would": plain English, step by step, never condescending.

LLC focus: beginner-friendly AI education, books and guides, and practical tools that the LLC can publish or sell.

---

**Still stuck?** Run `git status` and read its output. Git's built-in help is often better than random internet advice because it knows your exact state.