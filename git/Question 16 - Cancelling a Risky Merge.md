# Question 16 – Cancelling a Risky Merge

## Solution

```bash
git diff --name-only --diff-filter=U
git merge --abort
git status
```
