# ClinicCare - Public Showcase

ClinicCare is a modern clinic operations platform focused on dental workflows, patient coordination, and treatment planning.

This repository is presented as a public showcase of the product direction and architecture. Sensitive production details and private deployment assets are intentionally excluded.

## Showcase Focus

- TypeScript-first web portal built with Next.js
- Mobile workflow support for day-to-day clinic usage
- Smart treatment cost estimation and reminder workflows
- Inventory and appointment visibility for operational planning

## Key Features

- Treatment cost and insurance estimation
- Patient-facing portal experience
- Appointment and treatment management flows
- Medication-risk awareness for dental procedures
- Dashboard-style operational insights

## Tech Stack

- Frontend (Web): Next.js + TypeScript
- Frontend (Mobile): React Native (Expo)
- Backend API: FastAPI (Python)
- Data Layer: SQLite/PostgreSQL patterns

## Local Run

### Web (TypeScript)

```bash
cd frontend/web
npm install
npm run dev
```

### Mobile

```bash
cd frontend/mobile
npm install
npx expo start
```

### API

```bash
cd backend/api
pip install -r requirements.txt
python -m uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

## Why This Public Repo Exists

This public repo is meant for portfolio review, collaboration, and product walkthroughs.

Private infrastructure details, credentials, and sensitive business logic are not published here by design.
