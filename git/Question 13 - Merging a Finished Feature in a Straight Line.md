# Question 13 – Merging a Finished Feature in a Straight Line

## Solution

```bash
git switch main
git merge --ff-only feature/search
git log --oneline --graph
```
