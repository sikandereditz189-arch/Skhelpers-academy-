# SK HELPERS — Nursing Education & Testing Platform

This package provides the production **Supabase PostgreSQL schema, Row Level Security (RLS) policies, server-side auto-grading RPC**, and **React + TypeScript** configuration files for deploying SK HELPERS live.

## 1. Supabase Setup
1. Create a free project at [supabase.com](https://supabase.com).
2. Open **SQL Editor → New Query**.
3. Paste and run `supabase/schema.sql`. This creates all 17 tables, triggers, RLS policies, server-side `submit_and_grade_quiz` function, and seeds the 10 nursing subjects.
4. In **Authentication → Providers**, enable Email/Password sign-up (and optionally Email verification).
5. In **Storage**, create a bucket named `course-assets` (public read for thumbnails, admin-only write).

## 2. Secure Owner / Admin Account Setup
Public sign-ups always receive the `student` role via the `handle_new_user()` trigger. To promote your own account to **Owner / Admin**:
1. Register your email normally via the app's sign-up screen.
2. In Supabase **SQL Editor**, run:
   ```sql
   update public.profiles
   set role = 'admin'
   where email = 'your-admin-email@example.com';
   ```
3. Sign out and sign back in — you will now access the protected Owner Portal.

## 3. Local Development
```bash
npm install
cp .env.example .env.local
# Fill in VITE_SUPABASE_URL and VITE_SUPABASE_ANON_KEY
npm run dev
```

## 4. Deployment (Vercel / Netlify)
1. Push your project to GitHub.
2. Import into Vercel or Netlify.
3. Add environment variables `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`.
4. Build command: `npm run build` | Output directory: `dist`.

## Completed vs. Pending Checklist
- [x] Interactive dual-portal UI (Student Portal & 15-section Owner Portal)
- [x] Google Forms–style Quiz Builder, Practice Tests with negative marking, Question Bank, Course/Subject/Chapter CRUD
- [x] Full PostgreSQL schema, RLS policies, and server-side grading SQL function (`supabase/schema.sql`)
- [ ] Live Supabase Auth & real network DB calls (connect your own `.env.local` credentials when deploying outside preview)
