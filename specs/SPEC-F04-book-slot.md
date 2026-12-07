*Written in the project chat before generation; committed to the repo later.*

# F4 – Student books a slot

## New words (simple)
- **Open slot**: a slot in the future, in a block that is not cancelled, with no active booking.
- **Active booking**: a booking with status `active` (not cancelled).
- **Unique index**: a database rule that says "this value may appear only once". Ours says: one slot can have only one active booking.
- **Partial index**: an index that only looks at some rows. Ours only looks at rows where `status = 'active'`, so a cancelled booking does not block a new one.
- **IntegrityError**: the error the database raises when a rule like the unique index is broken.
- **Race condition**: two people press "Book" at almost the same moment. A normal "is it free?" check can say yes to both. The unique index makes sure only one wins.
- **409 Conflict**: "your request clashes with the current state", e.g. the slot was just taken.

## Goal
A logged-in student sees open slots on /student, grouped by instructor, in Riyadh time, and books one with an optional topic (max 200 characters). A slot can never get two active bookings. The student also sees their own bookings.

Out of scope for F4: booking window (FR-08), limit per instructor (FR-10), overlap between a student's bookings (FR-11), cancelling.

## Cases (Given-When-Then), now = 2026-11-01 08:00 UTC
1. **Happy**: Given an open slot 2026-11-03 10:00 Riyadh with Dr. Sara, when Lina books it with topic "HW1 question", then there is 1 active booking, /student lists it under "My bookings", and the slot is no longer in the open list.
2. **Failure (SC-10 style)**: Given Lina has booked that slot, when Yousef tries to book it, then he sees "This slot was just booked by someone else" (409) and there is still only 1 booking.
3. **Boundary**: a topic of exactly 200 characters is accepted; 201 characters is rejected with "topic must be at most 200 characters" and nothing is saved.
4. **Past slot**: a slot that starts at or before now is not listed and cannot be booked ("This slot is no longer available").
5. **Security**: an instructor POST /student/bookings gets 403 and no booking is saved.

## Files
- app/models/models.py (partial unique index on Booking)
- app/domain/bookings.py (new, standard library only)
- app/routes/pages.py (GET /student lists slots + my bookings, new POST /student/bookings)
- app/web/templates/student_home.html
- tests/test_f4.py (new)

## DevAI prompt
```
Feature F4: a student books an office-hours slot. Windows, Python 3.14. Work only in this project folder.

First READ the existing code: app/main.py, app/models/models.py, app/domain/blocks.py, app/domain/constants.py, app/timeutil.py, app/auth/deps.py, app/routes/pages.py, app/web/templates/student_home.html, app/web/templates/instructor_home.html, tests/test_f3_web.py. Reuse existing names and helpers (as_utc, to_riyadh, request.app.state.clock, require_role, get_db). All F1, F2 and F3 tests must still pass without changing them.

1. app/models/models.py: on Booking add a partial unique index so a slot can have only ONE active booking:
   Index("uq_booking_active_slot", "slot_id", unique=True, sqlite_where=text("status = 'active'"))
   Put it in Booking.__table_args__. Do not change any other column or model.

2. app/domain/bookings.py (standard library only; never call datetime.now() here):
   - class BookingError(ValueError) with a user-facing message.
   - clean_topic(topic) -> str: strip spaces; empty is allowed; if longer than TOPIC_MAX_CHARS raise BookingError("topic must be at most 200 characters"). Use the constant from app/domain/constants.py.
   - check_slot_bookable(slot_start_utc, block_status, now_utc): both datetimes must be timezone-aware (raise ValueError if naive). If block_status == "cancelled" or slot_start_utc <= now_utc raise BookingError("This slot is no longer available").

3. app/routes/pages.py:
   - GET /student (require_role("student")): show
     a) "Open slots": slots whose start > now (request.app.state.clock()), whose block status != "cancelled", and that have no booking with status "active". Group them by instructor name. For each slot show date, start-end in Riyadh time (HH:MM via to_riyadh), and location, plus a small form: POST /student/bookings with a hidden input name="slot_id" value="<slot id>", a text input name="topic" maxlength="200", and a "Book" button.
     b) "My bookings": this student's active bookings: date, start-end (Riyadh), instructor name, location, topic.
   - POST /student/bookings (require_role("student")). Form fields slot_id and topic, both Form("") optional so the role check always runs first.
     Steps: bad or unknown slot_id -> 404. clean_topic. Load the slot and its block, check_slot_bookable with as_utc(slot.start_utc) and now. If the slot already has an active booking -> 409 with "This slot was just booked by someone else". Otherwise add Booking(slot_id, student_id=user.id, topic, status="active") and commit.
     If the commit raises sqlalchemy.exc.IntegrityError (two students at the same moment): db.rollback() and return the same 409 message.
     On BookingError: status 400 with its message. On any error show student_home.html again with the message in <p class="error">, and save nothing.
     On success: 303 redirect to /student.

4. app/web/templates/student_home.html: add the two sections. Minimal content, keep the logout button. Only small additions to style.css if needed.

5. Empty __init__.py files are fine. .gitignore already exists: do not replace it, only append lines if really needed. Do not delete or edit ohb.db.

6. tests/test_f4.py (temp DB + create_app + seed like tests/test_f3_web.py, clock frozen at 2026-11-01 08:00 UTC). Create the block by inserting a Block (instructor = first seeded instructor, 2026-11-03 07:00-08:00 UTC, L=15, location "Room 2A", status "open") and its 4 Slots directly in the DB. Students: the two seeded students.
   a. happy: student A GET /student shows the instructor's name, "10:00" and "Room 2A"; books the 10:00 slot with topic "HW1 question" -> 303 to /student; DB has 1 active booking for that slot by student A; GET /student shows "HW1 question" under My bookings and no longer contains the booking form for that slot id.
   b. failure: after (a), student B books the same slot -> 409, page contains "This slot was just booked by someone else", DB still has exactly 1 booking.
   c. database guard: insert two Booking rows with status "active" for the same slot directly in one session -> commit raises IntegrityError. A "cancelled" booking plus one "active" booking for the same slot is allowed.
   d. boundary: topic of exactly 200 characters -> 303 and saved; topic of 201 characters -> 400, "topic must be at most 200 characters", 0 bookings.
   e. past slot: set the clock to the slot start exactly (2026-11-03 07:00 UTC); that slot is not listed on /student, and POST -> 400 "This slot is no longer available", 0 bookings.
   f. security: logged-in instructor POST /student/bookings with a valid slot_id -> 403, 0 bookings.
   g. unknown slot_id 99999 -> 404, 0 bookings.
   Also add domain tests for clean_topic and check_slot_bookable (200 ok, 201 error, start == now error, cancelled block error, naive datetime -> ValueError).

When done, run exactly:
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\python -m pytest -q
Fix failures until all tests pass. Show me the final test output and the list of changed files.
```


