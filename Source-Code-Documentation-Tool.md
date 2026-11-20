# 6. Source Code Documentation Tool

## 6.1 Tool chosen and why

We use **TypeDoc**. It is built for TypeScript and reads the types straight from the code, so comments only need to
explain what something does and why, not repeat its types.

We also looked at JSDoc, which is made for JavaScript; with TypeScript it makes you write each type twice. Compodoc is
made for Angular.

## 6.2 Installation and setup

TypeDoc is a development dependency of the app in `code/`, and its settings are in `code/typedoc.json`.

- `npm run docs` (in `code/`) builds an HTML site from the TSDoc comments into `docs/api/`. The output isn't committed,
  since anyone can rebuild it.
- It documents the models, services, shared helpers and components (`src/models`, `src/services`, `src/lib`,
  `src/components`). It leaves out the tests, the test helpers and the shadcn/ui code in `src/components/ui/`, which
  isn't ours to document.
- TypeDoc's `notDocumented` check is on, and its warnings count as errors. So if any export has no comment,
  `npm run docs` fails and names it. GitHub Actions runs `npm run docs` on every pull request, so an undocumented export
  can't be merged.

```json
{
  "entryPointStrategy": "expand",
  "entryPoints": ["src/models/index.ts", "src/services", "src/lib", "src/components"],
  "exclude": ["**/*.test.ts", "**/*.test.tsx", "**/test*.ts", "src/components/ui/**"],
  "out": "../docs/api",
  "validation": { "notExported": true, "invalidLink": true, "notDocumented": true },
  "requiredToBeDocumented": ["Enum", "Variable", "Function", "Class", "Interface", "TypeAlias"],
  "treatWarningsAsErrors": true
}
```

When we first turned the check on, it found nine interface methods in our services without comments. We documented
them before the first merge.

## 6.3 Comment format and conventions

- **Every file** starts with a header comment saying what it is for, with `@author`.
- **Every export** gets a TSDoc comment: functions, classes, types, interfaces (including their methods) and constants.
  The team agreed on 20 Nov 2026 to document every export, not only functions.
- **Functions** describe each `@param`, the `@returns` value, and every `@throws` with its status code.
- **Links:** `{@link attemptKey}` links to another documented item, and TypeDoc checks that the link is valid.
- **No types in comments.** TypeDoc takes them from the code.
- A type or constant only needs one line.

## 6.4 Sample documented code

A real function from `code/src/services/authService.ts`:

```ts
/**
 * Logs a user in by username. A key that is waiting is refused before the password is tried (BR-14). The password
 * is checked before the account's state, so that state is only revealed to someone who knows the password.
 * @param deps - Session auth, profile finder and wrong-password store.
 * @param input - Username and password as typed, and the key to count wrong passwords under ({@link attemptKey}).
 * @param now - The current time.
 * @returns The logged-in user's profile.
 * @throws AppError 429 with `retryAfterSeconds` if the key must wait, including after the 5th wrong password.
 * @throws AppError 401 with {@link WRONG_LOGIN_MESSAGE} if the username or password is wrong.
 * @throws AppError 403 if the account is deactivated or its temporary password has expired; the session is ended.
 */
export async function logIn(
  deps: LogInDeps,
  input: { username: string; password: string; attemptKey: string },
  now: Date = new Date(),
): Promise<Profile> { ... }
```

And the one-line comments on a constant and an interface method:

```ts
/** Wrong passwords in a row that start a wait (BR-14). */
export const MAX_WRONG_PASSWORDS = 5;

export interface LoginAttemptStore {
  /** Forgets the key, after a successful log-in. */
  clear(key: string): Promise<void>;
}
```

## 6.5 Generated output

The module list: every file of the app that is documented, with its header comment as the summary.

![TypeDoc module list](images/source-code-docs/typedoc-modules.png)

The page TypeDoc builds for `logIn()`: the signature with its types from the code, then the description, the
parameters and the errors it can throw, from the comment above.

![TypeDoc page for the logIn function](images/source-code-docs/typedoc-login-function.png)
