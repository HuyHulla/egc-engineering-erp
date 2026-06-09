# API SPEC V1 — Draft

## API Groups

```text
/auth
/users
/roles
/projects
/tasks
/equipment
/spare-parts
/stock-transactions
/attachments
/comments
/dashboard
```

## Example Endpoints

### Auth

```text
POST /api/auth/login
POST /api/auth/logout
GET  /api/auth/me
```

### Projects

```text
GET    /api/projects
POST   /api/projects
GET    /api/projects/{id}
PUT    /api/projects/{id}
DELETE /api/projects/{id}
```

### Tasks

```text
GET  /api/tasks
POST /api/tasks
GET  /api/tasks/{id}
PUT  /api/tasks/{id}
POST /api/tasks/{id}/updates
POST /api/tasks/{id}/verify
```

### Equipment

```text
GET  /api/equipment
POST /api/equipment
GET  /api/equipment/{id}
PUT  /api/equipment/{id}
GET  /api/equipment/{id}/history
GET  /api/equipment/{id}/spare-parts
```

### Spare Parts

```text
GET  /api/spare-parts
POST /api/spare-parts
GET  /api/spare-parts/{id}
PUT  /api/spare-parts/{id}
GET  /api/spare-parts/low-stock
```

### Stock Transactions

```text
POST /api/stock/in
POST /api/stock/out
GET  /api/stock/transactions
GET  /api/stock/balances
```
