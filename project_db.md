# Room Booking Management System — MongoDB Documentation

## 1. Collection names and number of sample documents

| Collection name | Sample documents |
|---|---:|
| `users` | 7 |
| `bookings` | 13 |
| `audit_logs` | 61 |
| `workflow_config` | 1 |
| `counters` | 1 |
| `revoked_tokens` | 0 |

## 2. Collection names and why they exist

| Collection name | Why it exists |
|---|---|
| `users` | Stores registered accounts, login details, password hashes and roles (`USER` or `ADMIN`). |
| `bookings` | Stores room-booking details, including the user who made the booking, room, booking date, time slot and booking status. |
| `audit_logs` | Records important activities such as booking creation, approval/rejection, settings changes and failed logins. |
| `workflow_config` | Stores shared application settings and workflow rules, including SLA hours. |
| `counters` | Stores sequence values used to generate unique booking numbers. |
| `revoked_tokens` | Stores invalidated JWTs so revoked tokens cannot be reused before expiry.|

## 3. ER diagram

```mermaid
erDiagram
    USERS ||--o{ BOOKINGS : creates
    USERS ||--o{ BOOKINGS : reviews
    USERS ||--o{ BOOKINGS : decides
    USERS ||--o{ AUDIT_LOGS : performs
    BOOKINGS ||--o{ AUDIT_LOGS : has_audit_entries
    USERS ||--o{ REVOKED_TOKENS : owns
    USERS ||--o{ WORKFLOW_CONFIG : updates
    WORKFLOW_CONFIG ||--o{ BOOKINGS : supplies_SLA_value
    COUNTERS ||--o{ BOOKINGS : generates_booking_numbers

    USERS {
        ObjectId _id PK
        string name
        string email
        string passwordHash
        string role
        string status
    }
    BOOKINGS {
        ObjectId _id PK
        string bookingNo
        Object createdBy
        Object assignedReviewer
        Object sla
        Object decision
        Array history
    }
    AUDIT_LOGS {
        ObjectId _id PK
        Object actor
        string entityType
        string entityId
    }
    WORKFLOW_CONFIG {
        ObjectId _id PK
        number slaHours
        Object workflowRules
        Object updatedBy
    }
    COUNTERS {
        ObjectId _id PK
        number year
        number seq
    }
    REVOKED_TOKENS {
        ObjectId _id PK
        ObjectId userId FK
        string token
        date expiresAt
    }
```

## 4. Relationships — 9 essential relationships

Cardinality: `1:M` means one-to-many.

| No. | Relationship | Type | Field / implementation | Meaning |
|---:|---|---|---|---|
| 1 | Users → Bookings (creator) | 1:M | `bookings.createdBy.userId` | One user can create many bookings; each booking has one creator. |
| 2 | Users → Bookings (reviewer) | 1:M | `bookings.assignedReviewer.userId` | One reviewer can be assigned to many bookings; a booking may have zero or one assigned reviewer. |
| 3 | Users → Bookings (decider) | 1:M | `bookings.decision.by.userId` | One user can decide many bookings; a booking may have zero or one decision-maker. |
| 4 | Users → Audit logs | 1:M | `audit_logs.actor.userId` | One user can perform many logged activities; an audit entry may also represent a system action. |
| 5 | Bookings → Audit logs | 1:M | `audit_logs.entityType` + `entityId` | A booking can have many audit entries. The entity fields identify which record an audit entry refers to. |
| 6 | Users → Revoked tokens | 1:M | `revoked_tokens.userId` | One user can have many revoked tokens; each revoked token belongs to a user. |
| 7 | Users → Workflow settings | 1:M (normally one settings document) | `workflow_config.updatedBy.userId` | Records the user who last updated the workflow settings. |
| 8 | Workflow settings → Bookings | 1:M (copied value) | `workflow_config.slaHours` → `bookings.sla.dueAt` | The configured SLA duration is used to calculate a booking's due date when it is submitted. The due date is stored in the booking. |
| 9 | Counter → Bookings | 1:M (generated value) | `counters.seq` → `bookings.bookingNo` | The counter generates unique booking numbers. The generated number is stored in the booking; it is not a foreign-key reference.|

