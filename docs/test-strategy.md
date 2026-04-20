# Test Strategy — Booking Management

Generated: 2026-04-18  
Input: `docs/test-scenarios.md` (50 scenarios, TC-001 to TC-511)  
Target application: EventHub — `/bookings`, `/bookings/:id`, booking API endpoints

---

## Pyramid Distribution

| Layer | Count | Focus | Approx. Run Time |
|---|---|---|---|
| Unit | 6 | Pure functions: ref generation, price calc, refund logic | < 1s |
| API / Integration | 28 | Business rules, validation, auth, error contracts | ~15s |
| Component | 7 | Isolated UI state: loading, empty, error, refund spinner | ~5s |
| E2E | 9 | Critical user journeys end-to-end | ~3 min |
| **Total** | **50** | | |

```
        ▲  E2E (9)       — only multi-page critical journeys
       ███
      ██████  Component (7) — isolated UI state
     █████████
    ████████████  API (28) — rules, contracts, security, validation
   ███████████████
  ██████████████████  Unit (6) — pure functions
```

---

## Unit Tests

**Source file**: `backend/src/services/bookingService.js` (functions `randomRef`, implicit price calc)  
**Source file**: `frontend/app/bookings/[id]/page.tsx` (`RefundEligibility` component logic — `quantity === 1` branch)

| TC | Title | Justification |
|---|---|---|
| TC-101 (partial) | Booking ref format `[LETTER]-[6_ALPHANUM]` | `randomRef(eventTitle)` at line 11 of `bookingService.js` is a **pure function** — no DB, no I/O. Unit test validates prefix character, separator, 6-char suffix, charset. |
| TC-102 (partial) | Refs use only uppercase A-Z and 0-9 | Same function; charset validation is pure. |
| TC-108 (partial) | `totalPrice = price × quantity` | Arithmetic: `parseFloat(event.price) * data.quantity` at line 99. No I/O — verify formula in isolation. |
| TC-504 (partial) | Refund eligible when quantity = 1 | The `check()` function in `RefundEligibility` (`[id]/page.tsx:24-28`) is a pure conditional: `quantity === 1 ? 'eligible' : 'ineligible'`. Test the branch logic without rendering. |
| TC-505 (partial) | Refund ineligible when quantity > 1 | Same function, other branch. Boundary: quantity = 2 first, then a high value. |
| TC-407 / TC-408 | customerName min-length boundary (2 chars / 1 char) | `bookingValidator.js:22-24` uses `isLength({ min: 2 })`. The validation rule itself is a pure express-validator config; unit-test the boundary at the validator level. |

**Decision rationale**: These six cases involve no database reads or HTTP calls. Elevating them to API tests wastes setup time and coupling. Keeping them as unit tests gives instant feedback on regressions in the formulas and rules.

---

## API / Integration Tests

**Tool**: Supertest or direct HTTP client (e.g., Playwright `request` fixture, `axios`, or `fetch` in Node.js test)  
**Auth**: Obtain real JWT via `POST /api/auth/login` in a `beforeAll` hook; pass as `Authorization: Bearer <token>`.

### Happy Path — API Contracts

| TC | Endpoint | What to Assert |
|---|---|---|
| TC-010 | `GET /api/bookings/ref/:ref` | 200; `data.bookingRef` matches lookup key; `data.userId` = caller's ID |
| TC-104 | `POST /api/bookings` → `GET /api/bookings/:id` | `data.status === 'confirmed'` always |
| TC-108 | `POST /api/bookings` (quantity = 5, price = $299) | `data.totalPrice === 1495` |

### Business Rules

| TC | Endpoint(s) | What to Assert |
|---|---|---|
| TC-100 | `POST /api/bookings` (10th) | Response 201; subsequent `GET /api/bookings` returns exactly 9; oldest ID gone |
| TC-102 | Create 9 bookings | Collect all `bookingRef` values; assert `new Set(refs).size === 9` |
| TC-103 | `POST` then `DELETE /api/bookings/:id` → `GET /api/events/:id` | `data.availableSeats` increases by cancelled quantity |
| TC-105 | 9 bookings across 2 events; `POST` booking for event A (which holds the oldest) | Oldest booking from event B is pruned, not event A |
| TC-107 | User B `DELETE /api/bookings`; User A `GET /api/bookings` | User A's count unchanged |
| TC-109 | `DELETE /api/bookings/:id` then `GET /api/bookings/:id` | Step 1 → 200; Step 2 → 404 |
| TC-110 | Create 9 via API; `DELETE /api/bookings`; `GET /api/bookings` | `data` = `[]`; `pagination.total` = 0 |

**Decision rationale — TC-100 and TC-105**: FIFO pruning logic lives entirely in `bookingService.createBooking` (lines 69–78). There is no UI path to observe it reliably; an E2E test would need to count cards and cross-reference IDs. API tests give precise, fast, and deterministic verification of the pruning algorithm.

**Decision rationale — TC-103 (seat restoration)**: Seat availability for user-created events is computed dynamically in `eventService.withPersonalSeats` (line 6–18 of `eventService.js`). The change is a per-user calculation — an API call to `GET /api/events/:id` (with the booking user's token) directly exposes the computed value. No need for E2E navigation.

### Security

| TC | Endpoint | What to Assert |
|---|---|---|
| TC-201 | `GET /api/bookings` (no token) | 401 |
| TC-202 | `GET /api/bookings/:userA_id` (User B token) | 403; message contains "not authorized" |
| TC-203 | `DELETE /api/bookings/:userA_id` (User B token) | 403 |
| TC-204 | `GET /api/bookings/ref/:userA_ref` (User B token) | 403; "You do not own this booking" |
| TC-205 | Any endpoint with `Authorization: Bearer badtoken` | 401 |
| TC-206 | `DELETE /api/bookings` as User B → `GET /api/bookings` as User A | User A count unchanged |

**Decision rationale — security cases at API not E2E**: HTTP status codes and error messages are backend contracts. Testing them via a browser (E2E) introduces a rendering layer that can mask the actual HTTP response code. An API test hits the contract directly. TC-200 (the UI "Access Denied" page) stays as E2E because it validates the frontend rendering of the 403 error.

### Validation / Negative

| TC | Endpoint | Body | Expected |
|---|---|---|---|
| TC-302 | `POST /api/bookings` | `quantity: 9999` | 400; "Only X seat(s) available" |
| TC-303 | `POST /api/bookings` | missing `customerName` | 400; details array contains `{ field: "customerName" }` |
| TC-304 | `POST /api/bookings` | `customerPhone: "12345"` | 400; phone validation error |
| TC-305 | `POST /api/bookings` | `customerEmail: "notanemail"` | 400; email validation error |
| TC-306 | `POST /api/bookings` | `eventId: 999999` | 404; "Event with id 999999 not found" |
| TC-308 | `POST /api/bookings` | `quantity: 0` | 400; "Quantity must be an integer between 1 and 10" |
| TC-309 | `POST /api/bookings` | `quantity: 11` | 400; same message |
| TC-408 | `POST /api/bookings` | `customerName: "A"` | 400; "Customer name must be at least 2 characters" |

**Decision rationale — validation at API not E2E**: All validation rules are declared in `bookingValidator.js` and enforced by `express-validator` middleware before the controller executes. The UI booking form does not duplicate these rules. Testing them at E2E would require filling forms with invalid values and asserting UI error messages — coupling tests to UI copy rather than the actual contract. API tests are faster, more precise, and test the real enforcement boundary.

### Edge Cases

| TC | Endpoint(s) | What to Assert |
|---|---|---|
| TC-400 | Create event with 1 seat; `POST /api/bookings` qty=1; `GET /api/events/:id` | 201; event shows 0 seats |
| TC-401 | `POST /api/bookings` qty=10 | 201; `data.quantity === 10`; `data.totalPrice === price * 10` |
| TC-402 | 9 bookings same event; `POST` 10th same event | 201; check `decrementSeats` side-effect via seat count |
| TC-403 | `GET /api/bookings/ref/t-abc123` (lowercase) | 404 (exact-match, case-sensitive) |
| TC-404 | Event price=0; `POST /api/bookings` | 201; `data.totalPrice === 0` |
| TC-406 | At 9 bookings; `DELETE` one; `POST` new | 201; total back to 9 |
| TC-407 | `POST` with `customerName: "AB"` | 201 (boundary accepted) |

---

## Component Tests

**Framework**: React Testing Library (or Playwright component testing with `@playwright/experimental-ct-react`)  
**Components**: `BookingCard.jsx`, `BookingCard.BookingCardSkeleton`, `RefundEligibility` (inline in `[id]/page.tsx`), `ConfirmDialog.jsx`, `EmptyState.tsx`, bookings page error state

| TC | Component | What to Render / Assert |
|---|---|---|
| TC-500 | `BookingCardSkeleton` | Renders without props; contains animate-pulse placeholder divs |
| TC-501 | `BookingsPage` (mocked empty API response) | Renders "No bookings yet" heading and "Browse Events" link |
| TC-502 | `BookingsPage` (throttled/delayed mock) | "Clear all bookings" button becomes disabled with "Clearing…" text while `clearing` state is true |
| TC-503 | `RefundEligibility` | After `check()` fires, `status === 'checking'`; after 4s timer, transitions to 'eligible' or 'ineligible' |
| TC-507 | `ConfirmDialog` | Renders with `isOpen=true`; dialog description contains the injected booking ref and seat count strings |
| TC-307 | `BookingsPage` (mocked 500 response) | Renders "Couldn't load bookings" and a Retry button |
| TC-510 | `RefundEligibility` | After clicking check button, idle state is unmounted; spinner is mounted; button is gone |

**Decision rationale — RefundEligibility at Component not E2E**: The spinner-then-result sequence depends on a 4-second `setTimeout` (`[id]/page.tsx:27`). In component tests, fake timers (`jest.useFakeTimers()`) can advance time instantly. An E2E test must wait 4 real seconds every time it runs — multiplied by CI runs, this is a meaningful cost. Keep E2E tests (TC-503/TC-504/TC-505) for the critical golden path only; component tests cover all state transitions cheaply.

**Decision rationale — TC-307 at Component**: The error state is controlled by React Query's `isError` flag from a mocked API. Testing the rendered error UI in isolation with a mocked response is cheaper, more deterministic, and more focused than spinning up a full browser session.

---

## E2E Tests

**Framework**: Playwright (Chromium, `tests/*.spec.js`)  
**Base URL**: `https://eventhub.rahulshettyacademy.com`  
**Auth accounts**: `rahulshetty1@gmail.com` / `Magiclife1!` (primary); `rahulshetty1@yahoo.com` / `Magiclife1!` (cross-user)

Each test must be self-contained: login → action → assert. Use the `clearBookings()` helper before test-specific setup.

| TC | Title | File | Status |
|---|---|---|---|
| TC-001 | Booking card appears on list after booking | `booking-management.spec.js` | ✅ Implemented |
| TC-002 | Booking detail shows all sections | `booking-management.spec.js` | ✅ Implemented |
| TC-003 | Cancel from detail — toast + redirect | `booking-management.spec.js` | ✅ Implemented |
| TC-004 | Clear all bookings → empty state | `booking-management.spec.js` | ✅ Implemented |
| TC-005 | Refund eligible (qty=1) — green banner | `booking-management.spec.js` | ❌ To implement |
| TC-006 | "View My Bookings" link post-booking | `booking-management.spec.js` | ✅ Implemented |
| TC-200 | Cross-user booking → "Access Denied" | `booking-management.spec.js` | ❌ To implement |
| TC-300 | Non-existent ID → "Booking not found" | `booking-management.spec.js` | ❌ To implement |
| TC-301 | Cancel dialog dismiss — booking survives | `booking-management.spec.js` | ❌ To implement |

**Why TC-005 stays E2E**: Refund eligibility is the only user-visible client-side business rule that isn't covered by the existing suite. The component test validates state transitions; the E2E test validates the full rendering (green badge, correct copy) in a real browser as the user experiences it.

**Why TC-200 stays E2E**: Cross-user access is a security flow the user encounters directly in the browser. The frontend's `is403` check in `[id]/page.tsx:119` renders "Access Denied" — this rendering is what a QA engineer needs to verify. The HTTP 403 itself is covered by TC-202 (API).

**Why TC-300 and TC-301 stay E2E**: Both validate non-obvious UI states (the 404 "Booking not found" empty-state and the dismiss-without-cancel flow) that require full browser interaction to exercise correctly.

**Scenarios intentionally excluded from E2E**:
- TC-007 (multiple booking cards): Covered by TC-001 at lower cost; listing 3 cards adds no new behavior.
- TC-008 (payment math): Number formatting is frontend-only; `fmt_price` is a pure function (unit-testable); the multiplication is backend-verified at API layer.
- TC-009 (back button): Trivial navigation, not worth E2E budget.
- TC-405 (9 bookings, no pagination): Creating 9 bookings serially in a browser test is slow and fragile; the backend pagination contract is better verified at API layer.

---

## Defense-in-Depth Matrix

Critical rules tested at multiple layers for resilience:

| Rule | Unit | API | Component | E2E |
|---|---|---|---|---|
| Booking ref prefix = event title first char | ✅ `randomRef()` | ✅ TC-101 | — | ✅ existing TC-102 |
| FIFO 9-booking limit | — | ✅ TC-100 | — | — |
| Hard delete (no cancelled status) | — | ✅ TC-109 | — | ✅ TC-003 (card gone) |
| Refund logic (qty=1 eligible) | ✅ branch | — | ✅ state machine | ✅ TC-005 |
| Cross-user access blocked | — | ✅ TC-202/203/204 | — | ✅ TC-200 |
| totalPrice = price × qty | ✅ formula | ✅ TC-108 | — | — |
| Seat restoration on cancel | — | ✅ TC-103 | — | ✅ TC-003 (implicit) |

---

## Anti-Patterns Found in Existing Tests

| File | Location | Issue | Recommendation |
|---|---|---|---|
| `booking-management.spec.js` | `bookEvent()` helper, line 49 | Uses `.first()` on `.booking-ref` without scoping to the confirmation card — could match a stale ref if a previous test left DOM state | Scope to the confirmation card container before extracting the ref |
| `booking-management.spec.js` | TC-003, line 191 | Uses `#confirm-dialog-yes` (ID selector) — works but `getByTestId('confirm-dialog-yes')` is the project-preferred locator style | Low priority; functionally equivalent — flag in code review |
| `booking-management.spec.js` | TC-004, line 213 | `page.once('dialog', ...)` registered then button clicked in next line — safe for `alert`/`confirm` dialogs but fragile if the dialog fires asynchronously before the handler is registered in some browsers | Use `page.on('dialog', ...)` registered before navigation, or replace with the React `ConfirmDialog` pattern if the UI switches away from `window.confirm` |
| All existing tests | General | No E2E coverage of refund eligibility spinner or cross-user access denied flow — two of the most user-visible behaviors | Implement TC-005 and TC-200 in `booking-management.spec.js` |

---

## Implementation Priority

| Priority | TCs | Layer | Rationale |
|---|---|---|---|
| P0 | TC-100, TC-109, TC-202, TC-203 | API | Core limit, hard-delete, and ownership rules — must not regress |
| P0 | TC-005, TC-200 | E2E | Missing coverage on refund eligibility and cross-user security in browser |
| P1 | TC-302–309 (validation batch) | API | Full validation contract — one describe block, 8 assertions |
| P1 | TC-103, TC-105, TC-107, TC-110 | API | FIFO + sandbox isolation rules |
| P1 | TC-503, TC-507, TC-510 | Component | Refund spinner state machine + confirm dialog |
| P2 | TC-300, TC-301 | E2E | Error/negative UI states |
| P2 | TC-400–408 (edge batch) | API | Boundary conditions |
| P3 | TC-500–502, TC-508 | Component | Loading/skeleton states |
