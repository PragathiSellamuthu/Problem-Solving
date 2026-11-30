# Question 8 – A Password Was Already Committed

## Git Commands

```bash
git rm --cached config.env
git commit -m "Stop tracking config.env"
git push origin main
```

## Why `.gitignore` Alone Did Not Stop Tracking

`.gitignore` only prevents untracked files from being staged and committed; it does not affect files that are already tracked in Git's index. Because `config.env` was committed previously, Git continues tracking modifications to it until it is explicitly removed from the index with `git rm --cached`.

## Recommended Action for the Exposed Password

Rahul should immediately rotate (revoke and replace) the exposed database password because the old credentials remain accessible in the repository's commit history on GitHub.
