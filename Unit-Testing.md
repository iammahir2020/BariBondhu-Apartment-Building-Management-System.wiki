# 11. Unit Testing

## 11.1 Framework and setup

We use **Jest** with **React Testing Library**.

- **Services:** business rules live in `src/services/` as plain functions (see [[Architectural Pattern]]), so Jest
  tests them directly, without a browser or a running server.
- **API routes:** Drizzle connects to the database directly and skips Supabase's row-level security, so the role check
  in each API route is our access control. Every route is tested for every role (NFR-06).
- **Components:** React Testing Library renders components and checks what the user sees and can do.

## 11.2 Test cases
_What each test checks._

| Test | Feature | Kind | What it checks |
|---|---|---|---|
| | | Normal | |
| | | Boundary | |
| | | Invalid input | |
| | | Exception | |

## 11.3 Coverage report
_Screenshot._
