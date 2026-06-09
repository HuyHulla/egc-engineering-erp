# URS V1 — Engineering ERP Phase 1

## System Name

Engineering ERP V1

## Business Area

Engineering department of a two-piece aluminum can manufacturing plant.

## Phase 1 Scope

### In Scope

1. Work Management
   - Project management
   - Task management
   - Sub-task/checklist
   - Assignment, progress, deadline, verification
   - Task attachment and comments

2. Equipment
   - Equipment master list
   - Technical details
   - Equipment status
   - Criticality
   - Equipment documents
   - Equipment task history
   - Equipment-spare part relationship

3. Spare Part
   - Spare part master data
   - Stock in/out
   - Inventory balance
   - Min/max stock
   - Location
   - Link spare part to task/equipment/project

### Out of Scope for Phase 1

- Dedicated PM module
- Dedicated Breakdown module
- PLC/SCADA integration
- Automatic OEE
- Purchase request / purchase order
- Finance/accounting
- HR
- Native mobile app
- AI predictive maintenance
- Full enterprise ERP integration

## Main Users

- Admin
- Manager
- Leader / Supervisor
- Engineer
- Technician
- Warehouse

## Core Workflow

```text
Project → Task → Equipment → Spare Part → Stock Transaction → Equipment History → Dashboard
```

## Acceptance Summary

The prototype is accepted when users can:

- Create and manage projects/tasks
- Assign tasks and update progress
- Verify completed tasks
- Create and view equipment master data
- Link tasks to equipment
- Create and manage spare part master data
- Perform stock in/out
- View low-stock warnings
- View basic dashboards
