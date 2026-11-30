# Question 10 – Fixing the Last Commit Before Pushing

## Git Commands

```bash
git add login.css
git commit --amend -m "Add login page"
git log --oneline
```

## Why Not to Amend Pushed Commits on a Shared Branch

Amending a commit replaces the original commit with a brand-new commit that has a different commit hash, rewriting the branch history. If the commit was already pushed to a shared branch, rewriting it causes the remote history to diverge from teammates' local copies and creates conflicts when pulling or force-pushing.
