*Written in the project chat before generation; committed to the repo later.*

# F9 – My bookings: upcoming, past and status (FR-13)

## New words (simple)
- **Upcoming booking**: its slot starts after now.
- **Past booking**: its slot starts at or before now.
- **Status label**: a friendly word for the status in the database:
  - `active` → "Booked"
  - `cancelled_by_student` → "Cancelled by you"
  - `cancelled_by_instructor` → "Cancelled by instructor" (this status arrives in F10, when an instructor cancels a block)
- **Read-only feature**: it only shows data. It never changes the database.

## Goal
On /student, "My bookings" shows two lists: **Upcoming** (earliest first) and **Past** (newest first). Each row shows date, start–end (Riyadh), instructor, location, topic and status label. Cancelled bookings stay visible. The Cancel button appears only on upcoming bookings that are still `active`.

Why now: it is display only (smallest step), and F10 (instructor cancels a block) needs students to see "Cancelled by instructor".

No model change, no database reset.

## Cases (Given-When-Then), now = 2026-11-01 08:00 UTC
1. **Happy**: Lina has an active booking on 2026-11-03 10:00 Riyadh → it appears under Upcoming with "Booked" and a Cancel button.
2. **Cancelled stays visible**: a `cancelled_by_student` upcoming booking appears with "Cancelled by you" and **no** Cancel button.
3. **Boundary**: a booking whose slot starts exactly now appears under Past, not Upcoming, and has no Cancel button.
4. **Privacy (failure)**: Yousef's bookings never appear on Lina's page.
5. **Security**: an instructor GET /student still gets 403.

## Files
- app/routes/pages.py (student_booking_rows → upcoming + past, all statuses)
- app/web/templates/student_home.html (two lists, status label, Cancel only when allowed)
- tests/test_f9.py (new)

## DevAI prompt
```
Feature F9: "My bookings" on /student shows upcoming and past bookings with their status. Display only: it must not change the database. Windows, Python 3.14. Work only in this project folder.

First READ the existing code: app/routes/pages.py (student_booking_rows, student_page), app/web/templates/student_home.html, app/timeutil.py, tests/test_f4.py, tests/test_f5.py. Reuse existing names and helpers (as_utc, to_riyadh, request.app.state.clock). Do not change the models. All F1-F8 tests must still pass without changing them.

1. app/routes/pages.py:
   - Add STATUS_LABELS = {"active": "Booked", "cancelled_by_student": "Cancelled by you", "cancelled_by_instructor": "Cancelled by instructor"}. Unknown status -> show the raw status.
   - Change student_booking_rows(db, user, now) to load ALL of this student's bookings (any status), joined Booking -> Slot -> Block -> User (instructor), and return {"upcoming": [...], "past": [...]}.
     Upcoming = as_utc(slot.start_utc) > now, sorted earliest first. Past = start <= now, sorted newest first.
     Each row: id, date (YYYY-MM-DD), start, end (HH:MM, Riyadh via to_riyadh), instructor, location, topic, status_label, can_cancel.
     can_cancel = True only for upcoming rows with status "active". (The 120-minute cutoff from F5 is still checked in the cancel route; do not change that route.)
   - student_page passes request.app.state.clock() as now and gives the template "upcoming" and "past" instead of "bookings".
   - Change nothing else in the routes.

2. app/web/templates/student_home.html: replace the "My bookings" list with:
   <h3>My bookings</h3>
   <section id="upcoming"><h4>Upcoming</h4> ... </section>
   <section id="past"><h4>Past</h4> ... </section>
   Each row shows date, start-end, instructor, location, topic (if any) and the status label. Show the existing Cancel form (POST /student/bookings/{{ id }}/cancel) only when can_cancel is true. Empty lists show "No upcoming bookings." / "No past bookings.". Keep the open slots section and the logout button unchanged. Minimal content.

3. Empty __init__.py files are fine. .gitignore already exists: do not replace it, only append lines if really needed. Do not delete or edit ohb.db.

4. tests/test_f9.py (temp DB + create_app + seed like tests/test_f7.py, clock frozen at 2026-11-01 08:00 UTC). Insert directly in the DB:
   - Block FUTURE for the first seeded instructor: 2026-11-03 07:00-08:00 UTC, L=15, 4 slots, "Room 2A".
   - Block PAST for the first seeded instructor: 2026-10-30 07:00-07:30 UTC, L=15, 2 slots, "Room 2A".
   - Block NOW for the second seeded instructor: 2026-11-01 08:00-08:30 UTC, L=15, 2 slots, "Room 3B" (slot 1 starts exactly at the frozen now).
   Student A = first seeded student, student B = second. Insert bookings directly with topic text that is unique per test.
   To check which list a row is in, split the page text at 'id="past"': the part before is Upcoming, the part after is Past.
   a. happy: A has an "active" booking on FUTURE slot 1, topic "T-active". It is in Upcoming, shows "Booked" and "10:00", and the page contains action="/student/bookings/<id>/cancel".
   b. A has a "cancelled_by_student" booking on FUTURE slot 2, topic "T-cancelled". It is in Upcoming, shows "Cancelled by you", and the page does NOT contain the cancel action for that booking id.
   c. A has a "cancelled_by_instructor" booking on FUTURE slot 3 -> shows "Cancelled by instructor", no cancel action.
   d. A has an "active" booking on PAST slot 1, topic "T-past". It is in Past, not in Upcoming, no cancel action.
   e. boundary: A has an "active" booking on NOW slot 1 (starts exactly at now), topic "T-now". It is in Past, no cancel action.
   f. privacy: B has a booking on FUTURE slot 4 with topic "T-other-student". A's page does not contain "T-other-student".
   g. ordering: with bookings on PAST slot 1 and PAST slot 2, Past shows slot 2 (10:15) before slot 1 (10:00).
   h. display only: the number of bookings and their statuses are the same before and after GET /student.
   i. an instructor GET /student -> 403.

When done, run exactly:
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\python -m pytest -q
Fix failures until all tests pass. Show me the final test output and the list of changed files.
```


