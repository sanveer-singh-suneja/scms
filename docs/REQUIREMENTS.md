# Software requirements specification

## Scope and problem

SCMS replaces the college sports counter's paper register and physical ID deposit with a shared equipment, reservation and loan record. The first delivery covers inventory, scarce equipment slots, QR identification, staff handovers and administrator oversight. Campus identity-provider integration and campus-wide production rollout remain out of the verified scope.

| ID | Requirement | Acceptance evidence |
| --- | --- | --- |
| FR-01 | Students can register and sign in. Staff and administrators sign in through the staff login route. Protected operations enforce the relevant authenticated role. | [Auth tests](../code/backend/tests/test_auth.py) and [role dependencies](../code/backend/app/core/dependencies.py) |
| FR-02 | Students can browse equipment and slots, request an open slot before cutoff, and inspect or cancel their own booking subject to eligibility and lifecycle rules. | [Booking tests](../code/backend/tests/test_bookings.py) |
| FR-03 | The system ranks eligible requests for a slot, confirms up to capacity, waitlists the remainder, and promotes the queue head when applicable. | [Fairness tests](../code/backend/tests/test_fairness.py) and [fairness policy](FAIRNESS_ALGORITHM.md) |
| FR-04 | Staff can validate student and equipment identifiers and issue the available matching item for a confirmed booking. Staff can record return condition, including damage. | [Transaction tests](../code/backend/tests/test_transactions.py) and [QR endpoints](../code/backend/app/routers/qr.py) |
| FR-05 | Administrators can manage inventory, slots, staff and fairness configuration, review bookings, transactions, analytics and defaulters, and run allocation manually. | [Dashboard tests](../code/web_dashboard/src/__tests__/) and [admin routers](../code/backend/app/routers/admin/) |
| FR-06 | Students can view loan history, booking outcomes and in-app notifications. Scheduled checks handle cutoff, overdue returns, reminders and no-shows. | [Student app](../code/flutter_app/lib/features/student/) and [scheduler](../code/backend/app/jobs/scheduler.py) |

## Quality and feasibility

- **Access control and data handling.** Use role-scoped JWT dependencies and stored password hashes. Demo data supports evaluation without student or institutional records. A live rollout requires an approved data-handling and access process.
- **Reproducibility.** The demo uses one migrated and seeded SQLite database and documented local launch commands. PostgreSQL is the configured standard backend, and production operation requires its own acceptance checks.
- **Operational feasibility.** Flutter serves the counter and student workflows, React serves administration, and both share FastAPI. Counter use requires a suitable device and camera permission. A camera-free evaluation path is available through the API.
- **Cost and schedule.** The local demonstration can use existing student hardware and open-source tooling. Hosting costs, service capacity and operational staffing remain unverified. The [Gantt chart](SCMS_Gantt_Chart.pdf) records schedule and evidence.
- **Verification scope.** Automated test suites and the [formal test record](SCMS_Test_Cases.pdf) provide acceptance evidence for selected flows. Availability, throughput and production support targets require stakeholder agreement.

The [design document](SYSTEM_DESIGN.md) maps requirements to the runtime components and deployment model.
