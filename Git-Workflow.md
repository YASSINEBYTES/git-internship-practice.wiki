# Git Workflow

## Repository States

The working tree contains current files. The staging area
contains the proposed next snapshot. A commit records
that snapshot in repository history.

## Inspect Changes

```bash
git status
git diff
git diff --cached
```

- `git status` summarizes file states.
- `git diff` displays unstaged changes.
- `git diff --cached` displays staged changes.

## Branch Workflow

Create a branch, make a focused change,