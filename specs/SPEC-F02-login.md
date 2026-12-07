*Written in the project chat before generation; committed to the repo later.*

# F2 – Login, logout and roles

## New words (simple)
- **Session**: the server remembers "who you are" between page visits.
- **Cookie**: a small piece of text the browser keeps and sends back on every request. Here it holds the session, signed so nobody can fake it.
- **Middleware**: code that runs on every request before your route. `SessionMiddleware` reads and writes the session cookie for you.
- **Role**: `student` or `instructor`. It decides which pages you may use.
- **403 Forbidden**: "I know who you are, but you are not allowed to do this."

## Goal
A seeded user can log in with email + password, is sent to their role's page, and can log out. A student cannot use instructor-only routes.

## Cases (Given-When-Then)
1. **Happy (instructor)**: Given a seeded instructor, when they POST /login with the right password, then they get a 303 redirect to /instructor and a session cookie; GET /instructor shows 200.
2. **Happy (student)**: Given a seeded student, when they log in correctly, then they are redirected to /student.
3. **Failure**: Given a seeded user, when they POST /login with a wrong password (or an unknown email), then the login page shows "Invalid email or password" and no session cookie is set.
4. **Boundary / security**: Given a logged-in student, when they POST /instructor/blocks, then they get 403 and the number of rows in the blocks table is the same as before.
5. **Logout**: Given a logged-in user, when they POST /logout, then GET /instructor redirects to /login.
6. **Not logged in**: Given no session, when GET /instructor, then 303 redirect to /login.

## Files
- requirements.txt (append itsdangerous, python-multipart)
- app/auth/__init__.py (empty), app/auth/security.py (hash/verify password), app/auth/deps.py (current user + require_role)
- app/routes/__init__.py (empty), app/routes/auth.py (login/logout), app/routes/pages.py (/student, /instructor, POST /instructor/blocks placeholder)
- app/main.py (add SessionMiddleware, include routers)
- scripts/seed.py (only if hashing must move to app/auth/security.py)
- app/web/templates/login.html, student_home.html, instructor_home.html
- tests/test_f2.py

## DevAI prompt
See the copy-paste prompt in the thread message (same text below).

```
Feature F2: login, logout and roles. Windows, Python 3.14. Work only in this project folder.

First READ the existing code: app/main.py (create_app(db_engine) and the module-level app), app/db.py, app/models/models.py, scripts/seed.py, tests/test_f1.py. Reuse the existing names. Do not rename or break anything from F1. All F1 tests must still pass.

1. requirements.txt: add itsdangerous and python-multipart. Keep the existing lines.
2. app/auth/security.py: hash_password(plain) and verify_password(plain, stored). Use hashlib.pbkdf2_hmac with the SAME algorithm, iterations, salt and storage format that scripts/seed.py uses now. Compare with hmac.compare_digest. If the hashing code is only inside scripts/seed.py, move it here and make seed.py import it. Do not change the stored format. Standard library only.
3. app/auth/deps.py:
   - get_current_user(request, db session): reads user id from request.session, loads the User, returns None if missing.
   - require_role(role): a FastAPI dependency. Not logged in -> 303 redirect to /login. Logged in with another role -> HTTP 403. Otherwise returns the user.
4. app/main.py: inside create_app add Starlette SessionMiddleware. Secret key comes from env var OHB_SECRET_KEY; if not set, use a dev fallback string and log a warning. No real secret in any file. Use same_site="lax", https_only=False. Keep create_app(db_engine) and the module-level app working.
5. app/routes/auth.py:
   - GET /login: shows login.html (email + password form).
   - POST /login (form fields email, password): look up user by email, verify_password. Wrong email OR wrong password -> show login.html again with the exact text "Invalid email or password", status 200, and do NOT write anything to the session. Success -> request.session.clear(), store user id and role, 303 redirect to /instructor or /student by role.
   - POST /logout: request.session.clear(), 303 redirect to /login.
6. app/routes/pages.py:
   - GET /student: require_role("student"), shows student_home.html with the user's name and a logout button (form POST /logout).
   - GET /instructor: require_role("instructor"), shows instructor_home.html the same way.
   - POST /instructor/blocks: require_role("instructor"). Placeholder only: returns 501 with text "not built yet". It must not write to the database.
7. Templates login.html, student_home.html, instructor_home.html in app/web/templates: minimal content, reuse the F1 layout/style. Only small additions to style.css if needed.
8. Empty __init__.py files are fine in new package folders.
9. .gitignore already exists. Do not replace it. Only append lines if really needed.
10. tests/test_f2.py, using a temp SQLite DB with create_app like tests/test_f1.py, seeded with seed(session) and the seeded emails/passwords:
   a. instructor correct login -> 303 to /instructor, session cookie set, GET /instructor is 200
   b. student correct login -> 303 to /student
   c. wrong password -> 200, page contains "Invalid email or password", no session cookie in the response; unknown email gives the same result
   d. logged-in student POST /instructor/blocks -> 403, and the blocks table row count is the same before and after
   e. after POST /logout, GET /instructor -> 303 to /login
   f. not logged in, GET /instructor -> 303 to /login
   Use follow_redirects=False when checking redirects.

When done, run exactly:
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\python -m pytest -q
Fix failures until all tests pass. Show me the final test output and the list of changed files.
```


