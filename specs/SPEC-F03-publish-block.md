*Written in the project chat before generation; committed to the repo later.*

# F3 – Instructor publishes a block, slots are generated

## New words (simple)
- **Block**: one stretch of office hours, e.g. Tuesday 10:00–11:00.
- **Slot**: one bookable piece of a block, e.g. 10:00–10:15.
- **UTC**: the world's base clock. We always store UTC in the database.
- **Riyadh time**: UTC+3, no daylight saving. We show this to people.
- **Time zone aware**: a time that knows its zone ("10:00 UTC"). A **naive** time has no zone ("10:00"). SQLite gives back naive times, so we put "UTC" back on when we read them.
- **Domain function**: pure rules code. It does not touch the web or the database, so it is easy to test.
- **Injected clock / `now` parameter**: we pass "now" into the function instead of reading the computer clock inside it. Then a test can pick any "now".
- **Half-open interval [s, e)**: includes the start, excludes the end. So 10:00–11:00 and 11:00–12:00 do NOT overlap.
- **zoneinfo / tzdata**: Python's time zone tool / the time zone list. Windows has no list built in, so we install `tzdata`.

## Goal
A logged-in instructor fills a form (date, start, end in Riyadh time, slot length, location). If valid, the block and its slots are saved in UTC and shown on /instructor in Riyadh time. If not valid, the reason is shown and nothing is saved.

## Rules (FR-03, FR-04)
- Slot length must be 10, 15, 20 or 30.
- End must be after start (same date: the form has one date field).
- Block length 30–240 minutes (both included).
- Start must be in the future (start == now is rejected).
- No overlap with the same instructor's non-cancelled blocks, using [s, e).
- Slots = floor(length ÷ L), from the block start; leftover minutes are not a slot.

## Cases (Given-When-Then), now = 2026-11-01 08:00 UTC
1. **SC-01 happy**: Given an instructor, when they publish 2026-11-03 10:00–11:00 Riyadh, L=15, then 4 slots exist, stored 07:00, 07:15, 07:30, 07:45 UTC, and /instructor shows 10:00, 10:15, 10:30, 10:45.
2. **SC-02 boundary**: 10:00–10:50, L=15 gives 3 slots (10:00, 10:15, 10:30); the leftover 5 minutes are not a slot.
3. **SC-03 failure**: L=25 is rejected with "slot length must be 10, 15, 20 or 30", status 400, 0 blocks and 0 slots saved.
4. **Overlap boundary**: existing 10:00–11:00; a new 11:00–12:00 is accepted; a new 10:30–11:30 is rejected.
5. **Security (from F2)**: a student POST /instructor/blocks gets 403 and no rows are added.

## Files
- requirements.txt (append tzdata)
- app/domain/blocks.py (new, standard library only)
- app/timeutil.py (new: Riyadh <-> UTC, fix naive times)
- app/main.py (clock on app.state)
- app/routes/pages.py (real POST /instructor/blocks, GET /instructor lists blocks)
- app/web/templates/instructor_home.html (form + list)
- tests/test_f3_domain.py, tests/test_f3_web.py (new)

## DevAI prompt
```
Feature F3: an instructor publishes an office-hours block and the slots are generated. Windows, Python 3.14. Work only in this project folder.

First READ the existing code: app/main.py, app/db.py, app/models/models.py, app/domain/constants.py, app/auth/deps.py, app/routes/pages.py, app/web/templating.py, app/web/templates/instructor_home.html, tests/test_f2.py. Reuse existing names. Do not change the models. All F1 and F2 tests must still pass without changing them.

1. requirements.txt: add tzdata. Keep the existing lines.

2. app/domain/blocks.py (standard library only; never call datetime.now() here):
   - class BlockError(ValueError) carrying a user-facing message.
   - plan_block(start_utc, end_utc, slot_length_min, now_utc, existing_blocks) -> list of (slot_start, slot_end).
     All datetimes must be timezone-aware UTC; raise ValueError if one is naive.
     existing_blocks is a list of (start_utc, end_utc) of this instructor's non-cancelled blocks.
     Check in this order and raise BlockError with these exact messages:
       a. slot_length_min not in ALLOWED_SLOT_LENGTHS -> "slot length must be 10, 15, 20 or 30"
       b. end_utc <= start_utc -> "end time must be after start time"
       c. length in minutes < BLOCK_MIN_MIN or > BLOCK_MAX_MIN -> "block must be between 30 and 240 minutes"
       d. start_utc <= now_utc -> "block must start in the future"
       e. overlaps any existing block, half-open [s, e): new_start < old_end and old_start < new_end -> "block overlaps another of your blocks"
     Then return floor(length / L) slots of length L starting at start_utc. Leftover minutes are not a slot.
   Use the constants from app/domain/constants.py, do not repeat the numbers.

3. app/timeutil.py (zoneinfo):
   - RIYADH = ZoneInfo("Asia/Riyadh")
   - riyadh_to_utc(date_str "YYYY-MM-DD", time_str "HH:MM") -> aware UTC datetime
   - as_utc(dt): if dt is naive (SQLite returns naive values) treat it as UTC and attach timezone.utc; if aware, convert to UTC
   - to_riyadh(dt): as_utc(dt) converted to RIYADH

4. app/main.py: in create_app set app.state.clock = a function returning datetime.now(timezone.utc). Routes get "now" only through request.app.state.clock(), so tests can replace it. Keep create_app(db_engine) and the module-level app.

5. app/routes/pages.py:
   - POST /instructor/blocks (replace the 501 placeholder), require_role("instructor"). Form fields: date, start_time, end_time, slot_length, location. Location: required, trimmed, max 120 chars, otherwise error "location is required (max 120 characters)". Bad date/time/number -> error "invalid date or time".
     Convert date+times from Riyadh to UTC with riyadh_to_utc. Load this instructor's blocks with status != "cancelled", pass their times through as_utc, call plan_block with now = request.app.state.clock().
     On BlockError or a form error: show instructor_home.html again with the message, status 400, save nothing.
     On success: save one Block (status "open", times in UTC) and its Slots in one commit, then 303 redirect to /instructor.
     The student check must still give 403 before any form check, so F2's test_student_cannot_create_blocks (it posts an empty form) still gets 403. If needed, make the form fields optional and check them inside the route.
   - GET /instructor: also list this instructor's blocks, newest start first: date, start-end, location, and the slot start times, all shown in Riyadh time as HH:MM via to_riyadh.

6. app/web/templates/instructor_home.html: add the form (input type="date", two type="time", a select with 10/15/20/30, a text location) and the block list. Show the error in <p class="error">. Minimal content, keep the logout button. Only small additions to style.css if needed.

7. Empty __init__.py files are fine. .gitignore already exists: do not replace it, only append lines if really needed.

8. tests/test_f3_domain.py (pure function tests, fixed now = 2026-11-01 08:00 UTC):
   - SC-01: 2026-11-03 07:00-08:00 UTC, L=15 -> 4 slots at 07:00, 07:15, 07:30, 07:45
   - SC-02: 07:00-07:50, L=15 -> 3 slots, last one ends 07:45
   - SC-03: L=25 -> BlockError "slot length must be 10, 15, 20 or 30"
   - end before start, and end == start -> "end time must be after start time"
   - length 30 and 240 minutes accepted; 20 and 250 minutes (L=10) -> "block must be between 30 and 240 minutes"
   - start == now -> "block must start in the future"
   - existing 07:00-08:00: new 08:00-09:00 accepted (touching); new 07:30-08:30 -> "block overlaps another of your blocks"
   - a naive datetime -> ValueError
   - grep test: no file in app/domain contains "datetime.now"

9. tests/test_f3_web.py (temp DB + create_app + seed like tests/test_f2.py; after creating the client set client.app.state.clock to return 2026-11-01 08:00 UTC):
   - instructor posts date 2026-11-03, 10:00-11:00, L=15, location "Room 2A" -> 303 to /instructor; DB has 1 block and 4 slots; slot starts read back through as_utc are 07:00, 07:15, 07:30, 07:45 UTC; GET /instructor shows "10:00" and "10:45" and "Room 2A"
   - L=25 -> 400, page shows "slot length must be 10, 15, 20 or 30", 0 blocks and 0 slots in DB
   - SC-15 style: as_utc on a value read back from SQLite is timezone-aware and to_riyadh shows 10:00 for 07:00 UTC
   - logged-in student posts a VALID form -> 403, 0 blocks and 0 slots

When done, run exactly:
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\python -m pytest -q
Fix failures until all tests pass. Show me the final test output and the list of changed files.
```


