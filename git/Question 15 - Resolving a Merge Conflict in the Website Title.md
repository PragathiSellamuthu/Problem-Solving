# Question 15 – Resolving a Merge Conflict in the Website Title

## Start Merge and List Conflicted Files

```bash
git merge feature/footer
git diff --name-only --diff-filter=U
```

## Resolved Conflicting Lines in `index.html`

```html
<title>TechSoft Student Portal</title>
```

## Mark as Resolved and Complete the Merge

```bash
git add index.html
git commit --no-edit
```
