# 6. Source Code Documentation Tool

## 6.1 Tool chosen and why

We use **TypeDoc**. It is built for TypeScript and reads the types straight from the code, so comments only need to
explain what a function does, not repeat its types.

We also looked at JSDoc, which is made for JavaScript; with TypeScript it makes you write each type twice. Compodoc is
made for Angular.

## 6.2 Installation and setup

- `npm run docs` builds an HTML site from the TSDoc comments.
- The output goes to `docs/api/`. It isn't committed, since anyone can rebuild it.
- The shadcn/ui code in `src/components/ui/` is left out, because it isn't ours to document.

## 6.3 Comment format and conventions

Every exported function gets a TSDoc comment:

- One sentence on what the function does.
- `@param` for each parameter, `@returns` for the result, and `@throws` for each error it can raise.
- No types in the comment. TypeDoc takes them from the code.

## 6.4 Sample documented code

```ts
/**
 * Marks a payment claim as verified and the linked bill as Paid.
 * @param claimId - ID of the payment claim.
 * @param managerId - ID of the manager checking it.
 * @returns The updated bill.
 * @throws If the claim was already verified or rejected.
 */
export async function verifyPaymentClaim(claimId: string, managerId: string): Promise<Bill> { ... }
```

## 6.5 Generated output
_Screenshots of the generated documentation._
