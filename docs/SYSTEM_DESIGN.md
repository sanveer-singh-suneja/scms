# Software design document

## Runtime responsibilities

| Layer | Responsibility |
| --- | --- |
| Flutter and Dart | Student catalog, reservations, queue, QR identity, notifications and history. Staff scanning, queue, inventory, issue and return. |
| React, TypeScript and Vite | Administrative inventory, slots, allocation, bookings, staff, transactions, fairness, analytics and defaulters. |
| FastAPI and Pydantic | REST routing, request validation and JWT role checks. |
| Python services and APScheduler | Booking eligibility, ranking and capacity, waitlist promotion, issue/return, analytics, overdue tasks and reminders. |
| SQLModel and Alembic | Transactional persistence and schema migrations. PostgreSQL is the standard configuration. SQLite is used for the local demo. |
| GitHub Pages | Public academic team site. The local application runs separately. |

## Model and lifecycle

A slot references an equipment record and carries capacity and a cutoff. A booking associates a student, slot and equipment and tracks status, rank and queue position. A transaction associates a booking, student and equipment with issue and return staff, due time and outcome. Notifications are rows tied to students. The [ER diagram](Diagrams/er/er.svg) complements the [database migration](../code/backend/alembic/versions/975289ecdbd1_initial_schema.py).

A request starts in **REQUESTED**. At cutoff the scheduler moves an eligible slot to **PENDING_ALLOCATION**. An administrator can also trigger allocation from the dashboard. The engine confirms ranked requests up to the remaining capacity and waitlists the rest. A confirmed booking stays confirmed while a loan is issued and becomes **COMPLETED** on return. Cancellations and no-shows can free capacity for a waitlisted request. [Booking lifecycle](Diagrams/state/state.svg) · [Communication diagram](Diagrams/collaboration/SCMS_Collaboration_Diagram.pdf)

## Interfaces and deployment

Flutter calls the API using Dio. The React dashboard uses Axios. In the local setup, Vite proxies dashboard /api calls and the Flutter web origin calls the API with CORS. Backend and dashboard Dockerfiles are tracked. Production infrastructure, rollout and user acceptance are open confirmation items. [Component architecture](Diagrams/component/component.svg) · [Local deployment](Diagrams/deployment/deployment.svg) · [Representative API operations](API_CONTRACT.md)
