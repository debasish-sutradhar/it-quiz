# it-quiz — Personal IT Professional Website with Quiz Platform

Scaffold: Next.js (frontend) + Express (API) + Prisma (Postgres)  
Auth: Supabase Auth (hosted)  
Deploy: Vercel (frontend) + Render (API)

This repository contains a starter scaffold for Milestone #1:
- Project structure (frontend + api)
- Docker + docker-compose for local Postgres
- Prisma schema
- Supabase Auth integration (frontend + API)
- Basic admin routes
- CSV bulk-upload & preview demo
- GitHub Actions CI (tests & build) + optional Vercel deploy

Local dev (quick)
1. Copy .env.example to .env and fill in values.
2. Start Postgres locally:
   docker-compose up -d
3. Install and start services:
   - Frontend:
     cd frontend
     npm install
     npm run dev
   - API:
     cd api
     npm install
     npm run dev

Create repository on GitHub (if not already):
- Owner/repo: debasish-sutradhar/it-quiz

Secrets required on GitHub Actions / Render / Vercel:
- DATABASE_URL (Postgres connection string)
- SUPABASE_URL
- SUPABASE_ANON_KEY
- SUPABASE_SERVICE_ROLE_KEY
- NEXT_PUBLIC_SUPABASE_URL
- NEXT_PUBLIC_SUPABASE_ANON_KEY
- ADMINS (comma-separated admin emails)
- VERCEL_TOKEN
- VERCEL_PROJECT_ID
- RENDER_API_KEY

Next actions I will do once I have push access or you confirm the repo is up:
- push these scaffold files in a branch scaffold/initial and open a PR
- run Prisma migrate and add a seed script
- wire Supabase sign-in UI and server-side token checks
- persist CSV bulk upload into DB and add admin UI
- configure Render and Vercel deployment in CI (with secrets)