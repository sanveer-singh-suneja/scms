# Sports Complex Management System

SCMS manages equipment bookings, fair allocation, issue and return. The React dashboard serves administrators. The Flutter client serves students and sports staff. The public [team website](https://sanveer-singh-suneja.github.io/scms/) is hosted on GitHub Pages from the `gh-pages` branch. Run the application locally for the live demo.

## Run the prepared demo on this laptop

Open three PowerShell terminals at the repository root. This checkout already has the root Python virtual environment, dashboard packages and compiled Flutter web client. Use the setup sections below when starting from a fresh clone.

**Terminal 1.** Start the API with fresh demo data. Keep the terminal open. The timestamp gives each rehearsal a separate database.

```powershell
cd code/backend
$env:DATABASE_URL = "sqlite:///./scms-demo-$(Get-Date -Format yyyyMMdd-HHmmss).sqlite3"
$env:APP_ENV = 'demo'
$env:PYTHONUTF8 = '1'
..\..\venv\Scripts\python.exe -m alembic upgrade head
..\..\venv\Scripts\python.exe -m seed.demo_data
..\..\venv\Scripts\python.exe -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

**Terminal 2.** Start the [admin dashboard](http://localhost:5173).

```powershell
cd code/web_dashboard
npm.cmd run dev -- --port 5173 --strictPort
```

**Terminal 3.** Serve the built [student and staff app](http://localhost:5174).

```powershell
.\venv\Scripts\python.exe -m http.server 5174 --bind 127.0.0.1 --directory code/flutter_app/build/web
```

## Start the API

Use PowerShell from the repository root, with Python 3.12, Node.js and npm installed. The demo was verified with Python 3.12.5, Node.js 24.21.0, Flutter 3.50.1 and Dart 3.14.0. The demo uses a local SQLite file. For PostgreSQL, follow the [backend setup](code/backend/README.md).

```powershell
cd code/backend
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
$env:DATABASE_URL = 'sqlite:///./scms-demo.sqlite3'
$env:APP_ENV = 'demo'
$env:PYTHONUTF8 = '1'
.\.venv\Scripts\python.exe -m alembic upgrade head
.\.venv\Scripts\python.exe -m seed.demo_data
.\.venv\Scripts\python.exe -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

Keep this terminal open. [API health](http://127.0.0.1:8000/api/health) should show `{"status":"ok","service":"SCMS API"}`. The [interactive API](http://127.0.0.1:8000/docs) lists the request and response schemas.

## Start the clients

In a second PowerShell terminal, start the dashboard from the repository root. Open [the admin dashboard](http://localhost:5173). Vite forwards `/api` to the local backend by default.

```powershell
cd code/web_dashboard
npm.cmd ci
npm.cmd run dev -- --port 5173 --strictPort
```

In a third terminal from the root, start the student and staff app. Open [the Flutter client](http://localhost:5174). The fixed port is included in the API's default CORS settings. A phone camera scan requires camera permission. The API walkthrough below can stand in for a scan on a single laptop.

```powershell
cd code/flutter_app
flutter pub get
flutter run -d web-server --web-hostname localhost --web-port 5174 --dart-define=SCMS_API_URL=http://127.0.0.1:8000
```

| Account | Demo email | Demo password |
| --- | --- | --- |
| Dashboard admin | admin@scms.edu | admin123 |
| Sports staff | staff@scms.edu | staff123 |
| Returning student | arjun@college.edu | arjun123 |
| New student | riya@college.edu | riya123 |

## Demonstrate fair allocation and return

1. Seed a fresh database shortly before presenting. The seed creates five bats, four recent returns for Arjun and a one-place slot for Cricket Bat #1. Its booking window closes one hour after seeding. For a new rehearsal, stop the API, choose a new filename such as `scms-demo-2.sqlite3` in `DATABASE_URL`, then rerun migration, seed and server commands in that terminal.
2. In the Flutter client, sign in as Arjun, open **Equipment**, select **Cricket Bat #1** and book the available slot. Sign out and repeat as Riya. Both bookings should show **REQUESTED**.
3. In the dashboard, sign in as the admin, open **Slots** and run allocation on the seeded slot. Expect **1 confirmed** and **1 waitlisted**. Riya has no recent usage and wins the place. Arjun is first on the waitlist. Refresh each student's booking to see the outcome.
4. Display Riya's student QR and scan it from the staff client. Select **Issue Equipment** and confirm. Scan the student again, choose **Process Return**, then return the bat in **GOOD** condition. The dashboard's **Transactions** page shows **RETURNED**, and Riya's booking becomes **COMPLETED**.

### Camera-free handover

After allocation, open the interactive API. Execute `POST /api/auth/student/login` with Riya's email and password. Copy `data.token` into **Authorize**. Execute `GET /api/students/qr` and copy `data.qr_identifier`.

Execute `POST /api/auth/staff/login` with the staff credentials. Replace the bearer token under **Authorize** with the staff token. Use these operations in order, substituting the IDs returned by the API.

| Operation | Input | Evidence on screen |
| --- | --- | --- |
| POST /api/qr/validate/student | `{"token":"<Riya's qr_identifier>"}` | Riya's confirmed booking and its equipment ID |
| POST /api/qr/validate/equipment | `{"qr_code":"CRICKET-BAT-001"}` | The matching bat is AVAILABLE |
| POST /api/transactions/issue | Numeric `booking_id` and `equipment_id` from validation | ISSUED and a transaction ID |
| POST /api/transactions/{transaction_id}/return | `{"condition_on_return":"GOOD"}` | RETURNED |
| GET /api/equipment/{equipment_id} | The same bat ID | AVAILABLE again |

## Verify the build

Run each command from its component directory after installing dependencies.

| Component | Test | Build or start |
| --- | --- | --- |
| `code/backend` | `.\.venv\Scripts\python.exe -m pytest -q` | Uvicorn command above |
| `code/web_dashboard` | `npm.cmd run test:run` | `npm.cmd run build` |
| `code/flutter_app` | `flutter test` | `flutter build web --dart-define=SCMS_API_URL=http://127.0.0.1:8000` |

## Project artifacts

- [Eight diagrams and editable PlantUML sources](docs/uml/)
- [Test cases and run results](docs/test_cases/test_cases.pdf)
- [Commit-backed Gantt chart](docs/gantt/gantt_chart.pdf)
