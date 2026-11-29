# Sports Complex Management System

**UCS503 Software Engineering Project · Academic year 2026–2027**

Thapar Institute of Engineering & Technology, Patiala

**Project guide** Dr. Jeelani Asif

SCMS digitizes equipment reservations, fair allocation and QR-based lending at the college sports complex. Students use Flutter to request a slot and track the outcome. Sports staff use Flutter to identify students and process handovers. Administrators use a React dashboard to manage equipment, slots, staff and allocation policy.

## Team

| Member | Roll number | Project responsibilities | Journal |
| --- | --- | --- | --- |
| Jaspreet Singh | 1024240025 | Team coordination, design and system integration | [Weekly journal](journals/1024240025-jaspreet/journal.md) |
| Sanveer Singh | 1024240026 | Backend, Flutter client, admin dashboard and team site | [Weekly journal](journals/1024240026-sanveer/journal.md) |
| Harshjot Singh | 1024240028 | Testing, documentation, planning and integration support | [Weekly journal](journals/1024240028-harshjot/journal.md) |

## Problem and objectives

The sports counter relies on physical student ID deposits and a paper register. Staff need a current record of equipment condition and availability. Students need a way to reserve scarce equipment and see whether their request was confirmed.

- Replace manual checkout and return records with traceable transactions.
- Allocate scarce slots using recent return history, recency and request time.
- Record equipment status, availability, due times, damage and overdue items in one system.
- Give students status and queue visibility and give administrators operational reports.

## Features and architecture

| Actor or layer | Technology and responsibilities |
| --- | --- |
| Student and staff clients | Flutter, Dart, Riverpod and Dio for booking, student QR, staff scans, issue and return |
| Admin dashboard | React, TypeScript, Vite and Axios for inventory, slots, bookings, staff, analytics and fairness controls |
| Shared API | FastAPI and Pydantic, JWT authorization, booking and transaction services, fairness scoring and APScheduler jobs |
| Data | SQLModel and Alembic with PostgreSQL as the standard backend and SQLite for local demonstrations |
| Public project site | Static GitHub Pages site with the project description and presentation archive |

Both clients call the same REST API. Its services update the relational inventory, booking, transaction and notification records. The [system design](docs/SYSTEM_DESIGN.md), [component diagram](docs/Diagrams/component/component.svg) and [deployment diagram](docs/Diagrams/deployment/deployment.svg) describe the runtime.

## Academic submission

| Material | Links |
| --- | --- |
| Proposal and requirements | [Proposal PDF](project-proposal/SCMS_Proposal.pdf), [editable LaTeX](project-proposal/SCMS_Proposal.tex), [requirements and feasibility](docs/REQUIREMENTS.md) |
| Prototype report | [Report PDF](project-report-prototype-stage/SCMS_Prototype_Report.pdf), [editable LaTeX](project-report-prototype-stage/SCMS_Prototype_Report.tex) |
| Final report | [Report PDF](project-report-final/SCMS_Final_Report.pdf), [editable LaTeX](project-report-final/SCMS_Final_Report.tex) |
| Presentations | [Proposal](project-proposal/presentations/proposal.pdf), [prototype](project-report-prototype-stage/presentations/prototype-review.pdf), [final](project-report-final/presentations/final-review.pdf), [all slide versions](docs/index.md#presentations) |
| Diagrams | [Complete diagram index](docs/Diagrams/README.md), [communication diagram PDF](docs/Diagrams/collaboration/SCMS_Collaboration_Diagram.pdf), [data flows](docs/Diagrams/data_flow/README.md) |
| Schedule | [Semester Gantt PDF](docs/SCMS_Gantt_Chart.pdf), [editable workbook and evidence](docs/SCMS_Gantt_Chart.xlsx) |
| Testing | [Formal test cases](docs/SCMS_Test_Cases.pdf), [verification record](docs/VERIFICATION.md) |

The [academic index](docs/index.md) also links the early design artifacts and preserved stage materials.

## Repository layout

```text
code/
  backend/                     FastAPI, migrations, demo seed and tests
  flutter_app/                 Student and staff client
  web_dashboard/               Administrative dashboard
  team_webpage/                Public site source
docs/
  Diagrams/                    Current diagrams, editable sources and early models
  planning/archive/            September schedule baseline
journals/
  1024240025-jaspreet/journal.md
  1024240026-sanveer/journal.md
  1024240028-harshjot/journal.md
project-proposal/
project-report-prototype-stage/
project-report-final/
```

## Application screenshots

[Admin dashboard after the seeded demo](docs/screenshots/admin-dashboard.png) · [Equipment inventory](docs/screenshots/admin-inventory.png)

## Run the application

Use Python 3.12, Node.js and Flutter. From the repository root, open three PowerShell terminals.

1. [Migrate and seed SQLite, then launch FastAPI](docs/local-demo.md#start-the-api).
2. [Install dashboard packages and start React/Vite](docs/local-demo.md#start-the-clients).
3. [Run the Flutter web client](docs/local-demo.md#start-the-clients).

The [local demo guide](docs/local-demo.md) includes commands, seeded accounts, a camera-free walkthrough, build checks and database reset instructions. For PostgreSQL configuration, see the [backend guide](code/backend/README.md).

## Project status

The three application components are implemented and the local demo is reproducible. The journal drafts, production deployment and formal evaluation and submission dates await team confirmation. The [public project site](https://sanveer-singh-suneja.github.io/scms/) presents the academic project. Run the application locally for an evaluation demo.
