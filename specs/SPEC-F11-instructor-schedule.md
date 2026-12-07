*Written in the project chat before generation; committed to the repo later.*

# F11 – Instructor schedule (FR-14)

## New words (simple)
- **Schedule**: the instructor's list of future blocks, slot by slot.
- **Slot state**: what is going on with one slot:
  - **open**: nobody holds it (a cancelled-by-student booking does not count).
  - **booked**: it has an `active` booking. We show the student's name and topic.
  - **cancelled**: the whole block is cancelled (F10).
- **Upcoming block**: a block that has not ended yet (its end is after now). A block that is happening right now still shows.

## Goal
On /instructor, "Your blocks" becomes a schedule: only blocks that have not ended, earliest first. Under each block, every slot shows its time (Riyadh), its state, and for booked slots the student's name and topic. Display only: nothing in the database changes.

Last skipped feature from REQUIREMENTS. No model change, no database reset.

## Cases (Given-When-Then), now = 2026-11-01 08:00 UTC
1. **Happy**: Dr. Sara's block on 2026-11-03 has slot 10:00 booked by Lina with topic "HW1" → the schedule shows "10:00", "booked", "Lina Hassan" and "HW1".
2. **Cancelled booking shows as open**: the 10:15 slot only has a `cancelled_by_student` booking → it shows "open" and not that student's name.
3. **Cancelled block**: every slot of a cancelled block shows "cancelled".
4. **Boundary**: a block that ended exactly now is hidden; a block that started before now but ends later still shows.
5. **Privacy (failure)**: Dr. Omar's bookings never appear on Dr. Sara's schedule.
6. **Security**: a student GET /instructor still gets 403.

## Files
- app/routes/pages.py (block_rows → schedule with slot states)
- app/web/templates/instructor_home.html (slot list with state, student, topic)
- tests/test_f11.py (new)

## DevAI prompt
```
Feature F11: the instructor schedule on /instructor. Each upcoming block lists its slots with their state (open / booked / cancelled), and for booked slots the student's name and topic. Display only: it must not change the database. Windows, Python 3.14. Work only in this project folder.

First READ the existing code: app/routes/pages.py (block_rows, instructor_page), app/web/templates/instructor_home.html, app/timeutil.py, tests/test_f3_web.py, tests/test_f10.py. Reuse existing names and helpers (as_utc, to_riyadh, request.app.state.clock). Do not change the models. All F1-F10 tests must still pass without changing them.

1. app/routes/pages.py, block_rows(db, user, now):
   - Keep only this instructor's blocks whose as_utc(end_utc) > now. Sort by start, earliest first.
   - Keep the existing row keys (id, date, start, end, location, status, can_cancel).
   - Replace "slots" (today a list of time strings) with a list of dicts, earliest first: start, end (HH:MM Riyadh via to_riyadh), state, student, topic.
     state = "cancelled" if the block status is "cancelled"; else "booked" if the slot has a Booking with status "active"; else "open".
     student and topic come from that active booking (student = the student's User.name); empty strings otherwise.
     Load the slots with an outer join to the active booking and its student (one query per block is fine).
   - Change nothing else in the routes.

2. app/web/templates/instructor_home.html: in "Your blocks", keep the block line, the "(cancelled)" mark and the Cancel block form. Replace the "Slots: ..." line with a nested list: one <li> per slot showing "start-end: state", and for booked slots " - student (topic)" (leave out the topic part when the topic is empty). Empty list shows "No upcoming blocks.". Keep the publish form and logout button unchanged. Minimal content.

3. Empty __init__.py files are fine. .gitignore already exists: do not replace it, only append lines if really needed. Do not delete or edit ohb.db.

4. tests/test_f11.py (temp DB + create_app + seed like tests/test_f10.py, clock frozen at 2026-11-01 08:00 UTC). Insert directly in the DB. Sara = first seeded instructor, Omar = second; A = first seeded student (Lina Hassan), B = second (Yousef Ali).
   - Block SARA: Sara, 2026-11-03 07:00-08:00 UTC, L=15, 4 slots, "Room 2A", "open".
     Bookings: A "active" on slot 1 topic "HW1"; B "cancelled_by_student" on slot 2 topic "T-gone".
   - Block SARA_CANCELLED: Sara, 2026-11-04 07:00-07:30 UTC, L=15, 2 slots, status "cancelled".
   - Block SARA_ENDED: Sara, 2026-11-01 07:30-08:00 UTC (ends exactly at now), L=15, 2 slots, "Room 9Z".
   - Block SARA_RUNNING: Sara, 2026-11-01 07:45-08:15 UTC (started, not ended), L=15, 2 slots, "Room 7R".
   - Block OMAR: Omar, 2026-11-03 09:00-09:30 UTC, L=15, 2 slots; B "active" on slot 1 topic "T-omar".
   Log in as Sara and GET /instructor:
   a. happy: page contains "10:00-10:15: booked", "Lina Hassan" and "HW1".
   b. page contains "10:15-10:30: open" and does NOT contain "T-gone" or "Yousef Ali".
   c. the SARA_CANCELLED slots show "cancelled" (page contains "10:00-10:15: cancelled").
   d. boundary: page does NOT contain "Room 9Z" (ended exactly now) and DOES contain "Room 7R" (still running).
   e. privacy: page does NOT contain "T-omar".
   f. order: SARA_RUNNING appears before SARA, and SARA before SARA_CANCELLED in the page text.
   g. display only: booking count and statuses are the same before and after GET /instructor.
   h. a student GET /instructor -> 403.

When done, run exactly:
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\python -m pytest -q
Fix failures until all tests pass. Show me the final test output and the list of changed files.
```


