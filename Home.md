# JEAL — Student Activity Finder

A personalised web application that helps university students discover clubs and events that match their interests, register for activities, and connect with like-minded peers.

---

## Team members

| Name | Role |
|------|------|
| **Jokūbas Linkevičius** | Backend, database, recommendations engine |
| **Ernestas Vyšniauskas** | Frontend, UI/UX, React components |
| **Agnius Laurinaitis** | Frontend, API integration, onboarding flow |
| **Lukrecija Slaviniskaitė** | Frontend, design system, admin panel |

Repository: **https://github.com/jokubaslink/jeal-analysis**

---

## Technical task

### Problem

University students often miss out on clubs and events because there is no single, personalised place to discover them. Existing solutions are either generic notice boards or require students to already know what they are looking for.

### Goal

Build a full-stack web application that:

1. Lets students declare their interests once (onboarding quiz).
2. Surfaces ranked club and event recommendations driven by those interests.
3. Allows students to register for events (with capacity limits and automatic waitlisting), join clubs, and leave feedback.
4. Provides organisers with a QR-code attendance check-in system and an admin dashboard.
5. Shows privacy-safe "similar student" suggestions so users can find peers with overlapping interests.

### Architecture

```
Browser (React + Vite)
        │  HTTP / REST JSON
        ▼
FastAPI application  (Python 3.10+)
        │  SQLAlchemy ORM
        ▼
PostgreSQL database
```

**Frontend** — React 18, Vite, Tailwind CSS v4. Pages: Register / Login, Onboarding quiz, Main feed (recommendations), Clubs directory, Events directory, Club detail, Event detail, Dashboard (saved items, registered events, waitlisted events, feedback), Check-in, Admin (clubs, events, feedback, attendance).

**Backend** — FastAPI, Pydantic v2 for validation, Alembic for migrations, PostgreSQL via psycopg2 and SQLAlchemy.

**Recommendation algorithm** — Interest-based scoring:
- Clubs: `score = (exact interest matches × 3) + category interest count`
- Events: `score = (club exact matches × 3) + max(event category score, club category score)`
- Scores are multiplied by 1.25 / 0.75 depending on the user's participation preference (clubs / events / both).

**Similar users** — Cosine similarity on binary interest vectors; boosted by shared faculty (+0.1) and shared programme (+0.1), capped at 1.0.

**QR check-in** — HMAC-SHA256 signed tokens (URL-safe base64). The backend issues a token per event or per club activity session; the student scans the QR code; the backend verifies the signature and records the check-in.

**Auth** — Lightweight Bearer token scheme: after login the server returns the user's UUID, which the client sends as `Authorization: Bearer <uuid>` on every authenticated request.

### Tech stack summary

| Layer | Technology |
|-------|-----------|
| Frontend | React 18, Vite, Tailwind CSS v4 |
| Backend | Python 3.10+, FastAPI, Pydantic v2 |
| ORM / migrations | SQLAlchemy 2.x, Alembic |
| Database | PostgreSQL |
| Package management | pip (`requirements.txt`), npm (`package.json`) |

---

## Testing and results

### Manual API testing

All endpoints were tested interactively via the auto-generated FastAPI Swagger UI at **`http://127.0.0.1:8000/docs`**. Tested flows:

| Flow | Result |
|------|--------|
| Register new user with weak password | `422 Unprocessable Entity` — validation rejects it correctly |
| Register with valid strong password | `200 OK`, user created |
| Login with wrong password | `401 Unauthorized` |
| Login with correct credentials | `200 OK`, `user_id` returned |
| Select interests then call `/recommendations` | Clubs and events ranked; scores and explanation strings present |
| Register for an event at capacity | User placed on waitlist; position returned |
| Generate QR token and redeem it | Check-in recorded; second scan returns `already_checked_in: true` |
| Tamper with QR token payload | `400 Bad Request` — HMAC verification fails |
| Submit event feedback before event ends | `403 Forbidden` |
| Submit event feedback after event ends | `200 OK`, rating stored |
| Admin creates/updates/deletes club | All operations succeed with admin credentials |
| Non-admin calls admin endpoint | `403 Forbidden` |

### Frontend smoke-testing

Each page was exercised in the browser during development (Chrome and Firefox):

- Onboarding quiz → interests saved → recommendations appear on first login.
- Clubs feed scrolls with snap behaviour; joining/leaving a club updates member count live.
- Events page filters by category and city; capacity badge updates correctly.
- Dashboard shows registered events, waitlisted events with position, saved clubs, and submitted feedback.
- Admin panel creates a new event and it appears immediately in the feed.

### Known limitations

- No automated unit or integration test suite exists (time constraint).
- Auth uses the user's UUID as a Bearer token; suitable for a university prototype, not for production.
- Passwords are hashed with SHA-256; a production system should use bcrypt or Argon2.

---

## User documentation

### Prerequisites

- Python 3.10 or later
- Node.js 18 or later
- PostgreSQL running locally (default port 5432)

### 1. Clone and set up

```bash
git clone https://github.com/jokubaslink/jeal-analysis.git
cd jeal-analysis
```

### 2. Backend

```bash
# Create and activate a virtual environment
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate

# Install Python dependencies
pip install -r requirements.txt

# Point at your database (or keep the default)
export DATABASE_URL="postgresql+psycopg2://postgres:admin@127.0.0.1:5432/jeal_db"

# Apply migrations and seed data (clubs, events, interests, admin account)
python -m alembic upgrade head

# Start the API
python -m uvicorn backend.app.main:app --reload
# API runs at http://127.0.0.1:8000
# Swagger docs at http://127.0.0.1:8000/docs
```

### 3. Frontend

```bash
cd frontend
npm install
npm run dev
# App runs at http://localhost:5173
```

### 4. Default admin account

| Field | Value |
|-------|-------|
| Email | `admin@admin.com` |
| Password | `Admin123!` |

Log in with these credentials and open `/admin` to manage clubs, events, and view attendance and feedback data.

### Key pages at a glance

| URL | Description |
|-----|-------------|
| `/` | Login page |
| `/register` | Create account |
| `/onboarding` | Interest quiz (shown once after first login) |
| `/main` | Personalised recommendations feed |
| `/clubs` | Full club directory (TikTok-style scroll) |
| `/events` | Events browser with filters |
| `/clubs/:id` | Club detail, meeting schedule, members |
| `/events/:id` | Event detail, registration / waitlist |
| `/dashboard` | Saved items, registered events, feedback |
| `/checkin` | QR-code check-in scanner |
| `/admin` | Admin panel (admin accounts only) |

---

## Examples

### Register and get recommendations (curl)

```bash
# 1. Register
curl -s -X POST http://localhost:8000/register \
  -H "Content-Type: application/json" \
  -d '{"email":"student@uni.lt","password":"Study2024!","first_name":"Jonas","last_name":"Jonaitis","faculty":"Informatics","city":"Kaunas"}'
# → {"message":"Registration successful.","user_id":"<uuid>"}

# Save your UUID
USER_ID="<uuid from above>"

# 2. Browse interest categories
curl -s http://localhost:8000/interest-categories | python3 -m json.tool

# 3. Set interests (replace UUIDs with real ones from step 2)
curl -s -X PUT http://localhost:8000/users/$USER_ID/interests \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $USER_ID" \
  -d '{"items":[{"interest_id":"<interest-uuid>","level":"high"}]}'

# 4. Get recommendations
curl -s http://localhost:8000/recommendations \
  -H "Authorization: Bearer $USER_ID" | python3 -m json.tool
```

### Register for an event

```bash
# List events
curl -s http://localhost:8000/events | python3 -m json.tool

EVENT_ID="<event-uuid>"

# Register (auto-waitlists if full)
curl -s -X POST http://localhost:8000/events/$EVENT_ID/register \
  -H "Authorization: Bearer $USER_ID"
```

### Admin: create a new club

```bash
# Login as admin
ADMIN_ID=$(curl -s -X POST http://localhost:8000/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@admin.com","password":"Admin123!"}' | python3 -c "import sys,json; print(json.load(sys.stdin)['user_id'])")

curl -s -X POST http://localhost:8000/clubs \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $ADMIN_ID" \
  -d '{
    "name": "Robotics Club",
    "description": "Build and program robots together.",
    "city": "Kaunas",
    "meeting_weekday": 2,
    "meeting_start_time": "18:00",
    "meeting_end_time": "20:00"
  }'
```

### Recommendation response (example)

```json
{
  "clubs": [
    {
      "id": "...",
      "name": "KTU Robotics Club",
      "category_name": "STEM",
      "city": "Kaunas",
      "score": 9,
      "recommendation_explanation": "Recommended because it matches your Programming and Electronics interests."
    }
  ],
  "events": [
    {
      "id": "...",
      "title": "Hack4Vilnius 2026",
      "start_time": "2026-03-15T10:00:00",
      "city": "Vilnius",
      "capacity_status": "available",
      "score": 6,
      "recommendation_explanation": "Recommended because it fits your STEM interest area."
    }
  ]
}
```

---

## API reference summary

Full interactive docs: **`http://127.0.0.1:8000/docs`** (Swagger UI, available when the backend is running).

| Method | Path | Description |
|--------|------|-------------|
| POST | `/register` | Create account |
| POST | `/login` | Login, returns `user_id` |
| GET | `/me` | Current user profile |
| PATCH | `/users/{id}` | Update profile |
| GET/PUT | `/users/{id}/interests` | Get or replace user interests |
| GET | `/interest-categories` | List interest categories |
| GET | `/interests` | List interests (optional `category_id` filter) |
| GET | `/recommendations` | Ranked clubs + events for current user |
| GET/POST | `/clubs` | List clubs / create club |
| GET/PATCH/DELETE | `/clubs/{id}` | Club detail / update / delete |
| POST | `/clubs/{id}/join` | Join a club |
| DELETE | `/clubs/{id}/join` | Leave a club |
| GET | `/clubs/{id}/check-in-token` | Get QR token for club session |
| GET/POST | `/events` | List events / create event |
| GET/PATCH/DELETE | `/events/{id}` | Event detail / update / delete |
| POST | `/events/{id}/register` | Register (or waitlist) for an event |
| DELETE | `/events/{id}/register` | Cancel registration |
| POST | `/check-in` | Redeem a QR check-in token |
| GET | `/users/similar` | Privacy-safe similar student suggestions |
| GET | `/admin/feedback` | All feedback (admin only) |
| GET | `/admin/attendance` | Attendance overview (admin only) |
