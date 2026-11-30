# Question 18 – Conflict in the Middle of a Rebase

## Resolved Conflicting Line in `pricing.c`

```c
#define DISCOUNT_RATE 15
```

## Mark Resolved and Continue the Rebase

```bash
git add pricing.c
git rebase --continue
```

## Cancel the Rebase Instead

```bash
git rebase --abort
```
