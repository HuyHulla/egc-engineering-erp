# Codex Prompt Examples

## Backend API Task

```text
You are working on the EGC Engineering ERP repository.

Task:
Implement CRUD API for the Equipment module.

Requirements:
- Follow docs/02_ERD/ERD_V1.md
- Validate required fields
- equipment_code must be unique
- Add list, detail, create, update, disable endpoints
- Add tests
- Update API documentation

Output:
- Create a feature branch
- Commit changes
- Open a pull request
```

## Frontend UI Task

```text
Task:
Build the Equipment Master UI.

Requirements:
- Equipment List with search and filters
- Equipment Detail with tabs: Overview, Technical Info, Task History, Spare Parts, Documents
- Create/Edit Equipment form based on docs/04_UI_FORMS/FORM_DESIGN_V1.md
- Add validation messages

Output:
- Pull request with screenshots or notes
```

## PR Review Task

```text
Review this pull request for:
- Missing validation
- Database relationship mistakes
- Security/permission issues
- Incomplete tests
- API response inconsistency
- Risk of breaking existing modules

Focus only on serious issues that should block merge.
```
