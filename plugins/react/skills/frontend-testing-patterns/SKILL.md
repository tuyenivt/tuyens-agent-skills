---
name: frontend-testing-patterns
description: Guide frontend testing: component, integration, e2e, MSW API mocking, snapshot discipline, coverage ratchets. React / Next.js.
metadata:
  category: frontend
  tags: [frontend, testing, playwright, e2e, msw, vitest, jest]
user-invocable: false
---

# Frontend Testing Patterns

> Load `Use skill: stack-detect` first to determine the project stack.

## When to Use

- Planning test strategy for frontend features
- Reviewing existing coverage and quality
- Setting up testing infrastructure
- Choosing the right testing level for a component or flow

## Rules

- Test user-visible behavior, not implementation details (internal state, method calls)
- Prefer Testing Library queries that mirror user perception (role, label, text) over selectors or test IDs
- Tests are independent: no shared mutable state, no order dependencies
- Mock at the network boundary (MSW or HTTP interceptors), not at the module level for your own code (API modules, stores, hooks - set a store's state instead); a `global.fetch` stub is the same defect, it skips your HTTP wiring
- Snapshots only for stable leaf components used as regression detection; never large trees or churning UI
- E2E covers critical user journeys only; do not duplicate unit/integration coverage there

Module-level mocking is acceptable only for third-party SDKs you cannot drive from the DOM - those rendering in an iframe (Stripe Elements, reCAPTCHA) or loaded from an external script whose output has no semantic DOM (Google Maps). Browser APIs without test equivalents (IntersectionObserver, ResizeObserver, geolocation) are globals, not modules: stub them on `globalThis`/`navigator` in setup, which module mocking cannot do. Framework hooks with no provider under jsdom (`next/navigation`'s `useRouter` throws `invariant expected app router to be mounted`; `useSearchParams` and `usePathname` return `null`) are stubbed at module level with `vi.hoisted` spies - harness, not a mock of your code.

### Server-rendered components

A component that runs only on the server (React Server Components) has no client lifecycle to render into and often no network boundary to intercept - it calls the database or filesystem directly. The client-side rules do not transfer:

- Extract the data access and unit-test it directly against a test database or a fake repository; the component's own job is then shaped from that data. Server Actions and Route Handlers are server tests (`react-server-testing`), not component tests.
- Async server components cannot be rendered by Testing Library's `render()` - test their output through E2E. A synchronous one renders with `render()` like any component once any `server-only` import in its graph is mocked (it throws when imported outside the react-server condition).
- MSW intercepts HTTP, so it applies only where the server component actually makes an HTTP call to another service.
- The Client Components beneath it follow every rule above - the boundary between them is where normal component testing resumes.

---

## Patterns

### Testing Pyramid

| Level       | Tests                              | Tools                          | Count    |
| ----------- | ---------------------------------- | ------------------------------ | -------- |
| Unit        | Pure functions, hooks (`renderHook`), utilities | Vitest / Jest     | Many     |
| Component   | Single component render + events   | Testing Library + Vitest/Jest  | Many     |
| Integration | Multi-component flows with state   | Testing Library + MSW          | Moderate |
| E2E         | Full user journeys in a browser    | Playwright (preferred for a new suite; an existing Cypress suite stays) | Few      |

### Test Behavior, Not Implementation

```
// Bad: probes markup internals - breaks on refactor even if UX is identical
const { container } = render(<UserCard user={mockUser} />)
fireEvent.click(container.querySelector(".toggle")!)
expect(container.querySelector(".details")).toHaveClass("is-expanded")

// Good: tests what the user sees and does
render(<UserCard user={mockUser} />)
await userEvent.click(screen.getByRole("button", { name: "Show details" }))
expect(screen.getByText("alice@example.com")).toBeVisible()
```

### Query Priority

| Priority | Query                  | When                                          |
| -------- | ---------------------- | --------------------------------------------- |
| 1        | `getByRole`            | Anything with an ARIA role (buttons, links)   |
| 2        | `getByLabelText`       | Form inputs                                   |
| 3        | `getByPlaceholderText` | Inputs without a visible label                |
| 4        | `getByText`            | Non-interactive elements                      |
| 5        | `getByDisplayValue`    | Filled form inputs                            |
| 6        | `getByAltText`         | Images and `area`/`input type=image`          |
| 7        | `getByTitle`           | Elements whose only name is a `title`         |
| 8        | `getByTestId`          | Last resort - only when no semantic query works |

### API Mocking with MSW

Mock at the network layer so components exercise real fetch/HTTP code paths (interceptors, error handling, serialization):

```
// Bad: jest.mock on your own API module skips your real HTTP wiring
jest.mock("../api/users", () => ({ getUsers: jest.fn().mockResolvedValue([...]) }))

// Good: MSW intercepts the actual request.
// handlers.ts
export const handlers = [
  http.get("/api/users", () => HttpResponse.json([{ id: 1, name: "Alice" }])),
  http.get("/api/users/:id", ({ params }) => HttpResponse.json({ id: params.id, name: "Alice" })),
]

// setup file - without this the handlers are never installed and nothing is intercepted
export const server = setupServer(...handlers)
beforeAll(() => server.listen({ onUnhandledFrame: "error" })) // MSW 3 key (a fresh install); MSW 2 takes onUnhandledRequest - each major's types reject the other's (TS2353)
afterEach(() => server.resetHandlers())
afterAll(() => server.close())

// test
render(<UserList />)
expect(await screen.findByText("Alice")).toBeInTheDocument()
```

### Loading and Error State Tests

Every data-fetching component tests four states: loading, success, empty, error.

```
// Error state - server.use is per-test; afterEach(resetHandlers) above undoes it
server.use(http.get("/api/users", () => HttpResponse.json({ message: "Server error" }, { status: 500 })))
render(<UserList />)
expect(await screen.findByRole("alert")).toHaveTextContent("Failed to load users")
expect(screen.getByRole("button", { name: "Retry" })).toBeInTheDocument()
```

### Snapshot Discipline

Snapshots are appropriate for stable leaf components (icons, badges, formatted values) as regression detection after the component is finalized. They are harmful for large trees (any change anywhere breaks them), dynamic content (dates, IDs, random values), and components under active development.

If a snapshot breaks, read the diff. If developers reflexively run `-u`, the test is worthless.

### E2E Strategy

Cover critical revenue/blocking paths only:

| Category       | Examples                                        |
| -------------- | ----------------------------------------------- |
| Authentication | Sign up, sign in, password reset, sign out      |
| Core workflows | Create order, process payment, submit form      |
| Navigation     | Landing to checkout, deep link resolution       |
| Error recovery | Network failure during checkout, session expiry |
| Internal / admin tools | Sign in, the most-used management flow, the permission boundary |

Use Playwright with a page object pattern, run against a stable seeded environment, and skip visual details covered by component tests.

**E2E stability.** Flaky tests erode trust faster than missing tests:

- Never use fixed sleeps (`waitForTimeout`, hard-coded delays) - they race network timing. Use auto-retrying assertions that wait for the UI state itself: `await expect(page.getByRole("heading", { name: "Order confirmed" })).toBeVisible()` - a role locator also skips the hidden routes `cacheComponents` keeps in the DOM; filter any other locator with `.filter({ visible: true })`
- Wait on user-visible outcomes (spinner gone, data rendered), never on timers or network internals
- Each test creates or seeds its own data; never reuse state left by a previous test
- Do not raise retry counts to mask flakiness - retries hide real race conditions; fix the wait or the data setup instead

### Third-Party SDK Integrations

SDKs you cannot drive from your own DOM - those in an iframe (Stripe Elements, PayPal, reCAPTCHA) or loaded from an external script whose output has no semantic DOM (Google Maps) - cannot be queried with Testing Library. Mock them at the module level and test your integration boundary:

```
import { createElement as h } from "react" // read lazily inside the returned bodies, so a plain import is fine

// vi.mock is hoisted above this file's imports: anything the factory reads WHILE IT RUNS must come from
// vi.hoisted (or an await import inside it). Hoist the spies so the test asserts on the same instances.
const { createPaymentMethod, getElement } = vi.hoisted(() => ({ createPaymentMethod: vi.fn(), getElement: vi.fn() }))

vi.mock("@stripe/react-stripe-js", async (importOriginal) => ({
  ...(await importOriginal<typeof import("@stripe/react-stripe-js")>()),
  // a checkbox: clicking a text input fires no change event, so onChange would never run
  CardElement: (props: { onChange?: (e: { complete: boolean }) => void }) =>
    h("input", { type: "checkbox", "data-testid": "mock-card", onChange: () => props.onChange?.({ complete: true }) }),
  useStripe: () => ({ createPaymentMethod }),
  useElements: () => ({ getElement }),
}))

// Vitest 5 clears call history between tests by default (clearMocks: true), so no vi.clearAllMocks(); clearing keeps implementations, so reset the success default here for tests that override it
beforeEach(() => createPaymentMethod.mockResolvedValue({ paymentMethod: { id: "pm_test" } }))

// Test YOUR code reacting to the SDK's success/failure paths. Drive the mock element first,
// or a form gated on card completeness never enables its submit button.
render(<CheckoutForm />)
await userEvent.click(screen.getByTestId("mock-card"))
await userEvent.click(screen.getByRole("button", { name: "Pay" }))
expect(createPaymentMethod).toHaveBeenCalled()
expect(await screen.findByText("Payment successful")).toBeInTheDocument()
```

Layer the strategy:
1. Component tests: mock the SDK, assert your code's reactions
2. Boundary unit tests: unit-test wrappers (e.g., `processPayment()`) with a mocked SDK client
3. E2E: use the provider's test mode (Stripe test keys, etc.) for true integration validation

### Test Data Factories

For complex domain objects, prefer factories over inline literals so tests only declare what matters:

```
function createMockProduct(overrides = {}) {
  return { id: "prod_1", name: "Widget", price: 999, currency: "USD", inStock: true, ...overrides }
}

const expensive = createMockProduct({ price: 99999 })
const outOfStock = createMockProduct({ inStock: false })
```

## Output Format

Consuming workflow skills depend on this structure. Order Issues Found by severity, highest first; within a band, file order (the order the input lists the files; ascending line within a file). `Location` lists every `file:line` one root cause spans, comma-separated, leading with the file the fix changes; the finding sorts by that lead file. When the project defines no coverage norms, default targets to 80% for unit and component, key flows for integration, critical paths for e2e.

When a coverage report shows the baseline below those targets, or no report exists, a global number is a wish, not a plan: write the Unit and Component Coverage Target cells as a ratchet with the baseline in it (`80% on changed files, baseline 12%`), or `80% on changed files, baseline unmeasured` when no coverage report exists - never invent a baseline number. Order `Tests to Write` as an adoption sequence - E2E over the one or two revenue-critical journeys first (largest safety net per test), then component tests at the files that change most often (with no history in the input, the files every route or request passes through), then backfill. The `Adoption step` slot says which step the project is on, rather than listing 400 components: the earliest step not yet done - no E2E over a revenue journey is `E2E safety net`, E2E present but hot files untested is `hot-file component tests` (an E2E that cannot be trusted - flaky, retried to green, waiting on a sleep - counts as absent, and stabilising it is the first `Tests to Write` item), both done or coverage at target is `backfill`.

```
## Frontend Testing Assessment

**Stack:** {display name, e.g. `Next.js 16.3 / TypeScript` - the `Stack` rule below}

**Test framework:** {detected or recommended test framework}

### Test Strategy

| Level       | Coverage Target  | Tools  |
| ----------- | ---------------- | ------ |
| Unit        | {target % or ratchet} | {tool} |
| Component   | {target % or ratchet} | {tool} |
| Integration | {target % or key flows} | {tool} |
| E2E         | {critical paths} | {tool} |

### Tests to Write {when at least one applies}

**Adoption step:** {E2E safety net | hot-file component tests | backfill}

- {component/feature}: {test description} ({unit | component | integration | e2e})

### Issues Found {when at least one finding}

- [Severity: High | Medium | Low] {description}
  - Location: {file}:{line}[, {file}:{line}]
  - Problem: {what is wrong}
  - Fix: {concrete correction}

### No Issues Found {instead, when none}

{one sentence: testing is adequate for the scope reviewed}

Not assessed: {input the review needed but never saw - a file referenced but not provided, a module whose behaviour decides a severity, a symptom whose trigger lies outside scope; never a guessed finding; omit when none}

Notes: {defects in the code under test rather than the tests, and observations outside this skill's concern, each naming the concern that owns it; omit when none}
```

`Stack` is the Framework and Language as a display name - `Next.js 16.3 / TypeScript` for stack-detect's `React (Next.js)` - in place of stack-detect's `<Language> / <Framework>` rendering. The version is the major.minor from the owning app's `package.json` (`^16.3.0` -> 16.3; in a monorepo, the app owning the reviewed code). With no `tsconfig.json`, the extensions of the files in scope decide JS vs TS, overriding stack-detect's Language. A qualifier the instruction file adds (`(Pages Router)`) is dropped; a part that is inconclusive is `unknown`.

`Issues Found` covers the test code in scope, including its harness and config (a missing setup import, an unreset handler, a raised retry count). A defect in the code under test goes in the trailing `Notes:` line naming the owning concern, not in `Issues Found`; the `Not assessed:` and `Notes:` lines follow whichever of the two sections was emitted.

Severity calibration: High = false confidence (implementation-detail assertions, reflexively updated snapshots, own code mocked out at module level, a harness defect that stops tests exercising what they claim - handlers never installed, a missing setup import whose absence no test notices, a raised retry count masking a race); Medium = fragile or incomplete (brittle selectors, a missing loading, empty, or error state test, order dependence, a broken harness that fails loudly (jest-dom matchers in Jest `setupFiles` stop every suite with `expect is not defined`; they belong in `setupFilesAfterEnv`), fixed sleeps (High when the sleep is what makes a racing test pass, Medium when nothing shows it does)); Low = maintainability (inline literals over factories, naming, duplication). A large-tree snapshot rates Medium as fragile; it escalates to High when the history shows reflexive updating (a snapshot regenerated alongside unrelated changes, or a script that passes the overwriting update flag - `-u` / `--updateSnapshot` on Jest, `-u` / `--update` / `--update=all` on Vitest; `--update=new` and `--update=none` overwrite nothing) - rate the evidence, not the trajectory.

---

## Avoid

- Testing third-party library behavior instead of your integration with it
