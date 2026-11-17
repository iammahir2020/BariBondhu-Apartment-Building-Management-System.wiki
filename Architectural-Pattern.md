# 4. Architectural Pattern

## 4.1 Pattern chosen

MVC with a service layer, built on Next.js 15 (App Router) with TypeScript.

## 4.2 Why it suits BariBondhu

Most of what BariBondhu does is move records through states. A bill goes Unpaid → Awaiting verification → Paid; a
fault ticket goes Reported → Assigned → Fixed → Closed. Models hold the records and their states, controllers handle
requests, and views show the result.

- Next.js already splits pages from API routes, so MVC fits it without extra structure.
- Business rules live in services as plain functions. Jest can test them without a browser or a running server.
- Every feature touches the same four folders, so the first feature becomes a template for the rest. That matters for
  a team of five building ten features in three weeks.

## 4.3 Alternatives considered

- **ECB (Entity-Control-Boundary):** matches our use case narratives, and our services already do the "control" job.
  The Next.js documentation talks in MVC terms, though, so MVC is easier for the team to follow.
- **CQRS:** meant for large systems with heavy reporting. One building with up to 200 flats doesn't need separate read
  and write models.

## 4.4 How the code follows it

| Part | Folder | Example |
|---|---|---|
| Model | `src/models/` (Drizzle tables and their types), migrations in `drizzle/` | `Bill.ts` |
| Service | `src/services/` | `billService.ts` |
| Controller | `src/app/api/<resource>/route.ts` | `src/app/api/bills/route.ts` |
| View | `src/app/<role>/.../page.tsx`, `src/components/` | `src/app/resident/bills/page.tsx` |

We use one pattern only: pages are React components that fetch from `/api/...` routes. We don't use server actions.

A resident opening their bill goes through every layer:

1. **View:** `src/app/resident/bills/page.tsx` calls `fetch('/api/bills')`.
2. **Controller:** `src/app/api/bills/route.ts` checks that the user is logged in and has the Resident role, using the
   permissions table in the SDS design inputs (NFR-06).
3. **Service:** `billService` loads the bills of the resident's own occupancy and applies the business rules (BR-02 to
   BR-09).
4. **Model:** `Bill` and its lines are read from PostgreSQL through Drizzle.

The JSON goes back the same way and the page shows it.

## 4.5 Diagram
