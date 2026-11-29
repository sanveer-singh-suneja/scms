# SCMS data flow diagrams

## Level 0 — system context

```mermaid
flowchart LR
    Student[Student]
    Staff[Sports staff]
    Admin[Administrator]
    SCMS((SCMS))
    Student -->|Registration, credentials, booking and cancellation requests| SCMS
    SCMS -->|QR identifier, catalog, booking status, notifications and history| Student
    Staff -->|Credentials, scanned identifiers, issue and return data| SCMS
    SCMS -->|Validation results, active queue, inventory and transaction status| Staff
    Admin -->|Credentials, inventory, slot, staff and fairness changes| SCMS
    SCMS -->|Inventory and booking reports, analytics and defaulter records| Admin
```

## Level 1 — application processes and data stores

### Access and reservation

```mermaid
flowchart LR
    S[Student]
    O[Sports staff and administrator]
    P1((1.0 Authenticate))
    P2((2.0 Manage reservations))
    D1[(D1 Accounts)]
    D2[(D2 Equipment and slots)]
    D3[(D3 Bookings and fairness)]
    D4[(D4 Loans, usage and defaulters)]
    S -->|Student registration or login| P1
    O -->|Staff or admin credentials| P1
    P1 <-->|Account records| D1
    P1 -->|JWT and role| S
    P1 -->|JWT and role| O
    S -->|Slot request or cancellation| P2
    P2 -->|Booking outcome and queue position| S
    D2 -->|Slot and capacity| P2
    P2 <-->|Booking record| D3
    D4 -->|Usage and defaulter state| P2
```

### Allocation and notices

```mermaid
flowchart LR
    A[Administrator]
    S[Student]
    P3((3.0 Allocate capacity))
    P6((6.0 Notify))
    D2[(D2 Equipment and slots)]
    D3[(D3 Bookings and fairness)]
    D4[(D4 Loans, usage and defaulters)]
    D5[(D5 Notifications)]
    A -->|Manual allocation request| P3
    P3 -->|Summary and slot status| A
    D2 <-->|Cutoff, capacity and slot state| P3
    D3 <-->|Requests, settings and allocation results| P3
    D4 -->|Completed return history| P3
    P3 -->|Confirmation or waitlist event| P6
    D4 -->|Due and overdue loan records| P6
    P6 <-->|In-app notification records| D5
    P6 -->|Outcomes, reminders and alerts| S
```

### Equipment custody and oversight

```mermaid
flowchart LR
    T[Sports staff]
    A[Administrator]
    P4((4.0 Issue and return))
    P5((5.0 Administer and report))
    D1[(D1 Accounts)]
    D2[(D2 Equipment and slots)]
    D3[(D3 Bookings and fairness)]
    D4[(D4 Loans, usage and defaulters)]
    T -->|QR identifiers and handover data| P4
    P4 -->|Validation, queue and loan status| T
    D1 -->|Student identity| P4
    P4 <-->|Matching item and state| D2
    P4 <-->|Booking and completion state| D3
    P4 <-->|Loans, returns and usage| D4
    A -->|Inventory, slot, policy and staff updates| P5
    P5 -->|Admin reports and analytics| A
    P5 -->|Staff account changes| D1
    P5 <-->|Equipment and slot data| D2
    P5 <-->|Booking and fairness data| D3
    D4 -->|Transaction and defaulter data| P5
```

The cutoff signal comes from the in-process scheduler. The notification process also receives booking and return events. Store numbers identify the same logical groups across the views. The [context JPEG](level-0.jpeg) and [level-one JPEG](level-1.jpeg) are early proposal views.

Code references include the [routers](../../../code/backend/app/routers/), [scheduler](../../../code/backend/app/jobs/scheduler.py), [services](../../../code/backend/app/services/), and [migration](../../../code/backend/alembic/versions/975289ecdbd1_initial_schema.py).
