# ERD Mermaid

```mermaid
erDiagram
    USERS ||--o{ USER_ROLES : has
    ROLES ||--o{ USER_ROLES : assigned
    ROLES ||--o{ ROLE_PERMISSIONS : has
    PERMISSIONS ||--o{ ROLE_PERMISSIONS : included
    PROJECTS ||--o{ TASKS : contains
    TASKS ||--o{ SUBTASKS : contains
    TASKS ||--o{ TASK_EQUIPMENT : relates
    EQUIPMENT ||--o{ TASK_EQUIPMENT : linked_to
    EQUIPMENT ||--o{ EQUIPMENT_SPARE_PARTS : uses
    SPARE_PARTS ||--o{ EQUIPMENT_SPARE_PARTS : linked_to
    SPARE_PARTS ||--o{ INVENTORY_BALANCES : has_stock
    SPARE_PARTS ||--o{ STOCK_TRANSACTIONS : moved
    TASKS ||--o{ STOCK_TRANSACTIONS : related_task
    EQUIPMENT ||--o{ STOCK_TRANSACTIONS : related_equipment
```
