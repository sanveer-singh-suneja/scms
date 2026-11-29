# Verification record

The checks below ran against the application source from SCMS main at the 29 November 2026 baseline. The documentation changes preserve the application entry points, dependency files and deployment configuration.

| Component | Result |
| --- | --- |
| FastAPI and SQLite | 27 pytest tests passed using Python 3.12.14. Alembic applied the migration to a fresh database, demo data seeded and Uvicorn served the health endpoint. |
| React administrative dashboard | 69 Vitest tests passed across 14 files. The TypeScript and Vite production build succeeded using Node.js 20.20.2. The browser signed in and displayed live dashboard and seeded inventory data. |
| Flutter student and staff client | 28 Flutter tests passed, including one placeholder. The JavaScript web build succeeded and its app shell loaded in Edge. Flutter 3.44.2 / Dart 3.12.2 required resolving seven dependency changes in a disposable checkout. The tracked lockfile remains intact. The WebAssembly dry run reported incompatibilities in the web secure-storage dependency. |
| Seeded equipment handover | Two students submitted requests for one slot. The staff token received HTTP 403 for admin allocation. Admin allocation confirmed the student with no previous returns and waitlisted the other in first place. Staff API calls verified both QR identifiers, issued the bat and processed a good-condition return. The transaction became RETURNED, the booking COMPLETED and the item AVAILABLE. |

The [formal test-case PDF](SCMS_Test_Cases.pdf) preserves the earlier rehearsal, including the browser role flows. The refreshed handover used API calls with seeded identifiers. Physical-camera use, campus PostgreSQL deployment, operational security and faculty acceptance were outside this verification.

The dashboard build produced an advisory for a large bundle. The baseline npm installation also reported 21 dependency audit findings. Dependency configuration remains at the project baseline.
