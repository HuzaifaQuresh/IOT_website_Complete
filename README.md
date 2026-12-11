# IOT_website_Complete

A complete end-to-end IoT solution website — a Vite + React + TypeScript app (package name `nexusiot`), with Supabase integration.

## What is in the repo

- `src/` — app source (`api/`, `components/`, `contexts/`, `hooks/`, `routes/`, `router.tsx`, `server.ts`)
- `server.js` — Node server entry point (`npm start` runs it)
- `supabase/` — Supabase configuration, plus `supabase_rbac_schema.sql` (role-based access schema)
- `docs/` — project docs
- `vite.config.ts`, `vercel.json`, `wrangler.jsonc` — Vite, Vercel and Cloudflare configuration
- `.env.example` — example environment variables (copy to `.env` and fill in your own Supabase values; do not commit `.env`)

## How to run

```bash
npm install
npm run dev
```

Other scripts in `package.json`: `npm run build` (Vite build), `npm start` (Node server), `npm run preview`, `npm run lint`.

Note: this repo shares the same package name and `src/` layout as `ecommerce_iot_website` and `ecommerce_business` — whether they are stages of one project or three separate ones was not verified from the file listings, so no claim is made here.
