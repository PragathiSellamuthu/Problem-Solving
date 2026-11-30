# Question 14 – Merging Parallel Work with a Merge Commit

## Solution

```bash
git switch main
git merge --no-ff -m "Merge feature/reports into main" feature/reports
git log --oneline --graph
```
