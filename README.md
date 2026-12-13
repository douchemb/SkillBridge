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
