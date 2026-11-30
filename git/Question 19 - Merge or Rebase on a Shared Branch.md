# Question 19 – Merge or Rebase on a Shared Branch?

## Decision and Justification

Use **merge** to bring `main` into `feature/api`. Because `feature/api` has already been pushed to `origin` and is actively used by Arun and Kavya, rebasing would rewrite shared commits with new hashes and cause history divergence and conflicts for teammates. Merging preserves all existing shared commits and integrates `main` safely via a new merge commit.

## Git Commands

```bash
git fetch origin
git merge origin/main
git push origin feature/api
```
