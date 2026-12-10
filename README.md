# StudentOversikten

A student portal for events and part-time jobs. Students find and sign up for company events and browse job listings. Companies publish their own events and listings and manage who attends. Admins get an overview of users, events and listings.

**Django REST Framework** backend, **React 19 + Vite** frontend, role-based access for students, companies and admins, plus dark mode and multiple languages.

> Group project in **TDT4140 Software Engineering** at NTNU, spring 2026, built in Scrum sprints with a team of five.

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-5.2-092E20?logo=django&logoColor=white)
![DRF](https://img.shields.io/badge/Django_REST_Framework-3.16-A30000)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-7-646CFF?logo=vite&logoColor=white)
![i18next](https://img.shields.io/badge/i18n-Norwegian_%7C_Portuguese-26A69A?logo=i18next&logoColor=white)

<p align="center">
  <img src="docs/screenshots/events.jpg" alt="Events page" width="49%">
  <img src="docs/screenshots/events-dark.jpg" alt="Events page in dark mode" width="49%">
</p>
<p align="center">
  <img src="docs/screenshots/event-detail.jpg" alt="Event details with sign-up" width="32%">
  <img src="docs/screenshots/listings.jpg" alt="Job listings" width="32%">
  <img src="docs/screenshots/companies.jpg" alt="Companies" width="32%">
</p>

## Features

**For students**
- Browse events with search, category filter (social, career, workshop, sport, academic, party) and sorting
- Sign up for events with live capacity and a list of who's attending
- Browse job listings (full-time, part-time, internship, summer jobs) filtered by city
- Explore partner companies and their events and listings
- Profile page with your role and how many strikes you have

**For companies**
- Create and edit their own events and job listings, with image upload
- See everyone registered for their events
- Give **strikes** (0–3) to participants who don't show up

**For admins**
- Overview of all users, events and listings, and the strikes each user has received

**Everywhere**
- Light and dark theme
- Norwegian and Portuguese UI with `react-i18next`, switchable at runtime
- Seed command that fills the database with realistic test data

## Architecture

```mermaid
flowchart LR
    UI["React 19 SPA<br/>React Router · i18next"] -- "REST / JSON" --> API
    subgraph Django["Django 5.2"]
        API["DRF views<br/>role-based permissions"] --> M["Models<br/>Event · Listing · Company · Registration"]
    end
    M --> DB[("SQLite<br/>(PostgreSQL optional)")]
    API --> Media["Media storage<br/>event and company images"]
```

### API overview

| Endpoint | Purpose |
|---|---|
| `GET/POST /api/events/` | List events, or create one as a company |
| `GET/PUT /api/events/<id>/` | Event details, or edit as the owning company |
| `POST /api/events/<id>/register/` | Sign up for an event |
| `GET /api/events/<id>/participants/` | Who is attending |
| `PUT /api/events/<id>/registrations/<user>/dots/` | Company gives a participant strikes |
| `GET/POST /api/listing/` · `GET/PUT /api/listing/<id>/` | Job listings |
| `GET /api/companies/` · `GET /api/companies/<id>/` | Companies |
| `GET /api/admin/users/` | Admin overview of users and their strikes |
| `POST /api/auth/register/` · `POST /api/auth/login/` | Accounts |

## Getting started

Requires Python 3.10+ and Node.js 18+.

**Backend** (http://127.0.0.1:8000)

```bash
cd app/backend
python -m venv .venv
.venv/Scripts/activate          # macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py seed_db        # companies, events, listings and test users
python manage.py runserver
```

**Frontend** (http://localhost:5173)

```bash
cd app/frontend
npm install
npm run dev
```

The seed command creates test accounts. Companies log in with the company name in lower case and the password `test<name>123`, for example `equinor` / `testequinor123`.

For production, set `DJANGO_SECRET_KEY` and `DJANGO_DEBUG=false`. Set `USE_POSTGRES=true` and the `POSTGRES_*` variables to use PostgreSQL instead of SQLite.

## Testing

```bash
cd app/backend && python manage.py test tests events.test   # API, registration, permissions, serializers
cd app/frontend && npx vitest run                           # React components and pages
```

## How we worked

Scrum with sprint planning, issues for every user story, a feature branch per issue and pull requests with at least one code review before merging to `main`. Commit messages follow an `add:` / `fix:` / `doc:` convention.

## Team

[Henrik Christoffer Kran](https://github.com/henrikck), Amohan Kannan, Sindre Otterlei Navelsaker, Vilde Tveiten and Maria Victoria Fløstrand.
