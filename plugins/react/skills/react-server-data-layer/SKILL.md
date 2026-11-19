---
name: react-server-data-layer
description: "Prisma in Next.js Server Components and Server Actions: client singleton, server-only boundary, service layer, RSC N+1, request vs data cache."
metadata:
  category: backend
  tags: [nextjs, prisma, server-components, server-actions, data-layer, orm]
user-invocable: false
---

# Next.js Server Data Layer

> Load `Use skill: stack-detect` first to determine the project stack. Transaction boundaries are `backend-transaction-patterns`; pool arithmetic is `backend-connection-pooling`; migration sequencing is `backend-db-migration`; authorization depth (ownership checks, IDOR) is `task-react-review-security`. This skill owns only what changes because the caller is a Server Component or Server Action.

## When to Use

- Reading or writing the database from a Server Component, Server Action, or Route Handler
- Reviewing that access, or assessing whether it can be reused by a second client
- Structuring persistence so a future non-web client can reuse it
- Diagnosing repeated identical queries across a rendered page, or a client bundle that pulled in the ORM

Examples are Prisma 7. Caching forks on one observable: `cacheComponents: true` set in `next.config` (Cache Components, `"use cache"`) or not (the previous model, `unstable_cache`).

## Rules

- The ORM client is a singleton created in one module that imports `server-only`. Never construct it per request, per component, or per action.
- **In development, cache the client on `globalThis`.** Hot module replacement re-evaluates modules on every edit, and a plain module-scope client leaks a new connection pool each time until the database refuses connections. A process-restart watcher (`tsx watch`, nodemon) is exempt: each restart is a fresh process, the guard is inert there, and its absence is not a finding.
- All database access lives under `src/server/`: the client in `src/server/db.ts`, queries and mutations in `src/server/<module>/`. Components, actions, and route handlers call those functions; none of them touch the ORM directly.
- Every exported service function is callable without a request context. Read cookies and headers in the caller and pass the resolved identity as an argument, or the same function cannot be reused by a Route Handler later. The identity resolver itself (`requireAdmin`, `getSession`) is the caller-side exception: it exists to read the request.
- Never return an ORM row across the client boundary. Select the fields the client needs, or map to an explicit shape; a Prisma `Decimal` crosses as a string through `toJSON()` (no throw; development logs an error), so convert it (`.toNumber()` / `.toString()`) in the mapping.
- Fetch shared data once per request with request memoization, not once per component that needs it.
- Distinguish the two caches by lifetime: request memoization deduplicates within one render, the data cache persists across requests and needs explicit invalidation.

## Patterns

### Client Singleton That Survives Hot Reload

```ts
// src/server/db.ts
import "server-only";
import { PrismaPg } from "@prisma/adapter-pg";
import { PrismaClient } from "@/generated/prisma/client"; // the generator's `output` path

const globalForPrisma = globalThis as unknown as { prisma?: PrismaClient };

export const db =
  globalForPrisma.prisma ??
  new PrismaClient({ adapter: new PrismaPg({ connectionString: process.env.DATABASE_URL! }) });
if (process.env.NODE_ENV !== "production") globalForPrisma.prisma = db;
```

Without the `globalThis` guard, a few dozen edits during a development session exhaust the connection pool and the failure looks like a database problem rather than a reload problem.

### Service Layer as the Reuse Seam

The service function is written once and exposed two ways. This is the entire mechanism behind shipping web first and adding a non-web client later without rework.

```ts
// src/server/catalog/queries.ts
import "server-only";
import { cache } from "react";
import { db } from "@/server/db";

export const getDeckBySlug = cache(async (slug: string) => {
  return db.deck.findUnique({
    where: { slug, status: "published" },
    select: { id: true, name: true, description: true },   // explicit, never the whole row
  });
});
```

```tsx
// Server Component calls it directly
const deck = await getDeckBySlug(slug);
```

```ts
// app/api/decks/[slug]/route.ts - added later, calls the same function (a route.ts cannot sit beside page.tsx)
export async function GET(_: Request, ctx: RouteContext<"/api/decks/[slug]">) {
  const deck = await getDeckBySlug((await ctx.params).slug);
  return deck ? Response.json(deck) : new Response(null, { status: 404 });
}
```

Bad - the same logic inlined in the page, so the later handler has to reimplement it and the two drift:

```tsx
export default async function Page({ params }) {
  const deck = await db.deck.findUnique({ where: { slug: (await params).slug } });
}
```

### N+1 in a Component Tree

RSC makes N+1 easy to write and hard to see, because each query lives in a different file and nothing looks like a loop.

```tsx
// Bad - one query per row, issued from the child component
{questions.map((q) => <QuestionRow key={q.id} id={q.id} />)}
async function QuestionRow({ id }) {
  const choices = await db.choice.findMany({ where: { questionId: id } });
}
```

```tsx
// Good - one query in the service, called once by the parent, passed down as props
// src/server/catalog/queries.ts
export const getDeckQuestions = (deckId: string) => db.question.findMany({
  where: { deckId },
  select: { id: true, stem: true, choices: { select: { id: true, body: true } } },
});
// parent component
export async function QuestionList({ deckId }: { deckId: string }) {
  const questions = await getDeckQuestions(deckId);
  return questions.map((q) => <QuestionRow key={q.id} question={q} />);
}
```

Request memoization does not save you here: the arguments differ per row, so each call is a distinct cache entry and a distinct query.

### Which Cache

| Mechanism                  | Lifetime                | Use for                                                      | Invalidation                   |
| -------------------------- | ----------------------- | ------------------------------------------------------------ | ------------------------------ |
| `cache()` from React       | One render pass         | Any lookup repeated within a render, per-user reads included | Automatic                      |
| `"use cache"` + `cacheTag` (Cache Components) | Across requests, shared | Content that changes on publish, not per request | `updateTag` in a Server Action, `revalidateTag(tag, "max")` elsewhere |
| `"use cache: private"` (Cache Components) | One request on the server; browser memory for the `cacheLife` `stale` time | A per-user read that needs cookies/headers inside the cached scope | n/a (pair it with `cacheLife`) |
| `unstable_cache` + `tags` (without the flag) | Across requests, shared | Non-`fetch` content that changes on publish | `updateTag` in a Server Action, `revalidateTag(tag, "max")` elsewhere |
| Neither                    | None                    | A read that runs once per request anyway                     | n/a                            |

With Cache Components an ORM query enters the shared tagged cache through `"use cache"`:

```ts
import { cacheLife, cacheTag } from "next/cache";

export async function getPublishedDecks() {
  "use cache";
  cacheTag("decks");
  cacheLife("hours");
  return db.deck.findMany({ where: { status: "published" }, select: { id: true, name: true } });
}
```

Without Cache Components the same read goes through `unstable_cache(fn, ["published-decks"], { tags: ["decks"] })`, and `fetch` is the only call Next tags for you (`next: { tags }`, plus a caching opt-in, since `fetch` is uncached by default).

A per-user read is cached correctly when the user id is part of the key - passed as an argument (under `"use cache"`, closed over too) - or under `"use cache: private"`; the defect is reading `cookies()` / `headers()` inside a cache scope, or caching a per-user result under a key that omits the user (module-scope state, a value `unstable_cache` closes over without listing it in `keyParts`). The omitted key serves one user's data to another; the request read throws instead (under `"use cache"` as `next-request-in-use-cache`, which can pass `next build` and fail at `next start`), and so does an auth helper that reads the session cookie. Report either outcome as `PerUserDataCached` at Blocker; the fix is identical: pass the identity in, or use `"use cache: private"`. Wrapping a published-content query in request memoization only leaves every uncached request hitting the database. Both mistakes look like caching.

### Writes From Server Actions

```ts
"use server";
import { updateTag } from "next/cache";
import { z } from "zod";
import { publishBatch } from "@/server/authoring/mutations";
import { requireAdmin } from "@/server/identity/session";

export async function publish(batchId: string) {
  const admin = await requireAdmin();                 // authorize before anything
  const { deckIds } = await publishBatch(z.cuid().parse(batchId), admin.id); // client input: validate first
  updateTag("decks");                                 // the list cached above; the admin sees the write
  for (const id of deckIds) updateTag(`deck:${id}`);
  return { ok: true };
}
```

The action authorizes, delegates to a service function, then invalidates - `updateTag` for read-your-writes, `revalidateTag(tag, "max")` when stale reads are acceptable, `refresh()` when no tag is involved but the client router must re-render (it revalidates nothing). A Route Handler has neither `updateTag` nor `refresh`: it expires with `revalidateTag(tag, { expire: 0 })`. It contains no ORM call of its own. Invalidation happens after the write returns, never inside the transaction that performed it.

## Output Format

Emit one block per finding, ordered by severity. Open with `Scope: <files reviewed>` whenever this skill produces its own output; a consuming workflow that supplies its own scope line takes precedence, and synthesizes its own summary, so do not duplicate one for it. A debugging request (a reported symptom) is a review of the files given: the finding that causes the symptom appends `; causes <symptom>` to its `Evidence`, and a symptom no finding explains goes in `Not assessed:`.

A finding is one defect with its own fix. Two defects merge into one block - under the Issue value in the highest band, on a tie the one listed first in the Issue enum - when one fix clears both; they stay separate blocks, different Issue values on one line included, when fixing one leaves the other in place or the answer is unclear. Repeated call sites of one Issue with one fix pattern are one block listing each Location, leading with the file the fix changes, even when each site is edited separately.

The singleton-module trio `ClientNotSingleton` / `MissingHotReloadGuard` / `MissingServerOnly` is one root cause, cleared by one fix (a single guarded `server-only` client module that every server caller imports): `MissingServerOnly` at Blocker with a client import observed (the importing client file is a Location of this block, and the Fix also moves its read behind a Server Component prop or a Server Action - importing the guarded module from a Client Component fails the build), else `ClientNotSingleton` at High when a second construction is observed, else `MissingHotReloadGuard` at High when the guard is missing; `MissingServerOnly` alone with no client import stays Medium. A Client Component importing the ORM is `MissingServerOnly`, never `OrmInComponent`.

After the last finding come, in this order: any `Not assessed:` line (what its slot lists, never a guessed finding), any `Notes:` line, the `Reuse readiness` block for a reuse consult only - verdicts grounded in the service-layer and no-request-context rules (a sound service with no HTTP entry point yet is `ready`, the missing endpoint named under Seam), one line per surface when the consult names several, each with its own four sub-bullets (`none` where a sub-bullet has nothing to say) and a blank line between surfaces - then the `Tally` line last.

```
Scope: <files reviewed>

- Location: {file}:{line or symbol}[, {file}:{line}]
  - Issue: {OrmInComponent | ClientNotSingleton | MissingHotReloadGuard | MissingServerOnly | RawRowToClient | OverbroadSelect | RscNPlusOne | WrongCacheScope | PerUserDataCached | ActionBypassesService | RequestContextInService | MissingRevalidation}
  - Severity: {Blocker | High | Medium | Low}
  - Evidence: <quoted snippet or symbol>[; causes <reported symptom>]
  - Fix: <one-line action; reference a Pattern by name>

Not assessed: <required-but-unseen infrastructure, a referenced or calling module whose behaviour decides a severity, or a reported symptom no finding explains; omit when none>

Notes: {observations outside this skill's concern, each naming the owning concern (an authorization gap, unvalidated input or hardcoded credential -> application security; an exported non-action helper in a `"use server"` file (application security too: every export there is a callable endpoint), a `"use cache"` scope with no `cacheLife`, or a segment export conflicting with `cacheComponents` -> Next.js patterns); omit when none}

Reuse readiness: {<surface>: ready | not ready - <blocker>} {only for a reuse consult; one line per surface named, each followed by its own four sub-bullets, a blank line between surfaces}
  - Seam: {the service functions the new client calls, or the module to extract; the HTTP endpoint still to add, when none exists}
  - Moves: {logic to pull out of pages, actions or route handlers into the service}
  - Cache per caller: {reads that stay cached for the new client; per-user reads that cannot}
  - Invalidation: {how the new client's writes invalidate - `revalidateTag(tag, "max")` or `{ expire: 0 }` from a Route Handler; `updateTag` is Server-Action-only}

Tally: <N> findings (<B> Blocker, <H> High, <M> Medium, <L> Low)
```

Severity:

- **Blocker**: per-user data cached under a key that omits the user, or a request-time read inside a cache scope (`PerUserDataCached`); an ORM row containing secret fields (credentials, tokens, internal flags, internal-only values such as cost prices) returned across the client boundary (`RawRowToClient`); ORM client imported into a Client Component (`MissingServerOnly` with the client import observed).
- **High**: ORM client constructed per file or without the hot-reload guard (`ClientNotSingleton` / `MissingHotReloadGuard`); database access outside `src/server/` (`OrmInComponent` in view code, `ActionBypassesService` in any HTTP-facing entry - action, route handler, controller; `OrmInComponent` also covers a shared non-entry module, such as a cache wrapper or helper, that queries the ORM outside `src/server/`); a Server Action or Route Handler mutating tag-cached content without a following `updateTag` / `revalidateTag` / `revalidatePath` (`MissingRevalidation`, which a `refresh()` alone does not clear; a write that touches no cached surface has nothing to revalidate; a one-argument `revalidateTag(tag)` still expires the tag but is a type error and runtime warning - Next.js patterns' `DeprecatedApi`, named in `Notes:`; a Pages API route writing tag-cached content is this finding (`revalidateTag` throws there - no work store), with the Fix moving the write to a Route Handler); a whole row with no secret fields crossing the client boundary, or a `Decimal` arriving as a string in a row or alone (`RawRowToClient` - with the model's fields unknown, name the Blocker escalation in the block).
- **Medium**: RSC N+1 (`RscNPlusOne`); a service function reading cookies or headers directly (`RequestContextInService`); wrong or absent cache scope with no leak (`WrongCacheScope`: a published-content read under request memoization or nothing where the data cache fits, or a per-render lookup duplicated for want of `cache()`); a server module missing `import "server-only"` with no observed client import (`MissingServerOnly`).
- **Low**: an over-broad select whose rows never cross the client boundary (`OverbroadSelect`; a crossing makes it `RawRowToClient`; with the callers or the receiving component unseen it stays Low, the possible crossing named in `Not assessed:`).

## Avoid

- Passing an ORM client or a transaction handle as a prop
- Reaching for the data cache to fix an N+1; the fix is one query, not a cached bad query
