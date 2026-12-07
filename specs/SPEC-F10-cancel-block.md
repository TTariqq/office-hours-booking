*Written in the project chat before generation; committed to the repo later.*

# F10 – Instructor cancels a block (FR-05, SC-14)

## New words (simple)
- **Cancel a block**: the instructor says "I can't come". The block gets status `cancelled`.
- **Cascade**: one action causes other changes. Here, cancelling the block also changes every **active** booking in it to `cancelled_by_instructor`.
- **Atomic (one commit)**: all changes are saved together or none are. We never end up with a cancelled block that still has active bookings.
- **Ownership check**: an instructor may only cancel **their own** block. Someone else's block gets 404 (same idea as F5).

## Goal
On /instructor, each future, not-cancelled block has a "Cancel block" button. Pressing it sets the block to `cancelled` and every active booking in it to `cancelled_by_instructor`, in one commit. Its slots disappear from the students' open list (this already works, because F4 hides slots of cancelled blocks). Students see "Cancelled by instructor" in My bookings (F9 already shows that label).

No model change, no database reset.

## Cases (Given-When-Then), now = 2026-11-01 08:00 UTC
1. **SC-14 happy**: Dr. Sara's block on 2026-11-03 has 2 active bookings (Lina, Yousef) → she cancels it → block `cancelled`, both bookings `cancelled_by_instructor`, the slots are no longer listed, and Lina sees "Cancelled by instructor".
2. **Failure (not yours)**: Dr. Omar tries to cancel Dr. Sara's block → 404, nothing changes.
3. **Boundary**: a block that starts exactly now → 400 "Only future blocks can be cancelled", nothing changes.
4. **Already cancelled**: cancelling twice → 400 "This block is already cancelled".
5. **Security**: a student POSTs the cancel URL → 403, nothing changes.

## Files
- app/domain/blocks.py (add check_block_cancellable)
- app/routes/pages.py (new POST /instructor/blocks/{block_id}/cancel; block_rows gets id, status, can_cancel)
- app/web/templates/instructor_home.html (status + Cancel block button)
- tests/test_f10.py (new)

## DevAI prompt
```
Feature F10: an instructor cancels one of their own future blocks. All active bookings in it become "cancelled_by_instructor". Windows, Python 3.14. Work only in this project folder.

First READ the existing code: app/domain/blocks.py, app/routes/pages.py, app/web/templates/instructor_home.html, app/models/models.py, app/timeutil.py, tests/test_f3_web.py, tests/test_f9.py. Reuse existing names and helpers (as_utc, to_riyadh, request.app.state.clock, require_role, get_db, instructor_page). Do not change the models. All F1-F9 tests must still pass without changing them.

1. app/domain/blocks.py (standard library only; never call datetime.now() here). Add:
   check_block_cancellable(block_start_utc, block_status, now_utc): both datetimes must be timezone-aware (raise ValueError if naive).
   If block_status == "cancelled" -> BlockError("This block is already cancelled").
   Else if block_start_utc <= now_utc -> BlockError("Only future blocks can be cancelled").

2. app/routes/pages.py:
   - block_rows(db, user): also give each row "id", "status" and "can_cancel" (True only when the block status is not "cancelled" and as_utc(block.start_utc) > now). Pass now in from request.app.state.clock() (change the signature to block_rows(db, user, now) and update instructor_page to pass it).
   - New POST /instructor/blocks/{block_id}/cancel with require_role("instructor"). block_id is an int path parameter.
     Steps: load the block. If it does not exist OR its instructor_id is not the logged-in user -> 404 (same answer for both).
     Call check_block_cancellable(as_utc(block.start_utc), block.status, request.app.state.clock()). On BlockError show instructor_home.html with the message, status 400, change nothing.
     Otherwise, in ONE commit: set block.status = "cancelled", and set status = "cancelled_by_instructor" on every Booking with status "active" whose slot belongs to this block. Do not touch bookings with any other status. Do not delete any rows. Then 303 redirect to /instructor.
   - Change nothing else in the routes.

3. app/web/templates/instructor_home.html: in "Your blocks", show the status for each block (e.g. "(cancelled)" when cancelled), and when can_cancel is true a small form POST /instructor/blocks/{{ block.id }}/cancel with a "Cancel block" button. Keep everything else. Minimal content.

4. Empty __init__.py files are fine. .gitignore already exists: do not replace it, only append lines if really needed. Do not delete or edit ohb.db.

5. tests/test_f10.py (temp DB + create_app + seed like tests/test_f9.py, clock frozen at 2026-11-01 08:00 UTC). Insert directly in the DB:
   - Block SARA for the first seeded instructor: 2026-11-03 07:00-08:00 UTC, L=15, 4 slots, "Room 2A", status "open".
   - Block NOW for the first seeded instructor: 2026-11-01 08:00-08:30 UTC, L=15, 2 slots, status "open" (starts exactly at now).
   Bookings on SARA: student A "active" on slot 1, student B "active" on slot 2, student A "cancelled_by_student" on slot 3.
   a. SC-14: first instructor POST /instructor/blocks/<SARA id>/cancel -> 303 to /instructor. Block status is "cancelled". The two active bookings are "cancelled_by_instructor". The "cancelled_by_student" booking is unchanged. Total booking rows unchanged (nothing deleted). Student A GET /student: page contains "Cancelled by instructor" and does NOT contain name="slot_id" value="<SARA slot 4 id>". Student A POST /student/bookings for SARA slot 4 -> 400 "This slot is no longer available".
   b. not yours: second instructor posts the cancel URL for SARA -> 404; block still "open"; bookings unchanged.
   c. unknown block id 99999 -> 404.
   d. boundary: first instructor cancels NOW -> 400, page contains "Only future blocks can be cancelled", status still "open".
   e. twice: cancel SARA (303), then again -> 400 with "This block is already cancelled".
   f. security: student A posts the cancel URL for SARA -> 403; block still "open"; bookings unchanged.
   g. instructor page: before cancel it contains action="/instructor/blocks/<SARA id>/cancel"; after cancel it does not, and it shows "cancelled".
   h. republish: after cancelling SARA, the first instructor publishes a new block via POST /instructor/blocks for date 2026-11-03, 10:00-11:00 Riyadh, L=15, location "Room 2A" -> 303 (cancelled blocks do not count as overlap).
   Also domain tests for check_block_cancellable: future open ok, start == now error, past error, already cancelled error, naive datetime -> ValueError.

When done, run exactly:
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\python -m pytest -q
Fix failures until all tests pass. Show me the final test output and the list of changed files.
```


