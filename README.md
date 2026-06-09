# EGC Engineering ERP

Engineering ERP Phase 1 for a two-piece aluminum can manufacturing plant.

## Phase 1 Scope

The first phase focuses on three core modules:

1. **Work Management**
   - Project, task, sub-task/checklist
   - Assignment, progress tracking, deadline, verification
   - Link tasks with equipment and spare parts

2. **Equipment Master**
   - Machine/equipment master data
   - Technical details, status, criticality
   - Equipment documents and task history

3. **Spare Part Inventory**
   - Spare part master data
   - Stock in, stock out, current balance
   - Min/max control, low-stock warning
   - Link spare parts with equipment and tasks

## Core Data Flow

```text
Project
→ Task
→ Equipment
→ Spare Part
→ Stock Transaction
→ Equipment History
→ Dashboard
```

## Repository Structure

```text
docs/          Requirement, ERD, API spec, UI form design, test case
backend/       Backend source code and tests
frontend/      Frontend source code and tests
database/      Migrations, seed data, ERD
deployment/    Docker, scripts, environment template
.github/       Issue templates, PR template, CI workflow
```

## Current Project Status

| Task | Description | Status |
|---|---|---|
| Task 1 | Confirm Phase 1 scope | DONE |
| Task 2 | Analyze technical work assignment flow | DONE |
| Task 3 | Analyze project/task management flow | DONE |
| Task 4 | Prepare Equipment Master V1 | DONE |
| Task 5 | Standardize Equipment and Spare Part codes | DONE |
| Task 6 | Design input forms | DONE |
| Task 7 | Complete URS V1 | DONE |
| Task 8 | Design overall ERD | DONE |
| Task 9 | Design User / Role / Permission detail | READY |

## Recommended Workflow

```text
Requirement → GitHub Issue → Codex implementation → Pull Request → Review → Test → Merge → Release
```

## Version Plan

| Version | Meaning |
|---|---|
| v0.1.0-alpha | First backend/database prototype |
| v0.1.0-beta | Internal test version |
| v0.1.0 | Phase 1 prototype release |
| v0.2.0 | Improvements after user feedback |
| v1.0.0 | Stable production release |
```
