# Question 17 – Rebasing a Feature onto the Latest main

## Solution

```bash
git switch feature/profile
git rebase main
git log --oneline
git switch main
git merge --ff-only feature/profile
```
