# TUK Frontier Hackathon Platform

Web application for the TUK Frontier Hackathon built with React, TypeScript, Vite, and Supabase.

## Setup

1. **Install dependencies**
   ```bash
   npm install
   ```

2. **Configure environment variables**
   Copy `.env.example` to `.env` and fill in your own Supabase project credentials:
   ```bash
   cp .env.example .env
   ```
   - `VITE_SUPABASE_URL` — Your Supabase project URL
   - `VITE_SUPABASE_ANON_KEY` — Your Supabase public anon key

3. **Set up Supabase database**
   In your Supabase SQL Editor, run `supabase/schema.sql` followed by the migrations in `supabase/` (`migration_1.sql` through `migration_15.sql`).

4. **Run locally**
   ```bash
   npm run dev
   ```

5. **Build for production**
   ```bash
   npm run build
   ```
