# Front Desk System - Starter (Backend: NestJS, Frontend: Next.js)

This archive contains a minimal starter for the Front Desk System described to you.

Folders:
- backend/ (NestJS)
- frontend/ (Next.js + Tailwind)

Quick start (local):

1. Backend
   - cd backend
   - copy `.env.example` to `.env` and fill DB credentials
   - create database: `CREATE DATABASE frontdesk_db;`
   - npm install
   - npm run start:dev
   - backend runs on http://localhost:3001 (seeds a user)

2. Frontend
   - cd frontend
   - npm install
   - npm run dev
   - open http://localhost:3000/login

Seeded credentials: frontdesk / password123

Notes:
- This is a minimal starter. For production, set `synchronize:false` and use migrations.
- Add proper validation, error handling and UI polish as next steps.
