# SkillBridge

SkillBridge is an educational platform for practicing biomedical engineering skills through guided simulations. The initial MVP focuses on a fictional infusion pump occlusion alarm scenario. It is not a real medical device maintenance system.

## Getting started

```sh
npm install
npm run dev
```

Create a production build with `npm run build` and preview it with `npm run preview`.
Run the simulation, assessment, report, portfolio, and authentication checks with `npm test` (Node.js 22.6 or newer is required for Node's built-in TypeScript stripping).

## Project structure

```text
src/
|-- assets/         Static assets
|-- components/ui/  Shared UI components
|-- contexts/       Authentication session context
|-- features/       Feature workflows
|   |-- auth/       Supabase sign-in, registration, password recovery, and route guards
|   |-- assessment/ Deterministic rubric, scoring engine, and session result storage
|   |-- portfolio/  Supabase data services and portfolio models
|   |-- reports/    Report builder, report metadata, and jsPDF export service
|   `-- simulation/ Deterministic scenario data, engine, storage, and React hook
|-- hooks/          Shared React hooks
|-- layouts/        Shared application layout
|-- lib/            Supabase client, database types, utilities, and demo data
|-- pages/          Dashboard, mission, assessment, progress, settings, and portfolio pages
|-- reports/        Educational report logic
|-- simulations/    Educational simulation scenarios
|-- types/          Shared TypeScript types
|-- App.tsx         Route definitions
|-- main.tsx        Application entry point
`-- styles.css      Global styles and responsive layout

`supabase/migrations/` contains the MVP schema, Row Level Security, and profile signup migrations. `tests/` contains Node.js checks for simulation transitions, assessment scoring, report assembly and multi-page PDF output, portfolio statistics, Supabase service request mocks, authentication, and migration policy markers. PDF files are generated in the browser with jsPDF from the submitted simulation and authoritative assessment result.
```

Supabase is available as the authenticated persistence backend. The client remains disabled until environment variables are supplied.

## Supabase setup

The frontend uses only the public Supabase anon/publishable key. Never put a service-role key in a `VITE_` variable.

1. Create a Supabase project.
2. Copy `.env.example` to `.env.local` and set `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` from the project's API settings.
3. Apply `supabase/migrations/20261201000100_skillbridge_mvp.sql` with the Supabase SQL editor or Supabase CLI.
4. Enable the Email Auth provider. Configure the project's Site URL and allow the app's local and deployed `/login?confirmed=1` and `/reset-password` redirect URLs in Supabase Auth URL settings. Email confirmation can be enabled in Supabase; when enabled, users must confirm before signing in.
5. Apply `supabase/migrations/20261202000100_profile_signup_full_name.sql` after the MVP schema migration so new profiles receive the signup name.
6. Restart the Vite dev server after changing environment variables.

## Deploy to Vercel

This is a Vite single-page application. Import the Git repository in Vercel with the project root as the Root Directory. Vercel detects Vite automatically; use `npm run build` as the Build Command and `dist` as the Output Directory. The root `vercel.json` rewrite sends browser-history routes back to `index.html`, so refreshing routes such as `/login` and `/portfolio` works.

Add these Environment Variables in Vercel for Production and Preview deployments:

- `VITE_SUPABASE_URL`
- `VITE_SUPABASE_ANON_KEY` (the public anon/publishable key only; never use a service-role key)

After the first deployment, add the deployed domain to Supabase Auth's Site URL and Redirect URLs. Include `<deployed-origin>/login?confirmed=1` and `<deployed-origin>/reset-password`. Configure custom SMTP in Supabase if confirmation emails must go to addresses outside the project team.

The app includes sign-in, registration, password recovery, password change, logout, and protected routes. With no Supabase credentials, the public auth pages explain that authentication is unavailable while the protected app remains usable in local demo mode. If only one environment variable is set, protected routes show a configuration error. Supabase-backed authentication, email delivery, and redirect configuration require your project credentials and have not been exercised in this repository. Until a configured project and authenticated session are available, simulation attempts and PDF reports remain in local browser demo mode.
