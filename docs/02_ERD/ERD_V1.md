# ERD V1 — Engineering ERP Phase 1

## Database Groups

1. User & Permission
2. Master Data
3. Work Management
4. Equipment
5. Spare Part / Inventory
6. Attachment / Comment / Audit Log

## Main Tables

### User & Permission

```text
users
roles
permissions
user_roles
role_permissions
```

### Work Management

```text
projects
tasks
task_assignments
subtasks
task_updates
task_equipment
```

### Equipment

```text
equipment
equipment_documents
equipment_spare_parts
```

### Spare Part / Inventory

```text
spare_parts
stock_locations
inventory_balances
stock_transactions
```

### Common

```text
attachments
comments
audit_logs
notifications
```

## Core Relationships

```text
Project 1 — N Task
Task N — N Equipment through task_equipment
Equipment N — N Spare Part through equipment_spare_parts
Task 1 — N Stock Transaction
Spare Part 1 — N Stock Transaction
Equipment 1 — N Stock Transaction
```

## Mermaid ERD

```mermaid
erDiagram
    USERS ||--o{ USER_ROLES : has
    ROLES ||--o{ USER_ROLES : assigned
    ROLES ||--o{ ROLE_PERMISSIONS : has
    PERMISSIONS ||--o{ ROLE_PERMISSIONS : included

    PROJECTS ||--o{ TASKS : contains
    TASKS ||--o{ SUBTASKS : contains
    TASKS ||--o{ TASK_ASSIGNMENTS : assigned_to
    USERS ||--o{ TASK_ASSIGNMENTS : performs
    TASKS ||--o{ TASK_UPDATES : has
    TASKS ||--o{ TASK_EQUIPMENT : relates
    EQUIPMENT ||--o{ TASK_EQUIPMENT : linked_to

    EQUIPMENT ||--o{ EQUIPMENT_DOCUMENTS : has
    EQUIPMENT ||--o{ EQUIPMENT_SPARE_PARTS : uses
    SPARE_PARTS ||--o{ EQUIPMENT_SPARE_PARTS : linked_to

    SPARE_PARTS ||--o{ INVENTORY_BALANCES : has_stock
    STOCK_LOCATIONS ||--o{ INVENTORY_BALANCES : stores
    SPARE_PARTS ||--o{ STOCK_TRANSACTIONS : moved
    TASKS ||--o{ STOCK_TRANSACTIONS : related_task
    EQUIPMENT ||--o{ STOCK_TRANSACTIONS : related_equipment
```
