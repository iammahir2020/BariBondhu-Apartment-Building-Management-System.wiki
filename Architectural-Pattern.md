# 4. Architectural Pattern

## 4.1 Pattern chosen

MVC with a service layer, built on Next.js 15 (App Router) with TypeScript.

## 4.2 Why it suits BariBondhu

Most of what BariBondhu does is move records through states. A bill goes Unpaid → Payment pending → Paid; a fault
ticket goes Reported → Assigned → In progress → Fixed → Closed. Models hold the records and their states, controllers
handle requests, and views show the result.

- Next.js already splits pages from API routes, so MVC fits it without extra structure.
- Business rules live in services as plain functions. Jest tests them without a browser, a server or a database.
- Every feature touches the same folders in the same order, so the first feature is a template for the rest. That
  matters for a team of five building fifteen features in two one-week sprints.

## 4.3 Alternatives considered

- **ECB (Entity-Control-Boundary):** matches our use case narratives, and our services already do the "control" job.
  The Next.js documentation talks in MVC terms, though, so MVC is easier for the team to follow.
- **CQRS:** meant for large systems with heavy reporting. One building with up to 200 flats doesn't need separate read
  and write models.

## 4.4 How the code follows it

The app lives in the `code/` folder of the repository.

| Part | Folder | Example in our code |
|---|---|---|
| Model | `src/models/` (one Drizzle table per file), migrations in `drizzle/` | `Profile.ts`, `LoginAttempt.ts`, `AuditLog.ts` |
| Service | `src/services/`: all business rules, as plain functions | `authService.ts` (log in, wrong-password limit) |
| Adapter | `src/lib/adapters/`: the database and Supabase versions of what a service needs | `authAdapters.ts` |
| Controller | `src/app/api/<resource>/route.ts` | `src/app/api/sessions/route.ts` |
| View | `src/app/<role>/.../page.tsx`, `src/components/` | `src/app/login/page.tsx`, `LoginForm.tsx` |
| Shared helpers | `src/lib/`: role check, permissions table, errors | `auth.ts`, `permissions.ts`, `errors.ts` |

Two rules keep the layers apart:

- **Pages only call API routes**, with `fetch` (through our `callApi` helper). We don't use server actions, and a page
  never touches the database.
- **A service never touches the database directly.** It takes small interfaces as parameters (a store, an email
  sender). The adapters are the real versions; tests pass fakes instead. This is the one addition we made to plain
  MVC, and it is why every business rule can be unit tested (see [[Unit Testing]]).

Every API route starts with the same line, the role check against the permissions table in the SDS design inputs
(NFR-06). Our smallest real route:

```ts
export async function GET(request: Request): Promise<Response> {
  try {
    const { actor } = await requireRole(request, 'viewOwnAccount');
    return Response.json({ id: actor.id, username: actor.username, role: actor.role });
  } catch (error) {
    return toErrorResponse(error);
  }
}
```

A resident logging in goes through every layer:

1. **View:** `LoginForm.tsx` sends the username and password to `POST /api/sessions`.
2. **Controller:** `src/app/api/sessions/route.ts` reads and checks the body, works out which browser is asking, and
   calls the service.
3. **Service:** `logIn()` in `authService.ts` applies the rules: a browser with 5 wrong passwords in a row waits
   15 minutes (BR-14), a deactivated account is refused, an unused temporary password expires after 7 days (NFR-04).
4. **Adapters and models:** `authAdapters.ts` signs in with Supabase Auth and reads the `profiles` and
   `login_attempts` tables through Drizzle.

The answer goes back the same way: either the user's home page, or an error with the SRS wording, which the page
shows as it is.

## 4.5 Diagram

How a request moves through the layers:

```mermaid
flowchart LR
  V["View<br/>src/app/&lt;role&gt;/ pages<br/>src/components/"] -->|fetch /api/...| C["Controller<br/>src/app/api/&lt;resource&gt;/route.ts"]
  C -->|requireRole first| P["Permissions<br/>src/lib/permissions.ts"]
  C -->|calls| S["Service<br/>src/services/<br/>business rules"]
  S -->|small interfaces| A["Adapters<br/>src/lib/adapters/"]
  A --> M["Models<br/>src/models/ (Drizzle)"]
  M --> DB[("Supabase PostgreSQL")]
  A --> AUTH["Supabase Auth"]
  T["Tests"] -.->|fakes instead of adapters| S
```

The packages and what depends on what:

```mermaid
flowchart TB
  subgraph view [View]
    pages["app/&lt;role&gt;/, app/login/ ..."]
    components["components/"]
  end
  subgraph controller [Controller]
    api["app/api/"]
    middleware["middleware.ts"]
  end
  subgraph service [Service]
    services["services/"]
  end
  subgraph model [Model]
    models["models/"]
    drizzle["drizzle/ (migrations)"]
  end
  subgraph lib [Shared helpers]
    auth["lib/auth.ts, lib/permissions.ts"]
    adapters["lib/adapters/"]
    errors["lib/errors.ts, lib/apiClient.ts"]
  end
  pages --> components
  components -->|callApi| api
  api --> auth
  api --> services
  api --> adapters
  middleware --> adapters
  services --> errors
  adapters --> models
  models --> drizzle
```
