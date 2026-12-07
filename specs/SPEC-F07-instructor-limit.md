*Written in the project chat before generation; committed to the repo later.*

# F7 – Max 2 active bookings per instructor (FR-10)

## New words (simple)
- **Active booking** (from REQUIREMENTS): status `active` AND its slot has not started yet. A past booking or a cancelled one does not count.
- **Limit**: `MAX_ACTIVE_PER_INSTRUCTOR` = 2. A student may hold at most 2 active bookings with the **same** instructor. With a different instructor, they start again from 0.
- **Count query**: asking the database "how many rows match?" instead of loading them all.

## Goal
When a student books, count their active future bookings with the slot's instructor. If they already have 2, refuse with "You already have 2 active bookings with this instructor" and save nothing. Booking with another instructor still works.

Smallest skipped rule left: one count query plus one check. No model change, no database reset.

## Cases (Given-When-Then), now = 2026-11-01 08:00 UTC
Dr. Sara and Dr. Omar each have a block on 2026-11-03 with 4 open slots.
1. **Boundary, happy**: Lina has 1 active booking with Dr. Sara → she books a 2nd one with Dr. Sara → accepted (exactly at the limit).
2. **SC-07 failure**: Lina has 2 active bookings with Dr. Sara → a 3rd with Dr. Sara is rejected (400, limit message), still 2 bookings. A booking with Dr. Omar still works.
3. **Cancelled doesn't count**: 1 active + 1 `cancelled_by_student` with Dr. Sara → a new one with Dr. Sara is accepted.
4. **Past doesn't count**: 1 active booking for a slot that already started + 1 future active with Dr. Sara → a new future one with Dr. Sara is accepted.

## Files
- app/domain/bookings.py (add check_instructor_limit)
- app/routes/pages.py (count query in POST /student/bookings)
- tests/test_f7.py (new)

## DevAI prompt
```
Feature F7: a student may hold at most MAX_ACTIVE_PER_INSTRUCTOR (2) active bookings with the same instructor. Windows, Python 3.14. Work only in this project folder.

First READ the existing code: app/domain/constants.py, app/domain/bookings.py, app/routes/pages.py, app/models/models.py, tests/test_f6.py. Reuse existing names and helpers. Do not change the models. All F1-F6 tests must still pass without changing them.

1. app/domain/bookings.py (standard library only; never call datetime.now() here). Add:
   check_instructor_limit(active_count): if active_count >= MAX_ACTIVE_PER_INSTRUCTOR raise BookingError("You already have 2 active bookings with this instructor"). Use the constant, do not repeat the number in the comparison.

2. app/routes/pages.py, POST /student/bookings: after the existing check_slot_bookable and the existing "slot already booked" check, and before adding the Booking:
   count this student's bookings where Booking.student_id == user.id AND Booking.status == "active" AND the booking's slot start is after now AND the slot's block has the same instructor_id as the block being booked. Use one select(func.count()) query with joins Booking -> Slot -> Block. Use the same "now" (request.app.state.clock()) as the other checks.
   Call check_instructor_limit(count). On BookingError show student_home.html with the message, status 400, save nothing (this is already how BookingError is handled; reuse it).
   Keep every other check and its order unchanged.

3. Empty __init__.py files are fine. .gitignore already exists: do not replace it, only append lines if really needed. Do not delete or edit ohb.db.

4. tests/test_f7.py (temp DB + create_app + seed like tests/test_f6.py, clock frozen at 2026-11-01 08:00 UTC). Insert directly in the DB:
   - Block SARA for the first seeded instructor: 2026-11-03 07:00-08:00 UTC, L=15, 4 slots, "Room 2A", status "open".
   - Block OMAR for the second seeded instructor: 2026-11-03 09:00-10:00 UTC, L=15, 4 slots, "Room 3B", status "open".
   - Block PAST for the first seeded instructor: 2026-10-30 07:00-07:30 UTC, L=15, 2 slots, status "open".
   Student A = first seeded student. Insert any "pre-existing" bookings directly as Booking rows.
   a. boundary: A has 1 active booking on SARA slot 1. A books SARA slot 2 via POST /student/bookings -> 303; A now has 2 active bookings.
   b. SC-07: A has active bookings on SARA slots 1 and 2. A books SARA slot 3 -> 400, page contains "You already have 2 active bookings with this instructor", still 2 bookings. Then A books OMAR slot 1 -> 303, 3 bookings in total.
   c. cancelled does not count: A has SARA slot 1 "active" and SARA slot 2 "cancelled_by_student". A books SARA slot 3 -> 303.
   d. past does not count: A has an "active" booking on PAST slot 1 and an "active" booking on SARA slot 1. A books SARA slot 2 -> 303.
   e. other students do not count: student B has 2 active bookings with SARA; A books SARA slot 3 -> 303.
   Also domain tests: check_instructor_limit(0) and (1) pass, (2) and (3) raise BookingError with the message.

When done, run exactly:
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\python -m pytest -q
Fix failures until all tests pass. Show me the final test output and the list of changed files.
```


