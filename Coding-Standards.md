# 5. Coding Standards and Guidelines

We use Next.js's built-in ESLint configs (`next/core-web-vitals` and `next/typescript`) with Prettier and TypeScript's
`strict` mode, plus a few team conventions. The configs ship with Next.js, so they fit our stack with no extra setup.
They catch real bugs, such as missing hook dependencies, `any` types and inputs without labels (`jsx-a11y` rules),
without drowning beginners in style errors.

We looked at the Airbnb style guide (too strict for beginners, and its config lags behind ESLint 9) and StandardJS
(clashes with Prettier).

## 5.1 Naming

- Component files are `PascalCase.tsx`; other files are `camelCase.ts`.
- Models and types are singular `PascalCase`. API routes are plural nouns.
- Branches are `<kind>/<first-name>-<short-name>`, lowercase with hyphens (see [[Git Usage]]).

```text
Good: LoginForm.tsx   authService.ts   type GuestPass   /api/sessions
Bad:  loginForm.tsx   AuthService.ts   type guestPasses /api/session
```

## 5.2 Formatting

Nobody formats code by hand. Prettier formats every file on save in VS Code, and again on commit, so everyone's code
looks the same and reviews only show real changes. Our settings (`code/.prettierrc.json`):

| Setting | Value | Why |
|---|---|---|
| Print width | 100 characters | Fits a laptop screen beside the browser |
| Indent | 2 spaces, no tabs | The usual for TypeScript and React |
| Quotes | Single quotes in TypeScript, double quotes in JSX attributes | Matches the Next.js examples |
| Trailing commas | Everywhere | A new line in a list changes one line in the diff, not two |
| Semicolons | Always | No surprises from automatic semicolon insertion |

```json
{
  "printWidth": 100,
  "tabWidth": 2,
  "useTabs": false,
  "singleQuote": true,
  "jsxSingleQuote": false,
  "trailingComma": "all",
  "semi": true,
  "endOfLine": "auto"
}
```

What it does to a line someone typed by hand:

```ts
// Before
const pass = {guestName: "Rafiq Hasan", guestCount: 3, startsAt, endsAt}

// After Prettier: single quotes, spaces inside braces, a semicolon,
// and a trailing comma once the object is split over several lines
const pass = { guestName: 'Rafiq Hasan', guestCount: 3, startsAt, endsAt };
```

## 5.3 Comments

- Every file starts with a header comment saying what the file is for, with `@author`, so anyone can see who wrote it.
- Every export gets a TSDoc comment: functions, classes, types, interfaces (including their methods) and constants.
  Functions describe each `@param`, the `@returns` value and every `@throws`. The team agreed on 20 Nov 2026 to cover
  every export, not only functions.
- Comments explain what and why. TypeDoc reads the types from the code, so we don't repeat them (see
  [[Source Code Documentation Tool]]).

```ts
/**
 * The audit log (NFR-27): who changed what, when, and the old and new values. Rows can only be added; a trigger in
 * the migrations refuses updates and deletes.
 *
 * @author Mahir Al Kamal
 */
```

## 5.4 Types and error handling

TypeScript runs in `strict` mode (plus `noUncheckedIndexedAccess`), and `any` is not allowed
(`@typescript-eslint/no-explicit-any` is an error). If a type is unknown, use `unknown` and narrow it:

```ts
// Bad
function readUsername(body: any) {
  return body.username;
}

// Good: our helper in src/lib/parse.ts (shortened)
export function requireString(body: UnknownObject, field: string, label: string): string {
  const raw = body[field];
  const value = typeof raw === 'string' ? raw.trim() : '';
  if (value === '') {
    throw new AppError('BAD_REQUEST', `Enter your ${label}.`);
  }
  return value;
}
```

Errors follow three rules, so every screen can show them the same way:

1. **A broken rule throws an `AppError`** (`src/lib/errors.ts`) with a code and a message the user can read. The
   message is copied from the SRS, for example "Wrong username or password." or "Use at least 8 characters."

   | Code | Status | Used when |
   |---|---|---|
   | `BAD_REQUEST` | 400 | Input is missing or breaks a rule |
   | `UNAUTHORIZED` | 401 | Nobody is logged in |
   | `FORBIDDEN` | 403 | The role may not do this, or the record belongs to another household |
   | `NOT_FOUND` | 404 | The record doesn't exist |
   | `CONFLICT` | 409 | A state change the state diagrams don't allow |
   | `TOO_MANY_REQUESTS` | 429 | The wrong-password limit (BR-14), with the seconds left |

2. **Every API route ends with the same `catch`:** `return toErrorResponse(error);`. It turns an `AppError` into
   `{ "error": { "code", "message" } }` with the right status. Anything else is logged on the server and answered with
   a plain "Something went wrong. Please try again.", so internal details never reach the browser.
3. **Pages show `error.message` as it is.** They never invent their own wording.

A function that can fail says so with `@throws` in its TSDoc comment, naming the status, for example
`@throws AppError 429 if the device must wait`.

## 5.5 File and folder structure

- Business rules go in `src/services/`, never in pages, components or API routes.
- Database and Supabase code goes in `src/lib/adapters/`; services receive it as parameters.
- Models in `src/models/`, API routes in `src/app/api/`, pages in `src/app/<role>/`.
- Tests sit next to the code they test: `authService.ts` and `authService.test.ts`.

```text
code/src/
├── app/
│   ├── api/guard/guest-passes/exit/route.ts    controller: role check, parse, call the service
│   └── guard/inside/page.tsx                   page: only calls the API
├── components/guestPasses/VisitorsInside.tsx   view
├── services/
│   ├── guestExitService.ts                     business rules, no database
│   └── guestExitService.test.ts                its tests, next to it
├── lib/adapters/guestVisitAdapters.ts          the database version of what the service needs
└── models/VisitExit.ts                         the table
```

A route wires them together, so the rule itself never imports the database:

```ts
import { databaseGuestExitStore } from '@/lib/adapters/guestVisitAdapters';
import { recordGuestExit } from '@/services/guestExitService';

const result = await recordGuestExit(databaseGuestExitStore(db), { passId, guardId: actor.id, guestsOut });
```

The full layout is in [[Architectural Pattern]].

## 5.6 Enforcement

| When | What runs |
|---|---|
| On save | VS Code formats the file with Prettier |
| On commit | A pre-commit hook (husky and lint-staged) runs ESLint and Prettier on the changed files |
| Before a pull request | `npm run lint`, `npm run typecheck`, `npm test` and `npm run docs` must all pass |
| On the pull request | GitHub Actions runs the same four checks, SonarCloud's quality gate must pass, and one teammate must approve before it merges into `main` |

The commit hook (`code/.husky/pre-commit`) and what it runs (`code/package.json`):

```sh
cd code
npx lint-staged
```

```json
"lint-staged": {
  "*.{ts,tsx}": ["eslint --fix", "prettier --write"],
  "*.{json,css,mjs}": "prettier --write"
}
```

The same rules are in `CONTRIBUTING.md`, the developer guide `code/README.md`, and `code/AGENTS.md` for anyone working
with an AI coding assistant.
