# Question 6 – Push Rejected: Syncing with Teammates

## Solution

```bash
git fetch origin
git log main..origin/main --oneline
git merge origin/main
git push origin main
```
