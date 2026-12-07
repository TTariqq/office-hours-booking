*Written in the project chat before generation; committed to the repo later.*

# F1 – Skeleton, database and seed users

## New words (simple)
- **Model**: a Python class that describes one database table.
- **Seed script**: a small script that fills the database with fake starting data.
- **Hash**: a scrambled version of a password that cannot be turned back. We store this, never the real password.
- **Virtual environment (`.venv`)**: a private folder of Python packages just for this project, so they do not mix with other projects.

## Goal
The app runs, `/` shows "Office Hours Booking", the 4 tables (User, Block, Slot, Booking) exist, and there are 4 fake users: 2 instructors and 2 students (FR-01 setup, FR-02 roles).

Non-goals: no login page and no booking yet.

## Cases (Given-When-Then)
1. **Happy path**: Given the app is running, when I open `/`, then I get status 200 and see "Office Hours Booking".
2. **Failure**: Given the app is running, when I open `/nothing-here`, then I get status 404.
3. **Boundary**: Given the seed script has already run once, when I run it a second time, then there are still exactly 4 users, with no duplicates.
4. **Extra check**: every stored password is a hash and never the plain text.

## Files
- requirements.txt
- .gitignore (already exists: only add `*.db` at the end)
- app/domain/constants.py
- app/db.py
- app/models/models.py
- app/main.py
- app/web/templates/home.html, app/web/static/style.css (minimal)
- scripts/seed.py
- tests/test_f1.py
- empty `__init__.py` files in app, app/models, app/domain, app/web, tests, scripts

## DevAI prompt
The final corrected version that was sent to DevAI:

```
Goal (feature F1): a FastAPI app skeleton with a SQLite database and synthetic seed users. Python 3.14 on Windows.

Create only these files, plus empty __init__.py files in each package folder where Python needs them (app, app/models, app/domain, app/web, tests, scripts):

1. requirements.txt: fastapi, uvicorn, jinja2, sqlalchemy (2.x), pytest, httpx.
2. .gitignore: it already exists. Add the line *.db at the end. Do not replace or delete anything else.
3. app/domain/constants.py (standard library only): MIN_LEAD_MIN=60, MAX_AHEAD_DAYS=14, MAX_ACTIVE_PER_INSTRUCTOR=2, CANCEL_CUTOFF_MIN=120, ALLOWED_SLOT_LENGTHS={10,15,20,30}, BLOCK_MIN_MIN=30, BLOCK_MAX_MIN=240, TOPIC_MAX_CHARS=200.
4. app/db.py: SQLAlchemy 2.x engine and session for SQLite file ohb.db.
5. app/models/models.py: tables User (id, email unique, password_hash, role 'student' or 'instructor', name), Block (id, instructor_id, start_utc, end_utc, slot_length_min, location, status), Slot (id, block_id, start_utc, end_utc), Booking (id, slot_id, student_id, topic, status, created_utc). All times are timezone-aware UTC.
6. app/main.py: the FastAPI app. On startup, create the tables. GET "/" renders app/web/templates/home.html. Serve app/web/static/style.css at /static.
7. app/web/templates/home.html: minimal HTML page with the heading "Office Hours Booking" that links style.css.
8. app/web/static/style.css: minimal styling (font and page margin only).
9. scripts/seed.py: adds 2 instructors and 2 students with @example.edu emails. Hash passwords with hashlib.pbkdf2_hmac (standard library, random salt). Running it twice must not create duplicates.
10. tests/test_f1.py with pytest, using a temporary test database:
   - GET / returns 200 and contains "Office Hours Booking"
   - GET /nothing-here returns 404
   - running the seed twice leaves exactly 4 users
   - no password_hash equals the plain password

Then run these commands in the project folder:
python -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\python -m pytest -q
Fix failures until all tests pass. Show me the final test output.
```


