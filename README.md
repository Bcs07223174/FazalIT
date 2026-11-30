# FazalIT Lead Studio — independent repair version
This is a dependency-free Vercel-compatible reimplementation of the incomplete Lovable project, not a byte-for-byte export. Existing main branch is preserved. Original Lovable DB schema is included for reference. Do not run migration again on an existing database. 

## Verify locally
Node 22: npm run build; npm test. To run serverless endpoints locally: npx vercel dev.

## Backend
Create or connect a reachable Supabase project. Apply database/0000_fazalit_core.sql only if the database is fresh. Configure SUPABASE_URL, SUPABASE_PUBLISHABLE_KEY, SUPABASE_SERVICE_ROLE_KEY and RATE_LIMIT_SECRET in Vercel server environment (never commit .env). Create a user via trusted Supabase Auth admin UI, disable public signup and insert their UUID into public.user_roles with role admin. Verify RLS policies and auth settings. The existing Lovable Cloud URL/keys may not be usable outside Lovable; if not, provision your own project and migrate data with authorisation.

## Deployment checklist
Run build/tests; deploy branch preview; verify real lead and booking persistence, rate limits, admin login and non-admin rejection, mobile layout, and review legal copy and actual logo/founder/contact. All AI demos are scripted; live external services require credentials. English UI only in this version. No production launch until verified.