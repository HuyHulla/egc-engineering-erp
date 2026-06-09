# AI Agent Instructions for EGC Engineering ERP

This repository is used with ChatGPT, Codex, and GitHub.

## Project Context

Build an Engineering ERP Phase 1 system for a two-piece aluminum can manufacturing plant.

Phase 1 modules:
- Work Management
- Equipment Master
- Spare Part Inventory

## Important Business Rules

1. Work Management is the central workflow.
2. Equipment is the machine master data center.
3. Spare Part is the technical inventory center.
4. A task can be linked to equipment.
5. A stock-out transaction can be linked to a task, equipment, and project.
6. Equipment history should be generated from linked tasks and stock transactions.
7. Do not create separate PM or Breakdown modules in Phase 1.
8. Use dropdown/master data instead of free text where possible.
9. Do not allow stock out greater than current stock unless an authorized override exists.
10. A task is officially complete only when status is Verified.

## Coding Agent Rules

- Work from GitHub Issues.
- Keep one pull request focused on one issue.
- Do not change business scope without approval.
- Add validation and tests for every important API.
- Update documentation when adding or changing behavior.
- Do not commit secrets, passwords, production database strings, or private files.

## Reference Documents

- `docs/01_URS/URS_V1.md`
- `docs/02_ERD/ERD_V1.md`
- `docs/04_UI_FORMS/FORM_DESIGN_V1.md`
- `docs/05_MASTER_DATA/`
