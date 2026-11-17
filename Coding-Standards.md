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
Good: BillTable.tsx   billService.ts   type GuestPass   /api/bills
Bad:  billTable.tsx   BillService.ts   type guestPasses /api/bill
```

## 5.2 Formatting

Nobody formats code by hand. Prettier formats every file on save in VS Code, so everyone's code looks the same and
reviews only show real changes.

## 5.3 Comments

Every exported function gets a TSDoc comment with `@param`, `@returns` and `@throws`. The comment explains what the
function does; TypeDoc reads the types from the code (see [[Source Code Documentation Tool]]).

## 5.4 Types and error handling

TypeScript runs in `strict` mode, and `any` is not allowed (`@typescript-eslint/no-explicit-any`). If a type is
unknown, use `unknown` and narrow it:

```ts
// Bad
function parseClaim(body: any) {
  return body.amount;
}

// Good
function parseClaim(body: unknown): number {
  if (typeof body === 'object' && body !== null && 'amount' in body && typeof body.amount === 'number') {
    return body.amount;
  }
  throw new Error('Claim has no amount');
}
```

A function that can fail says so with `@throws` in its TSDoc comment.

## 5.5 File and folder structure

- Business rules go in `src/services/`, never in pages or API routes.
- Models in `src/models/`, API routes in `src/app/api/`, pages in `src/app/<role>/`. The full layout is in
  [[Architectural Pattern]].

## 5.6 Enforcement

| When | What runs |
|---|---|
| On save | VS Code formats the file with Prettier |
| On commit | A pre-commit hook (husky and lint-staged) runs ESLint and Prettier on the changed files |
| Before a pull request | `npm run lint` and `npx tsc --noEmit` must both pass |
| On the pull request | SonarCloud checks it, and one teammate must review and approve it before it merges into `main` |

The same rules, with the commit and pull request steps, are in `CONTRIBUTING.md` in the repository.
