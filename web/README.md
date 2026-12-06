# Lumo Gestão — Web

Management dashboard built with Next.js, React, TypeScript and Tailwind CSS.

## Scope

Employee records, attendance, leave, private documents, recruitment, training, performance indicators, CSV reporting, company settings, notifications and Lumo AI.

## Local setup

Copy `.env.example` to `.env.local` and configure `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` for a test project. Never expose administrative or service-role keys.

```bash
npm ci
npm run dev
```

Open http://localhost:3000.

## Verification

```bash
npm run lint
npm run build
npm run start
```

## Structure

- `app/`: routes and pages
- `components/`: interface and feature modules
- `services/`: client-side integrations and business logic
- `lib/`: authentication, API access and utilities
- `mocks/`: synthetic demonstration data
- `adapters/`: application model mapping

Private documents are intended to use temporary signed URLs. Verify backend access policies before using real employee data. See [architecture and verification](../docs/ARCHITECTURE.md).
