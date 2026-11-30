# Question 20 – Release Week: Feature Branch to Production

## Solution

```bash
# 1. Create and switch to feature/invoice, then commit invoice.c
git switch -c feature/invoice
git add invoice.c
git commit -m "Add invoice generation"

# 2. Fetch latest changes and merge origin/main into feature/invoice
git fetch origin
git merge origin/main

# 3. After resolving conflict in invoice.c (keeping both changes and removing conflict markers)
git add invoice.c
git commit --no-edit

# 4. Push feature/invoice to origin
git push -u origin feature/invoice

# 5. Switch to main, update it with origin/main, merge feature/invoice with a merge commit, and push main
git switch main
git merge --ff-only origin/main
git merge --no-ff feature/invoice
git push origin main

# 6. Delete feature/invoice locally and on origin
git branch -d feature/invoice
git push origin --delete feature/invoice
```
