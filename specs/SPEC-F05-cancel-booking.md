*Written in the project chat before generation; committed to the repo later.*

# F5 – Student cancels a booking

## New words (simple)
- **Cutoff**: the last moment you are still allowed to do something. Here: a student may cancel only if the slot starts **120 minutes or more** from now.
- **Lead time**: minutes between now and the slot's start.
- **Soft delete**: we do not remove the booking row. We change its status to `cancelled_by_student`, so we keep a history.
- **Path parameter**: a value inside the URL, like the `7` in `/student/bookings/7/cancel`.
- **404 for someone else's booking**: we answer "not found" instead of "forbidden", so a student cannot learn which booking ids exist.

## Goal
On /student, each of the student's active bookings has a Cancel button. If the slot starts in 120 minutes or more, the booking becomes `cancelled_by_student` and the slot is open again (another student can book it). Otherwise it is refused and nothing changes. (FR-12)

Out of scope: instructor cancels a block (FR-05), showing past/cancelled bookings (FR-13).

## Cases (Given-When-Then)
Booking for a slot on 2026-11-03 starting 14:00 Riyadh (11:00 UTC).
1. **SC-11 boundary, happy**: now = 12:00 Riyadh (09:00 UTC, exactly 120 min). Cancel → succeeds, status `cancelled_by_student`, the slot is listed as open again, and another student can book it.
2. **SC-12 boundary, failure**: now = 12:01 Riyadh (09:01 UTC, 119 min). Cancel → 400 "Too late to cancel: less than 120 minutes before the start", booking still `active`.
3. **Not yours**: student B tries to cancel student A's booking → 404, unchanged.
4. **Security**: an instructor POSTs the cancel URL → 403, unchanged.
5. **Already cancelled**: cancelling twice → 400 "This booking is not active".

## Files
- app/domain/bookings.py (add check_cancellable)
- app/routes/pages.py (new POST /student/bookings/{booking_id}/cancel; booking id in the My bookings rows)
- app/web/templates/student_home.html (Cancel button)
- tests/test_f5.py (new)

No model change, so no database reset needed this time.

## DevAI prompt
```
Feature F5: a student cancels their own booking, with a 120-minute cutoff. Windows, Python 3.14. Work only in this project folder.

First READ the existing code: app/models/models.py, app/domain/bookings.py, app/domain/constants.py, app/timeutil.py, app/auth/deps.py, app/routes/pages.py, app/web/templates/student_home.html, tests/test_f4.py. Reuse existing names and helpers (as_utc, to_riyadh, request.app.state.clock, require_role, get_db, student_page). Do not change the models. All F1-F4 tests must still pass without changing them.

1. app/domain/bookings.py (standard library only; never call datetime.now() here). Add:
   check_cancellable(slot_start_utc, now_utc): both must be timezone-aware (raise ValueError if naive). If slot_start_utc - now_utc < timedelta(minutes=CANCEL_CUTOFF_MIN) raise BookingError("Too late to cancel: less than 120 minutes before the start"). Exactly 120 minutes is allowed. Use the constant from app/domain/constants.py.

2. app/routes/pages.py:
   - student_booking_rows: also include the booking "id" in each row.
   - New POST /student/bookings/{booking_id}/cancel with require_role("student"). booking_id is an int path parameter.
     Steps: load the booking. If it does not exist OR its student_id is not the logged-in user -> 404 (same answer for both). If its status is not "active" -> show student_home.html with "This booking is not active", status 400. Load its slot; call check_cancellable(as_utc(slot.start_utc), request.app.state.clock()). On BookingError -> show student_home.html with the message, status 400, change nothing. Otherwise set booking.status = "cancelled_by_student", commit, and 303 redirect to /student.
     Do not delete the booking row.

3. app/web/templates/student_home.html: in "My bookings", add next to each booking a small form: POST to /student/bookings/{{ booking.id }}/cancel with a "Cancel" button. Minimal content, keep everything else.

4. Empty __init__.py files are fine. .gitignore already exists: do not replace it, only append lines if really needed. Do not delete or edit ohb.db.

5. tests/test_f5.py (temp DB + create_app + seed like tests/test_f4.py). Insert directly: a block for the first seeded instructor on 2026-11-03 11:00-12:00 UTC (14:00-15:00 Riyadh), L=15, location "Room 2A", status "open", with its 4 slots. Insert an "active" booking by student A for the 11:00 UTC slot. Set client.app.state.clock per test.
   a. SC-11: clock 2026-11-03 09:00 UTC (exactly 120 min). Student A cancels -> 303 to /student; booking status is "cancelled_by_student"; the row still exists; GET /student shows the slot form (name="slot_id" value="<slot id>") again; then student B books that slot via POST /student/bookings -> 303, and there is 1 active booking (B's).
   b. SC-12: clock 2026-11-03 09:01 UTC (119 min). Cancel -> 400, page contains "Too late to cancel: less than 120 minutes before the start", status still "active".
   c. student B tries to cancel A's booking -> 404, status still "active".
   d. unknown booking id 99999 -> 404.
   e. instructor posts the cancel URL -> 403, status still "active".
   f. cancel twice (clock 2026-11-01 08:00 UTC): first 303, second 400 with "This booking is not active".
   Also domain tests for check_cancellable: 120 min ok, 119 min error, 121 min ok, slot already started error, naive datetime -> ValueError.

When done, run exactly:
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\python -m pytest -q
Fix failures until all tests pass. Show me the final test output and the list of changed files.
```


