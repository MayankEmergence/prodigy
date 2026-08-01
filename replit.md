# PRODiGY — Artist Management OS

A luxury artist management platform for booking agencies: a cinematic public website (roster, services, booking requests) plus a full admin ERP (dashboard, bookings pipeline, CRM, finance with GST/TDS, documents, calendar, inquiries). Currency is INR with en-IN formatting.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 5000)
- `pnpm --filter @workspace/prodigy run dev` — run the web frontend
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- Required env: `DATABASE_URL` — Postgres connection string

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- Frontend: React + Vite, wouter, TanStack Query, framer-motion, Recharts, shadcn/ui, Tailwind
- API: Express 5
- DB: PostgreSQL + Drizzle ORM
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec)
- Build: esbuild (CJS bundle)

## Where things live

- `lib/api-spec/openapi.yaml` — source of truth for the API contract (regenerate after edits)
- `lib/db/src/schema/` — Drizzle tables, one file per table, barrel in `index.ts`
- `artifacts/api-server/src/routes/` — Express routes: artists, organizers, bookings, finance (invoices+payments), leads, documents, misc (dashboard/calendar/activities/inquiries)
- `artifacts/prodigy/src/pages/public/` — cinematic public site (Home, Artists, ArtistDetail, Services, About, Contact, Book)
- `artifacts/prodigy/src/pages/admin/` — admin OS (Dashboard, Artists, ArtistDetail, Bookings, Organizers, Crm, Finance, Documents, Calendar, Inquiries)
- Brand logos: `attached_assets/Prodigy_1785586671650.jpg` (white on black), `attached_assets/Prodigy_Black_1785586671651.png` (black, transparent) — import via `@assets` alias

## Architecture decisions

- Finance math lives server-side: GST 18%, TDS 10%, agency commission 15%; invoice `netAmount = amount + GST − TDS`. Recording a payment auto-updates invoice status (paid / partially_paid).
- Booking status changes recompute artist `totalIncome`/`totalShows` (income = 85% of final fee on completed/settled) and organizer `totalBookings`/`totalSpend` — do not set these fields manually.
- Key events (booking transitions, payments, new leads/inquiries/documents) write rows to `activities`, which drives the dashboard "Recent Activity" feed.
- Calendar events are derived from bookings — there is no separate events table.
- Design language: near-black (#050505–#0A0A0A) luxury dark UI, Outfit (UI) + Instrument Serif (display), glassmorphism cards with 1px translucent borders. No emojis in UI.
