*Written in the project chat before generation; committed to the repo later.*

# F8 – No overlapping bookings for one student (FR-11)

## New words (simple)
- **Overlap**: two time ranges share at least one minute. With half-open intervals [s, e) (from F3), 10:00–10:15 and 10:15–10:30 only **touch**, so they do NOT overlap.
- **Overlap test**: A and B overlap when `A.start < B.end and B.start < A.end`. Same formula as blocks in F3.
- **Clash**: the existing booking that overlaps. The error message names it, so the student knows which one.

## Goal
A student cannot hold two active bookings whose times overlap, even with different instructors. If the new slot overlaps one of their active bookings, refuse with a message that names the clashing booking (instructor, date, Riyadh time). This is the last booking rule (FR-07 needs FR-08 to FR-11 to all pass).

Same pattern as F7: one query plus one domain check. No model change, no database reset.

## Cases (Given-When-Then), now = 2026-11-01 08:00 UTC
Times below are Riyadh.
1. **SC-08 boundary, happy** (2026-11-03): Lina has 10:00–10:15 with Dr. Omar → books 10:15–10:30 with Dr. Sara → accepted (they only touch).
2. **SC-09 failure** (2026-11-04): Lina has 10:00–10:20 with Dr. Omar → books 10:15–10:30 with Dr. Sara → 400 "This overlaps your booking with Dr. Omar Khalid on 2026-11-04 10:00-10:20", nothing saved.
3. **Cancelled doesn't clash**: the 10:00–10:20 booking is `cancelled_by_student` → 10:15–10:30 is accepted.
4. **Other students don't clash**: Yousef's booking doesn't block Lina.

## Files
- app/domain/bookings.py (add check_no_overlap)
- app/routes/pages.py (query in POST /student/bookings)
- tests/test_f8.py (new)

## DevAI prompt
```
Feature F8: a student may not hold two active bookings whose times overlap, even with different instructors. Windows, Python 3.14. Work only in this project folder.

First READ the existing code: app/domain/bookings.py, app/routes/pages.py, app/timeutil.py, app/models/models.py, tests/test_f7.py. Reuse existing names and helpers (as_utc, to_riyadh, request.app.state.clock). Do not change the models. All F1-F7 tests must still pass without changing them.

1. app/domain/bookings.py (standard library only; never call datetime.now() here). Add:
   check_no_overlap(new_start_utc, new_end_utc, existing): existing is a list of (start_utc, end_utc, description) for the student's active bookings. All datetimes must be timezone-aware (raise ValueError if naive). Half-open [s, e): two ranges overlap when new_start_utc < end and start < new_end_utc. For the first one that overlaps raise BookingError(f"This overlaps your booking {description}"). Touching ranges are allowed.

2. app/routes/pages.py, POST /student/bookings: after the existing F7 instructor-limit check and before adding the Booking:
   load this student's bookings with Booking.status == "active" and Slot.start_utc > now, joined Booking -> Slot -> Block -> User (the instructor), in one select.
   For each, build description = f"with {instructor name} on {date} {start}-{end}" where date is YYYY-MM-DD and start/end are HH:MM, all in Riyadh time via to_riyadh. Pass times through as_utc.
   Call check_no_overlap(as_utc(slot.start_utc), as_utc(slot.end_utc), that list). On BookingError show student_home.html with the message, status 400, save nothing (reuse the existing BookingError handling).
   Keep every other check and its order unchanged.

3. Empty __init__.py files are fine. .gitignore already exists: do not replace it, only append lines if really needed. Do not delete or edit ohb.db.

4. tests/test_f8.py (temp DB + create_app + seed like tests/test_f7.py, clock frozen at 2026-11-01 08:00 UTC). Insert directly in the DB:
   - Block SARA for the first seeded instructor: 2026-11-03 07:00-08:00 UTC, L=15, 4 slots, "Room 2A".
   - Block OMAR15 for the second seeded instructor: 2026-11-03 07:00-07:30 UTC, L=15, 2 slots, "Room 3B".
   - Block OMAR20 for the second seeded instructor: 2026-11-04 07:00-08:00 UTC, L=20, 3 slots, "Room 3B".
   - Block SARA4 for the first seeded instructor: 2026-11-04 07:00-08:00 UTC, L=15, 4 slots, "Room 2A".
   (Blocks are inserted directly, so the F3 overlap rule for blocks does not apply here.)
   Student A = first seeded student, student B = second.
   a. SC-08 touching: A has an active booking on OMAR15 slot 1 (07:00-07:15 UTC). A books SARA slot 2 (07:15-07:30) -> 303.
   b. SC-09 overlap: A has an active booking on OMAR20 slot 1 (2026-11-04 07:00-07:20 UTC). A books SARA4 slot 2 (07:15-07:30) -> 400, page contains "This overlaps your booking with Dr. Omar Khalid on 2026-11-04 10:00-10:20", A still has 1 booking.
   c. same exact time, other instructor: A has OMAR15 slot 1; A books SARA slot 1 (07:00-07:15) -> 400 with "This overlaps your booking with Dr. Omar Khalid".
   d. cancelled does not clash: A has OMAR20 slot 1 with status "cancelled_by_student". A books SARA4 slot 2 -> 303.
   e. other students do not clash: B has OMAR20 slot 1 active. A books SARA4 slot 2 -> 303.
   Also domain tests for check_no_overlap: touching before and after pass; partial overlap, same range, and new range inside an existing one raise BookingError containing the description; empty list passes; naive datetime -> ValueError.

When done, run exactly:
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\python -m pytest -q
Fix failures until all tests pass. Show me the final test output and the list of changed files.
```

