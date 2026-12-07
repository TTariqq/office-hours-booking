*Written in the project chat before generation; committed to the repo later.*

# F6 – Booking window (FR-08)

## New words (simple)
- **Booking window**: the time range in which a slot may be booked. Not too soon, not too far ahead.
- **Lead time**: minutes between now and the slot's start (same word as in F5).
- **Inclusive boundary**: the edge value itself is allowed. Exactly 60 minutes is OK; exactly 14 days is OK.

## Goal
A student may book a slot only if it starts **at least 60 minutes** from now (`MIN_LEAD_MIN`) and **at most 14 days** from now (`MAX_AHEAD_DAYS`). Slots outside this window are not listed on /student and are refused if posted anyway.

This is the smallest step left: one rule in the domain, one filter in the list. No model change, no database reset.

## Cases (Given-When-Then)
Slot on 2026-11-03 at 14:00 Riyadh (11:00 UTC).
1. **SC-04 boundary, happy**: now = 12:59 Riyadh (09:59 UTC, lead 61 min) → booking created.
2. **Exactly 60 min**: now = 13:00 Riyadh (10:00 UTC) → booking created.
3. **SC-05 failure**: now = 13:01 Riyadh (10:01 UTC, lead 59 min) → rejected "Too soon to book: the slot starts in less than 60 minutes", nothing saved, slot not listed.
4. **SC-06 boundary**: now = 2026-11-01 08:00 UTC. A slot exactly 14 days ahead (2026-11-15 08:00 UTC) → booked. A slot 14 days + 1 minute ahead (08:01 UTC) → rejected "Too far ahead: you can book at most 14 days ahead", not listed.
5. Existing rules stay: a slot that already started (or a cancelled block) still says "This slot is no longer available".

## Files
- app/domain/bookings.py (window rule inside check_slot_bookable)
- app/domain/constants.py (fix the MAX_AHEAD_DAYS comment only)
- app/routes/pages.py (open_slot_groups filter)
- tests/test_f6.py (new)

## DevAI prompt
```
Feature F6: the booking window. A student may book a slot only if it starts at least MIN_LEAD_MIN (60) minutes from now and at most MAX_AHEAD_DAYS (14) days from now. Windows, Python 3.14. Work only in this project folder.

First READ the existing code: app/domain/constants.py, app/domain/bookings.py, app/routes/pages.py, app/timeutil.py, tests/test_f4.py, tests/test_f5.py. Reuse existing names and helpers. Do not change the models. All F1-F5 tests must still pass without changing them.

1. app/domain/bookings.py (standard library only; never call datetime.now() here). Extend check_slot_bookable(slot_start_utc, block_status, now_utc), same signature. Keep the existing checks first, in this order:
   a. (existing) block_status == "cancelled" or slot_start_utc <= now_utc -> BookingError("This slot is no longer available")
   b. (new) slot_start_utc - now_utc < timedelta(minutes=MIN_LEAD_MIN) -> BookingError("Too soon to book: the slot starts in less than 60 minutes")
   c. (new) slot_start_utc > now_utc + timedelta(days=MAX_AHEAD_DAYS) -> BookingError("Too far ahead: you can book at most 14 days ahead")
   Exactly 60 minutes and exactly 14 days are allowed. Use the constants, do not repeat the numbers in the comparisons.

2. app/domain/constants.py: only fix the comment above MAX_AHEAD_DAYS to say "A slot may be booked at most this many days ahead." Do not change any value.

3. app/routes/pages.py, open_slot_groups: list only slots inside the window: Slot.start_utc >= now + MIN_LEAD_MIN minutes AND Slot.start_utc <= now + MAX_AHEAD_DAYS days (keep the other existing conditions). The POST /student/bookings route already calls check_slot_bookable, so it needs no other change; the BookingError message is shown with status 400 as today.

4. Empty __init__.py files are fine. .gitignore already exists: do not replace it, only append lines if really needed. Do not delete or edit ohb.db.

5. tests/test_f6.py (temp DB + create_app + seed like tests/test_f5.py; insert blocks and slots directly in the DB for the first seeded instructor, location "Room 2A", status "open"; set client.app.state.clock per test):
   Slot S = 2026-11-03 11:00-11:15 UTC (14:00 Riyadh).
   a. SC-04: clock 2026-11-03 09:59 UTC -> S is listed on /student (name="slot_id" value="<id>") and booking it gives 303, 1 booking.
   b. exactly 60 min: clock 10:00 UTC -> booking S gives 303.
   c. SC-05: clock 10:01 UTC -> S is not listed; POST gives 400 with "Too soon to book: the slot starts in less than 60 minutes"; 0 bookings.
   d. SC-06: clock 2026-11-01 08:00 UTC; slot F1 = 2026-11-15 08:00-08:15 UTC, slot F2 = 2026-11-15 08:01-08:16 UTC (put them in two separate blocks). F1 is listed and booking it gives 303. F2 is not listed and POST gives 400 with "Too far ahead: you can book at most 14 days ahead"; only 1 booking in total.
   Also domain tests for check_slot_bookable: lead 60 ok, 59 error, 61 ok; exactly 14 days ok, 14 days + 1 minute error; started slot still gives "This slot is no longer available".

When done, run exactly:
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\python -m pytest -q
Fix failures until all tests pass. Show me the final test output and the list of changed files.
```


