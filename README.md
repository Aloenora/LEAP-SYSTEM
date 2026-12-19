# LEAP — Limkokwing Entrepreneurship Acceleration Platform

## LUCT Sierra Leone · Digital Internship Management System

---

![1797668213099](image/README/1797668213099.png)

## Quick Start (Windows)

### 1. Open a terminal in the project folder

```
c:\Users\LEGION\Desktop\desktop\semester 5\system analysis\leap
```

Right-click the folder in File Explorer → **Open in Terminal** (or open PowerShell and `cd` to that path).

---

### 2. Start the server

```powershell
pipenv run python manage.py runserver
```

Then open your browser and go to:

```
http://127.0.0.1:8000/
```

---

### 3. Stop the server

Press **Ctrl + C** in the terminal window.

---

## Login Credentials (Test Accounts)

Go to `http://127.0.0.1:8000/login/`

| Role                  | Tab to use       | Identifier             | Password        |
| --------------------- | ---------------- | ---------------------- | --------------- |
| **Student**     | Students & Staff | `905001234`          | `student123`  |
| **Coordinator** | Admin            | `coord@leap.test`    | `coord123`    |
| **Lecturer**    | Admin            | `lecturer@leap.test` | `lecturer123` |
| **Management**  | Admin            | `mgmt@leap.test`     | `mgmt123`     |
| **IT Admin**    | Admin            | `admin@leap.test`    | `leapdev123`  |

> **Students** use the **"Students & Staff"** tab and enter their SSO ID (not email).
> **All staff roles** use the **"Admin"** tab and enter their email address.

---

## Key Pages

| What                  | URL                                      |
| --------------------- | ---------------------------------------- |
| Public landing page   | http://127.0.0.1:8000/                   |
| Login                 | http://127.0.0.1:8000/login/             |
| Register new account  | http://127.0.0.1:8000/register/          |
| Student dashboard     | http://127.0.0.1:8000/dashboard/         |
| IT Admin dashboard    | http://127.0.0.1:8000/it-admin/          |
| Role approval queue   | http://127.0.0.1:8000/sysadmin-approval/ |
| Coordinator dashboard | http://127.0.0.1:8000/coordinator/       |
| Django admin (raw DB) | http://127.0.0.1:8000/sysadmin/          |

---

## How the Internship Workflow Works

```
Student registers → IT Admin approves staff accounts
        ↓
Student submits clearance documents
        ↓
Coordinator reviews clearance → Approves or rejects
        ↓
Student submits placement (host details)
        ↓
PDF request letter auto-generated → Coordinator signs
        ↓
Coordinator confirms host + sets start date
  → 12 logbook weeks auto-created
  → Field visits auto-scheduled
        ↓
Student writes daily logbook entries each week
        ↓
Student submits week → Magic link sent to supervisor
        ↓
Supervisor approves/returns via link (no login needed)
        ↓
At Week 6: D1 evaluation form sent to supervisor
At Week 12: D2 evaluation form sent to supervisor
        ↓
Student uploads final report
        ↓
Coordinator runs grading → Releases grades
        ↓
Passing students (≥50%) automatically become Alumni
```

---

## Role-by-Role Guide

### Student

1. Log in with your SSO ID on the **Students & Staff** tab
2. Go to **Clearance** → fill in your details → save
3. Wait for coordinator to approve
4. Go to **Placement** → enter host organisation and supervisor details
5. Wait for coordinator to sign and confirm
6. Go to **Logbook** → write daily entries each week → submit at week end
7. Supervisor receives a link to approve each week
8. Upload your final report when done
9. Check **Final Report** page for your grade

### Coordinator

1. Log in on the **Admin** tab
2. **Clearance queue** — approve or reject student clearance submissions
3. **Placements tab** — confirm placements (set start date → creates logbook)
4. **Letters tab** — sign request letters before they go to the host
5. **Compliance** — monitor overdue logbooks and silent supervisors
6. **Grading** (`/grading/`) — compute and release final grades

### Lecturer

1. Log in on the **Admin** tab
2. Go to **Visitations** — see your assigned field visits
3. Submit assessment score and observations after each visit

### IT Admin

1. Log in on the **Admin** tab
2. **Approval Queue** — activate pending Coordinator/Lecturer/Management accounts
3. **User Directory** — search and manage all users
4. **System Config** — create cohorts, set grading weights
5. **Audit Logs** — view all system activity

### Industry Supervisor (External — no account needed)

- Receives a **magic link** by email/SMS when a student submits a week
- Clicks the link → reviews entries → approves or returns
- No login, no password, no account required

---

## If Something Goes Wrong

### "No active cohort" message

Run:

```powershell
pipenv run python manage.py fix_cohort
```

### Need to reset the test student's clearance

```powershell
pipenv run python manage.py reset_student
```

### Seed a full test scenario (student + placement ready for coordinator)

```powershell
pipenv run python manage.py seed_test_placement
```

### Create all test accounts from scratch

```powershell
pipenv run python manage.py create_test_users
```

### Apply database migrations (after code updates)

```powershell
pipenv run python manage.py migrate
```

---

## Environment & Deployment Architecture

- **Python / Framework:** Python 3.13, Django 6.0 (`requirements.txt` is the canonical install manifest; `Pipfile` matches it).
- **Canonical Settings & Entrypoints:**
  - Development: `DJANGO_SETTINGS_MODULE=leap.settings.dev` (`python manage.py runserver` or `daphne leap.asgi:application`)
  - Production: `DJANGO_SETTINGS_MODULE=leap.settings.prod` (`gunicorn leap.wsgi:application` for HTTP, or `daphne leap.asgi:application` for HTTP + WebSockets)
  - Background worker (optional/Celery): `celery -A leap worker -l info`
- **Database:** SQLite (`db.sqlite3`) in dev; PostgreSQL 16 / Supabase PostgreSQL (`DATABASE_URL=postgresql://...?sslmode=require` in `.env` or environment) in production. Uses `psycopg` (v3) directly with `sslmode=require` for remote hosts and `prepare_threshold=None` (plus `DISABLE_SERVER_SIDE_CURSORS=True` on port `6543` transaction pooler). For migrations (`python manage.py migrate`), use the direct or session pooler connection (port `5432`).
- **Cache & Channels:** `LocMemCache` + `InMemoryChannelLayer` in dev; Redis (`REDIS_URL=redis://...`) required across workers in production (unless `ALLOW_SINGLE_WORKER_LOCAL_CACHE=True` is explicitly set for a single-worker deployment). Set `ENABLE_WEBSOCKETS=False` to run HTTP-only ASGI without Channels.
- **Static Files:** `python manage.py collectstatic` served via WhiteNoise (`CompressedManifestStaticFilesStorage`).
- **Private Media & Migration Plan:**
  - User uploads (`clearance/`, `letters/`, `reports/`, `career_fair/`) are served exclusively through authenticated, permission-checked `private_file` (`/files/<type>/<pk>/`).
  - Public `MEDIA_URL` is disabled (`""`) in `leap.settings.prod`.
  - To migrate existing local `media/` files to production without deleting student documents:
    1. Back up `media/` before deployment (`tar` / `robocopy` snapshot).
    2. For local private storage, copy `media/*` into the configured `MEDIA_ROOT` outside the web server root (`private_media/`).
    3. For S3/R2 (`STORAGE_BACKEND=s3` or `r2`), sync `media/` recursively to the private bucket (keeping ACL private) while keeping `FileField` relative paths intact (`clearance/...`, `letters/...`, `reports/...`).
- **Production Safety Checks:** `leap.settings.prod` refuses startup if `SECRET_KEY` is missing or a development placeholder, `DEBUG=True`, `ALLOWED_HOSTS` is unset/wildcard/localhost-only, secure cookies/HSTS/SSL redirect are disabled, `CSRF_TRUSTED_ORIGINS` is missing/non-HTTPS, or shared cache is unconfigured.
- **Email / SMS:** Console backend in dev; SMTP + Africa's Talking in production (`AT_USERNAME`, `AT_API_KEY`).
- **Registration Trust Policy:** Public Alumni self-registration is disabled (Alumni status is granted automatically on passing grade release via `StudentProfile.graduate()` or provisioned by IT Admin). In `UNIVERSITY_ADAPTER_MODE=CSV`, student registrations are verified against `RegistrarCSVRecord`; in `MANUAL` mode (default), new student and staff accounts remain `PENDING` until IT Admin approval.

---

## Project Structure

```
leap/
├── apps/
│   ├── accounts/       User model, login, registration, IT Admin views
│   ├── clearance/      Document upload, eligibility check
│   ├── cohorts/        Academic cohort management
│   ├── coordinator/    Coordinator dashboard views
│   ├── core/           Shared models, constants, utils, audit log
│   ├── grading/        Form E engine, grades, reports
│   ├── integrations/   SMS and email notification stubs
│   ├── logbook/        12-week logbook, daily entries
│   ├── messaging/      Message threads (HTMX polling)
│   ├── placements/     Host organisations, placements, letters
│   ├── supervisor/     Magic-link token system
│   └── visitations/    Field visit scheduling and assessment
├── templates/          All HTML templates
├── static/             Static assets (logo SVG)
├── leap/settings/      base.py, dev.py, prod.py
├── manage.py
└── db.sqlite3          Development database
```
