# GitHub Setup Guide

## Option A — Push this repository to a new GitHub repo

```bash
git clone egc-engineering-erp.git.bundle egc-engineering-erp
cd egc-engineering-erp
git remote add origin https://github.com/<your-org-or-user>/egc-engineering-erp.git
git push -u origin main
git checkout -b develop
git push -u origin develop
```

## Option B — Use the ZIP package

1. Extract `egc-engineering-erp-github-ready.zip`.
2. Create a new empty GitHub repository.
3. Run:

```bash
cd egc-engineering-erp
git init
git add .
git commit -m "Initial project scaffold"
git branch -M main
git remote add origin https://github.com/<your-org-or-user>/egc-engineering-erp.git
git push -u origin main
```

## Recommended GitHub Settings

### Branches

Create:

```text
main
develop
```

### Branch Protection for main

Enable:

```text
Require pull request before merging
Require approvals
Require status checks to pass
Block force push
```

### GitHub Project Columns

```text
Backlog
Ready
In Progress
In Review
Testing
Done
Blocked
```

### Milestones

```text
M1 — Requirement & Design
M2 — Database & Backend Core
M3 — Frontend Core
M4 — Integration & Testing
M5 — Prototype Release V0.1
```
