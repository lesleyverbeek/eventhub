# Test Scenarios — Booking Management

Generated: 2026-04-18  
Feature: Booking Management (`/bookings`, `/bookings/:id`)  
Scope: View bookings list, view booking detail, cancel booking, clear all bookings, refund eligibility check

---

## Happy Path (TC-001 – TC-099)

### TC-001: Booking card appears on bookings list after creating a booking
**Category**: Happy Path  
**Priority**: P0  
**Preconditions**: Logged-in user; at least one booking exists  
**Steps**:
1. Login as `rahulshetty1@gmail.com`
2. Clear all bookings
3. Book any available event
4. Navigate to `/bookings`
**Expected Results**: Booking card visible; shows booking ref, event title, "confirmed" status  
**Business Rule**: User sees only their own bookings  
**Suggested Layer**: E2E  
**Notes**: Already implemented in `tests/booking-management.spec.js`

---

### TC-002: Booking detail page displays all sections
**Category**: Happy Path  
**Priority**: P0  
**Preconditions**: Logged-in user; one booking exists  
**Steps**:
1. Login and create one booking
2. Navigate to `/bookings`
3. Click "View Details" on booking card
**Expected Results**: Page shows Event Details, Customer Details, Payment Summary, Refund section, Booking Information; breadcrumb contains booking ref  
**Business Rule**: Full booking info includes event details, customer, price summary  
**Suggested Layer**: E2E  
**Notes**: Already implemented in `tests/booking-management.spec.js`

---

### TC-003: Cancel booking from detail page — shows success toast and redirects to list
**Category**: Happy Path  
**Priority**: P0  
**Preconditions**: Logged-in user; one booking exists  
**Steps**:
1. Navigate to booking detail page
2. Click "Cancel Booking"
3. Confirm in the dialog
**Expected Results**: Redirected to `/bookings`; toast "Booking cancelled successfully"; booking no longer in list  
**Business Rule**: Cancellation is a hard delete — booking record disappears  
**Suggested Layer**: E2E  
**Notes**: Already implemented in `tests/booking-management.spec.js`

---

### TC-004: Clear all bookings shows empty state
**Category**: Happy Path  
**Priority**: P0  
**Preconditions**: Logged-in user; at least one booking exists  
**Steps**:
1. Navigate to `/bookings`
2. Click "Clear all bookings"
3. Accept the browser confirm dialog
**Expected Results**: All booking cards removed; "No bookings yet" empty state visible with "Browse Events" link  
**Business Rule**: "Clear All Bookings" removes all in one action  
**Suggested Layer**: E2E  
**Notes**: Already implemented in `tests/booking-management.spec.js`

---

### TC-005: Refund eligibility check — single ticket shows eligible result
**Category**: Happy Path  
**Priority**: P1  
**Preconditions**: Logged-in user; one booking with quantity = 1 exists  
**Steps**:
1. Navigate to booking detail for a 1-ticket booking
2. Click "Check eligibility for refund?"
3. Wait for spinner to disappear (~4 seconds)
**Expected Results**: Green success banner with "Eligible for refund. Single-ticket bookings qualify for a full refund."  
**Business Rule**: quantity = 1 → eligible for refund (client-side logic only)  
**Suggested Layer**: E2E

---

### TC-006: "View My Bookings" link on confirmation card navigates to bookings list
**Category**: Happy Path  
**Priority**: P1  
**Preconditions**: Logged-in user  
**Steps**:
1. Complete a booking flow
2. On the confirmation card, click "View My Bookings"
**Expected Results**: Navigated to `/bookings`; new booking appears in list  
**Business Rule**: Post-booking navigation flow  
**Suggested Layer**: E2E  
**Notes**: Already implemented in `tests/booking-management.spec.js`

---

### TC-007: Multiple bookings displayed as separate cards in list
**Category**: Happy Path  
**Priority**: P1  
**Preconditions**: Logged-in user  
**Steps**:
1. Clear all bookings
2. Create 3 bookings for different events
3. Navigate to `/bookings`
**Expected Results**: 3 booking cards visible, each with their own ref and event title  
**Business Rule**: Bookings list shows all user bookings  
**Suggested Layer**: E2E

---

### TC-008: Booking detail page — payment summary total matches price × quantity
**Category**: Happy Path  
**Priority**: P1  
**Preconditions**: Logged-in user; booking with quantity > 1 exists  
**Steps**:
1. Book an event with a known price and quantity > 1 (e.g., 3 tickets at $299 each)
2. Navigate to the booking detail page
**Expected Results**: "Total Paid" = event price × quantity; "Price per ticket" matches event price; "Tickets" shows correct quantity  
**Business Rule**: `totalPrice = event.price × quantity`  
**Suggested Layer**: E2E

---

### TC-009: Back to My Bookings button on detail page returns to bookings list
**Category**: Happy Path  
**Priority**: P2  
**Preconditions**: Logged-in user; one booking exists  
**Steps**:
1. Navigate to `/bookings/:id`
2. Click "← Back to My Bookings"
**Expected Results**: Navigated back to `/bookings`  
**Business Rule**: UI navigation  
**Suggested Layer**: E2E

---

### TC-010: Look up booking by reference via API
**Category**: Happy Path  
**Priority**: P1  
**Preconditions**: Valid auth token; booking exists with known ref  
**Steps**:
1. `GET /api/bookings/ref/{bookingRef}` with auth header
**Expected Results**: 200 OK; response body `data` contains the matching booking  
**Business Rule**: Booking ref lookup endpoint  
**Suggested Layer**: API

---

## Business Rules (TC-100 – TC-199)

### TC-100: 9-booking FIFO limit — oldest booking auto-deleted on 10th booking
**Category**: Business Rule  
**Priority**: P0  
**Preconditions**: Valid auth token; exactly 9 bookings exist  
**Steps**:
1. Note the oldest booking ref (lowest ID)
2. `POST /api/bookings` to create a 10th booking
3. `GET /api/bookings`
**Expected Results**: 9 bookings returned; the previously oldest booking is gone; new booking is present  
**Business Rule**: Max 9 bookings per user; FIFO pruning when limit reached  
**Suggested Layer**: API

---

### TC-101: Booking ref format is `[FIRST_LETTER_OF_EVENT]-[6_ALPHANUMERIC]`
**Category**: Business Rule  
**Priority**: P0  
**Preconditions**: Logged-in user  
**Steps**:
1. Clear all bookings
2. Book "Tech Conference Bangalore"
3. Capture booking ref from confirmation card
**Expected Results**: Ref matches regex `^T-[A-Z0-9]{6}$`  
**Business Rule**: Booking ref first character = event title first character (uppercase)  
**Suggested Layer**: E2E  
**Notes**: Already implemented as TC-102 in `tests/booking-management.spec.js`

---

### TC-102: All booking refs are unique across multiple bookings
**Category**: Business Rule  
**Priority**: P1  
**Preconditions**: Valid auth token  
**Steps**:
1. Create 9 bookings via API
2. Collect all `bookingRef` values from responses
**Expected Results**: All 9 refs are distinct strings  
**Business Rule**: Guaranteed unique via collision retry in `generateUniqueRef()`  
**Suggested Layer**: API

---

### TC-103: Cancelling a booking restores available seats for the event
**Category**: Business Rule  
**Priority**: P0  
**Preconditions**: Logged-in user; booking exists for an event  
**Steps**:
1. Note `availableSeats` on event detail page before cancellation
2. Cancel the booking via detail page
3. Navigate back to event detail
**Expected Results**: Available seat count increases by the cancelled booking's quantity  
**Business Rule**: Seat count restores on cancellation (per-user computed availability)  
**Suggested Layer**: E2E

---

### TC-104: Booking status is always "confirmed"
**Category**: Business Rule  
**Priority**: P1  
**Preconditions**: Valid auth token  
**Steps**:
1. `POST /api/bookings` to create a booking
2. `GET /api/bookings/:id`
**Expected Results**: `status` field equals `"confirmed"`  
**Business Rule**: Status is hardcoded as "confirmed"; no other status values exist  
**Suggested Layer**: API

---

### TC-105: FIFO pruning prefers deleting a booking from a different event
**Category**: Business Rule  
**Priority**: P1  
**Preconditions**: Valid auth token; 9 bookings exist across at least 2 events  
**Steps**:
1. Identify the oldest booking; note its event ID
2. Create a new booking for that same event
3. Check which booking was pruned
**Expected Results**: A booking from a *different* event was pruned (not the same event as the new booking)  
**Business Rule**: FIFO prefers different-event pruning to avoid same-event seat count inconsistency  
**Suggested Layer**: API

---

### TC-106: Refund eligibility for quantity > 1 shows ineligible result
**Category**: Business Rule  
**Priority**: P1  
**Preconditions**: Logged-in user; one booking with quantity = 3 exists  
**Steps**:
1. Navigate to booking detail for the 3-ticket booking
2. Click "Check eligibility for refund?"
3. Wait ~4 seconds
**Expected Results**: Red banner: "Not eligible for refund. Group bookings (3 tickets) are non-refundable."  
**Business Rule**: quantity > 1 → not eligible (client-side only)  
**Suggested Layer**: E2E

---

### TC-107: Clear all bookings only deletes the authenticated user's bookings
**Category**: Business Rule  
**Priority**: P0  
**Preconditions**: Two user accounts, both with bookings  
**Steps**:
1. Login as User A; create 2 bookings; note IDs
2. Login as User B; `DELETE /api/bookings`
3. Login as User A; `GET /api/bookings`
**Expected Results**: User A's 2 bookings are unaffected  
**Business Rule**: User sandbox isolation  
**Suggested Layer**: API

---

### TC-108: totalPrice is calculated as price × quantity at booking creation time
**Category**: Business Rule  
**Priority**: P1  
**Preconditions**: Valid auth token; event with known price (e.g., $299)  
**Steps**:
1. `POST /api/bookings` with `quantity: 5` for a $299 event
2. `GET /api/bookings/:id`
**Expected Results**: `totalPrice` = 1495  
**Business Rule**: `totalPrice = event.price × quantity`  
**Suggested Layer**: API

---

### TC-109: Cancelled booking is hard-deleted — GET returns 404, no "cancelled" status retained
**Category**: Business Rule  
**Priority**: P0  
**Preconditions**: Valid auth token; one booking exists  
**Steps**:
1. Note the booking ID
2. `DELETE /api/bookings/:id`
3. `GET /api/bookings/:id`
**Expected Results**: Step 2 → 200; Step 3 → 404  
**Business Rule**: Cancellation is a hard delete; no cancelled status is retained  
**Suggested Layer**: API

---

### TC-110: Clear all bookings removes every booking, not just the current page
**Category**: Business Rule  
**Priority**: P1  
**Preconditions**: Valid auth token  
**Steps**:
1. Create 9 bookings via API
2. `DELETE /api/bookings`
3. `GET /api/bookings`
**Expected Results**: `data` is empty array; `pagination.total` = 0  
**Business Rule**: "Clear all" is not page-scoped  
**Suggested Layer**: API

---

## Security (TC-200 – TC-299)

### TC-200: Cross-user booking access via UI shows "Access Denied"
**Category**: Security  
**Priority**: P0  
**Preconditions**: Two registered user accounts  
**Steps**:
1. Login as User A; create a booking; note the booking ID from URL
2. Logout; login as User B
3. Navigate to `/bookings/{userA_booking_id}`
**Expected Results**: "Access Denied" title; "You are not authorized to view this booking."  
**Business Rule**: Cross-user booking access returns 403 Forbidden  
**Suggested Layer**: E2E

---

### TC-201: GET /api/bookings without auth token returns 401
**Category**: Security  
**Priority**: P0  
**Preconditions**: None  
**Steps**:
1. `GET /api/bookings` with no Authorization header
**Expected Results**: 401 Unauthorized  
**Business Rule**: All booking endpoints require Bearer token  
**Suggested Layer**: API

---

### TC-202: GET /api/bookings/:id for another user's booking returns 403
**Category**: Security  
**Priority**: P0  
**Preconditions**: Two valid auth tokens; User A has a booking  
**Steps**:
1. `GET /api/bookings/{userA_booking_id}` using User B's token
**Expected Results**: 403 Forbidden; "You are not authorized to view this booking"  
**Business Rule**: Booking ownership enforced server-side  
**Suggested Layer**: API

---

### TC-203: DELETE /api/bookings/:id for another user's booking returns 403
**Category**: Security  
**Priority**: P0  
**Preconditions**: Two valid auth tokens; User A has a booking  
**Steps**:
1. `DELETE /api/bookings/{userA_booking_id}` using User B's token
**Expected Results**: 403 Forbidden  
**Business Rule**: Users can only cancel their own bookings  
**Suggested Layer**: API

---

### TC-204: GET /api/bookings/ref/:ref for another user's booking ref returns 403
**Category**: Security  
**Priority**: P1  
**Preconditions**: Two valid auth tokens; User A has a booking with known ref  
**Steps**:
1. `GET /api/bookings/ref/{userA_ref}` using User B's token
**Expected Results**: 403 Forbidden; "You do not own this booking"  
**Business Rule**: Ref lookup also enforces ownership  
**Suggested Layer**: API

---

### TC-205: Invalid JWT token returns 401 on booking endpoints
**Category**: Security  
**Priority**: P1  
**Preconditions**: None  
**Steps**:
1. `GET /api/bookings` with `Authorization: Bearer invalidtoken123`
**Expected Results**: 401 Unauthorized  
**Business Rule**: JWT required and validated on all booking endpoints  
**Suggested Layer**: API

---

### TC-206: DELETE /api/bookings (clear all) with another user's token does not delete their bookings
**Category**: Security  
**Priority**: P0  
**Preconditions**: Two users with bookings  
**Steps**:
1. `DELETE /api/bookings` as User B
2. `GET /api/bookings` as User A
**Expected Results**: User A's bookings are unaffected  
**Business Rule**: Clear-all is scoped to authenticated user only  
**Suggested Layer**: API

---

## Negative / Error (TC-300 – TC-399)

### TC-300: Navigate to non-existent booking ID shows "Booking not found"
**Category**: Negative  
**Priority**: P1  
**Preconditions**: Logged-in user  
**Steps**:
1. Navigate to `/bookings/999999`
**Expected Results**: "Booking not found"; "This booking doesn't exist or may have been cancelled."  
**Business Rule**: 404 from API surfaces as friendly error in UI  
**Suggested Layer**: E2E

---

### TC-301: Cancel dialog — dismissing does NOT cancel the booking
**Category**: Negative  
**Priority**: P1  
**Preconditions**: Logged-in user; one booking exists  
**Steps**:
1. Navigate to booking detail
2. Click "Cancel Booking"
3. Close the dialog without confirming
4. Verify booking still listed in `/bookings`
**Expected Results**: Dialog closes; user remains on detail page; booking still exists  
**Business Rule**: Cancellation requires explicit confirmation  
**Suggested Layer**: E2E

---

### TC-302: POST /api/bookings requesting more seats than available returns 400
**Category**: Negative  
**Priority**: P0  
**Preconditions**: Valid auth token; event with known available seats  
**Steps**:
1. `POST /api/bookings` with `quantity` exceeding available seats
**Expected Results**: 400 Bad Request; "Only X seat(s) available, but Y requested"  
**Business Rule**: Seat availability check at booking creation  
**Suggested Layer**: API

---

### TC-303: POST /api/bookings with missing required fields returns 400
**Category**: Negative  
**Priority**: P1  
**Preconditions**: Valid auth token  
**Steps**:
1. `POST /api/bookings` with body missing `customerName`
**Expected Results**: 400 Bad Request; validation error details  
**Business Rule**: All booking fields (customerName, customerEmail, customerPhone, quantity, eventId) are required  
**Suggested Layer**: API

---

### TC-304: POST /api/bookings with invalid phone (< 10 digits) returns 400
**Category**: Negative  
**Priority**: P1  
**Preconditions**: Valid auth token  
**Steps**:
1. `POST /api/bookings` with `customerPhone: "12345"` (5 digits)
**Expected Results**: 400 Bad Request; validation error on phone field  
**Business Rule**: customerPhone minimum 10 digits  
**Suggested Layer**: API

---

### TC-305: POST /api/bookings with invalid customer email format returns 400
**Category**: Negative  
**Priority**: P1  
**Preconditions**: Valid auth token  
**Steps**:
1. `POST /api/bookings` with `customerEmail: "notanemail"`
**Expected Results**: 400 Bad Request; validation error on email field  
**Business Rule**: customerEmail must be valid email format  
**Suggested Layer**: API

---

### TC-306: POST /api/bookings for non-existent event ID returns 404
**Category**: Negative  
**Priority**: P1  
**Preconditions**: Valid auth token  
**Steps**:
1. `POST /api/bookings` with `eventId: 999999`
**Expected Results**: 404 Not Found; "Event with id 999999 not found"  
**Business Rule**: Event must exist for booking to be created  
**Suggested Layer**: API

---

### TC-307: Bookings list shows error state with Retry button when API returns 500
**Category**: Negative  
**Priority**: P2  
**Preconditions**: Logged-in user; API mocked to return 500  
**Steps**:
1. Mock/intercept `GET /api/bookings` to return 500
2. Navigate to `/bookings`
**Expected Results**: "Couldn't load bookings" error state visible with Retry button  
**Business Rule**: UI gracefully handles API failures  
**Suggested Layer**: Component

---

### TC-308: POST /api/bookings with quantity = 0 returns 400
**Category**: Negative  
**Priority**: P1  
**Preconditions**: Valid auth token  
**Steps**:
1. `POST /api/bookings` with `quantity: 0`
**Expected Results**: 400 Bad Request; validation error  
**Business Rule**: Minimum quantity is 1  
**Suggested Layer**: API

---

### TC-309: POST /api/bookings with quantity > 10 returns 400
**Category**: Negative  
**Priority**: P1  
**Preconditions**: Valid auth token  
**Steps**:
1. `POST /api/bookings` with `quantity: 11`
**Expected Results**: 400 Bad Request; validation error  
**Business Rule**: Maximum quantity per booking is 10  
**Suggested Layer**: API

---

## Edge Cases (TC-400 – TC-499)

### TC-400: Book event with exactly 1 available seat (boundary)
**Category**: Edge Case  
**Priority**: P1  
**Preconditions**: Valid auth token; event with availableSeats = 1  
**Steps**:
1. Create a user event with `totalSeats: 1`
2. `POST /api/bookings` with `quantity: 1`
**Expected Results**: Booking created; event shows 0 available seats  
**Business Rule**: Seats reduce immediately on booking; boundary = 1  
**Suggested Layer**: API

---

### TC-401: Book maximum 10 tickets in a single booking
**Category**: Edge Case  
**Priority**: P1  
**Preconditions**: Valid auth token; event with ≥ 10 available seats  
**Steps**:
1. `POST /api/bookings` with `quantity: 10`
**Expected Results**: Booking created; `totalPrice` = price × 10; `quantity` = 10 in response  
**Business Rule**: Maximum quantity per booking is 10  
**Suggested Layer**: API

---

### TC-402: Creating 10th booking when all 9 existing are for the same event (same-event FIFO fallback)
**Category**: Edge Case  
**Priority**: P2  
**Preconditions**: Valid auth token; 9 bookings all for the same event  
**Steps**:
1. Create 9 bookings for the same event via API
2. Create a 10th booking for the same event
**Expected Results**: Booking succeeds using fallback path; oldest booking pruned; a seat is permanently decremented on the event  
**Business Rule**: Same-event FIFO fallback burns a seat to maintain seat count correctness (`sameEventFallback` branch in `bookingService.js:95`)  
**Suggested Layer**: API

---

### TC-403: Booking ref lookup is exact-match (case-sensitive)
**Category**: Edge Case  
**Priority**: P2  
**Preconditions**: Valid auth token; booking with known ref (e.g., `T-ABC123`)  
**Steps**:
1. `GET /api/bookings/ref/t-abc123` (lowercase)
**Expected Results**: 404 Not Found (refs are stored uppercase — lowercase lookup misses)  
**Business Rule**: Refs are generated uppercase; server does not normalize case  
**Suggested Layer**: API

---

### TC-404: Event with price = 0 — booking totalPrice is $0
**Category**: Edge Case  
**Priority**: P2  
**Preconditions**: Valid auth token; user-created event with price = 0  
**Steps**:
1. Create an event with `price: 0` via admin
2. `POST /api/bookings` for that event with `quantity: 3`
**Expected Results**: Booking created; `totalPrice` = 0; detail page shows "$0" as Total Paid  
**Business Rule**: `totalPrice = price × quantity`; price = 0 is valid  
**Suggested Layer**: API

---

### TC-405: Bookings list with exactly 9 bookings — all on one page, no pagination
**Category**: Edge Case  
**Priority**: P2  
**Preconditions**: Logged-in user; exactly 9 bookings  
**Steps**:
1. Create exactly 9 bookings
2. Navigate to `/bookings`
**Expected Results**: All 9 booking cards visible; pagination shows 1 of 1 (or is hidden)  
**Business Rule**: Max 9 bookings; default list limit = 10  
**Suggested Layer**: E2E

---

### TC-406: Cancelling one booking after hitting the 9-booking limit frees capacity for a new one
**Category**: Edge Case  
**Priority**: P1  
**Preconditions**: Valid auth token; 9 bookings exist  
**Steps**:
1. `DELETE /api/bookings/:id` for one booking
2. `POST /api/bookings` to create a replacement
**Expected Results**: New booking created successfully (count back to 9)  
**Business Rule**: FIFO limit is count-based; cancellation restores capacity  
**Suggested Layer**: API

---

### TC-407: customerName with exactly 2 characters (minimum boundary) is accepted
**Category**: Edge Case  
**Priority**: P2  
**Preconditions**: Valid auth token  
**Steps**:
1. `POST /api/bookings` with `customerName: "AB"`
**Expected Results**: 201 Created  
**Business Rule**: customerName minimum 2 characters  
**Suggested Layer**: API

---

### TC-408: customerName with 1 character (below minimum) is rejected
**Category**: Edge Case  
**Priority**: P2  
**Preconditions**: Valid auth token  
**Steps**:
1. `POST /api/bookings` with `customerName: "A"`
**Expected Results**: 400 Bad Request; validation error on customerName  
**Business Rule**: customerName minimum 2 characters  
**Suggested Layer**: API

---

## UI State (TC-500 – TC-599)

### TC-500: Bookings list shows skeleton cards during initial load
**Category**: UI State  
**Priority**: P2  
**Preconditions**: Logged-in user; network throttled  
**Steps**:
1. Throttle network to Slow 3G in DevTools
2. Navigate to `/bookings`
3. Observe UI before data arrives
**Expected Results**: `BookingCardSkeleton` placeholder elements visible during loading  
**Business Rule**: Loading state prevents layout shift  
**Suggested Layer**: Component

---

### TC-501: Bookings list shows empty state "No bookings yet" with Browse Events CTA
**Category**: UI State  
**Priority**: P1  
**Preconditions**: Logged-in user; zero bookings  
**Steps**:
1. Clear all bookings
2. Navigate to `/bookings`
**Expected Results**: "No bookings yet" heading; "Browse Events" button visible and links to `/events`  
**Business Rule**: Empty state guides user to book their first event  
**Suggested Layer**: E2E

---

### TC-502: "Clear all bookings" button shows "Clearing…" and is disabled while in-flight
**Category**: UI State  
**Priority**: P2  
**Preconditions**: Logged-in user; bookings exist; network throttled  
**Steps**:
1. Throttle network
2. Click "Clear all bookings" and accept dialog
3. Observe button label immediately after click
**Expected Results**: Button text changes to "Clearing…" and is disabled until request completes  
**Business Rule**: Disabled state prevents double-submit  
**Suggested Layer**: Component

---

### TC-503: Refund spinner appears immediately after clicking check button, lasts ~4 seconds
**Category**: UI State  
**Priority**: P1  
**Preconditions**: Logged-in user; one booking exists  
**Steps**:
1. Navigate to booking detail
2. Click "Check eligibility for refund?"
3. Immediately check for `#refund-spinner`
4. Wait for result
**Expected Results**: `#refund-spinner` visible immediately; replaced by `#refund-result` after ~4 seconds  
**Business Rule**: 4-second simulated check before revealing result  
**Suggested Layer**: E2E

---

### TC-504: Refund eligible result shows green banner with correct message
**Category**: UI State  
**Priority**: P1  
**Preconditions**: Logged-in user; booking with quantity = 1  
**Steps**:
1. Navigate to detail for a 1-ticket booking
2. Click refund check and wait
**Expected Results**: Green `#refund-result` banner: "Eligible for refund. Single-ticket bookings qualify for a full refund."  
**Business Rule**: quantity = 1 → eligible  
**Suggested Layer**: E2E

---

### TC-505: Refund ineligible result shows red banner including actual ticket count
**Category**: UI State  
**Priority**: P1  
**Preconditions**: Logged-in user; booking with quantity = 3  
**Steps**:
1. Navigate to detail for a 3-ticket booking
2. Click refund check and wait
**Expected Results**: Red `#refund-result` banner: "Not eligible for refund. Group bookings (3 tickets) are non-refundable."  
**Business Rule**: quantity > 1 → not eligible; message includes actual count  
**Suggested Layer**: E2E

---

### TC-506: Cancel Booking button only visible when booking status is "confirmed"
**Category**: UI State  
**Priority**: P1  
**Preconditions**: Logged-in user; confirmed booking  
**Steps**:
1. Navigate to `/bookings/:id`
**Expected Results**: "Cancel Booking" button is visible  
**Business Rule**: Button rendered conditionally: `booking.status === 'confirmed'`  
**Suggested Layer**: E2E  
**Notes**: Implicitly validated in TC-003; worth asserting explicitly

---

### TC-507: Confirm cancel dialog shows booking ref and seat count in description
**Category**: UI State  
**Priority**: P1  
**Preconditions**: Logged-in user; booking with known ref and quantity  
**Steps**:
1. Navigate to detail for a booking with ref `T-ABC123`, quantity = 2
2. Click "Cancel Booking"
**Expected Results**: Dialog title "Cancel this booking?"; description includes "T-ABC123" and "2 seat(s)"  
**Business Rule**: Dialog is informative before a destructive, irreversible action  
**Suggested Layer**: E2E

---

### TC-508: Booking detail shows loading spinner during data fetch
**Category**: UI State  
**Priority**: P2  
**Preconditions**: Logged-in user; network throttled  
**Steps**:
1. Throttle network
2. Navigate to `/bookings/:id`
**Expected Results**: Large spinner visible in center while booking data is loading  
**Business Rule**: Loading state on detail page  
**Suggested Layer**: Component

---

### TC-509: Breadcrumb on detail page shows booking ref and links back to /bookings
**Category**: UI State  
**Priority**: P2  
**Preconditions**: Logged-in user; one booking exists  
**Steps**:
1. Navigate to `/bookings/:id`
2. Inspect breadcrumb nav
**Expected Results**: "My Bookings / {bookingRef}" visible; "My Bookings" links to `/bookings`  
**Business Rule**: Navigation orientation  
**Suggested Layer**: E2E

---

### TC-510: Refund check button is replaced by spinner after click — cannot double-trigger
**Category**: UI State  
**Priority**: P2  
**Preconditions**: Logged-in user; one booking exists  
**Steps**:
1. Navigate to booking detail
2. Click "Check eligibility for refund?"
3. Immediately look for the button again
**Expected Results**: Button replaced by spinner (idle state no longer rendered); user cannot click again  
**Business Rule**: UI state machine: idle → checking → eligible/ineligible (one-shot, no back-transitions)  
**Suggested Layer**: E2E

---

### TC-511: "Clear all bookings" and helper text always visible when bookings exist
**Category**: UI State  
**Priority**: P2  
**Preconditions**: Logged-in user; at least one booking  
**Steps**:
1. Navigate to `/bookings` with bookings present
**Expected Results**: "Clear all bookings" link and "Do this often for clean test data." helper visible in the top-right corner  
**Business Rule**: Always-visible clear-all for test data cleanup  
**Suggested Layer**: E2E
