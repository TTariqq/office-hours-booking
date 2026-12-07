*The DevAI prompt below was written in the project chat before generation. This SPEC (goal, cases, files) was written up afterwards from that prompt and committed to the repo later.*

# F12 – Design (style.css and small template changes)

## New words (simple)
- **CSS variable (token)**: a colour saved once at the top of the stylesheet under a name, then reused everywhere, so one edit changes the whole site.
- **Card**: a white box with a border, rounded corners and a small shadow, used for one block, slot or booking.
- **Badge (pill)**: a small rounded label that shows a status, such as Booked, Cancelled or Open.
- **Breakpoint**: a screen width at which the layout changes. Here it is 600 px.
- **Viewport meta tag**: one line of HTML that tells a phone to use its real width instead of pretending to be a desktop.
- **CDN**: a file loaded from another website. This feature uses none.

## Goal
The site looks clean and modern with plain CSS only, and works on a phone at 375 px wide with no sideways scrolling. No visible text, form action, field name or URL changes, so all 123 existing tests keep passing.

Non-goals: no new pages or routes, no behaviour change, no external libraries or fonts.

## Cases (Given-When-Then)
1. **Happy path**: Given I am logged in, when I open my home page on a desktop, then the content sits in a centred container, blocks / slots / bookings are cards, and a header bar shows the app name on the left and Logout on the right.
2. **Failure**: Given I submit a form that the rules reject, when the page comes back, then the message shows in a red `.error` box, and its text is exactly the same as before the design change.
3. **Boundary**: Given a phone screen 375 px wide, when I open any page, then nothing scrolls sideways and buttons are full width (the 600 px breakpoint rules apply).
4. **Status badge**: Given a booking with a status, when I look at it, then the status shows as a coloured badge (booked green, cancelled red, open blue).
5. **Regression**: Given the full test suite, when I run it after the change, then all 123 tests pass.

## Files
- app/web/static/style.css (main work)
- app/web/templates/home.html, login.html, student_home.html, instructor_home.html (small markup changes only)

## DevAI prompt

```
Goal: clean, modern look for the whole site. Plain CSS only.

Files:
- app/web/static/style.css (main work)
- templates in app/web/templates/ (small markup changes only)

style.css:
- CSS variables at top: primary #2563eb, text #1f2937, muted #6b7280, bg #f3f4f6, card #ffffff, border #e5e7eb, success #16a34a, danger #dc2626, warning #d97706
- font: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif; line-height 1.5
- *, *::before, *::after { box-sizing: border-box }; body margin 0
- .container: max-width 960px, margin auto, padding 16px
- .site-header: full-width bar, primary bg, white text, flex, space-between, app name left, logout right
- .card: white bg, 1px border, radius 8px, padding 16px, small shadow, margin-bottom 12px (use for blocks, slots, bookings)
- buttons and input[type=submit]: primary bg, white text, radius 6px, padding 8px 16px, no border, hover darker; .btn-danger red
- forms: labels block, inputs/selects width 100%, padding 8px, border, radius 6px, margin-bottom 12px
- tables: width 100%, border-collapse, row borders; wrap in .table-wrap { overflow-x: auto }
- .error: red text, light red bg, left red border, padding 10px, radius 6px
- .badge: inline-block, small bold text, radius 999px, padding 2px 10px; .badge-booked green, .badge-cancelled red, .badge-open blue
- @media (max-width: 600px): smaller padding, buttons full width, header wraps
- img, table, input max-width 100% so nothing scrolls sideways at 375px

Templates:
- base template: add <meta name="viewport" content="width=device-width, initial-scale=1"> if missing
- add header bar: app name + existing logout link/form (only when logged in)
- wrap page content in <div class="container">
- add classes: card, error, badge badge-booked / badge-cancelled / badge-open, table-wrap
- Do NOT change any visible text, form actions, field names, input names, URLs, or route code
- No external libraries, fonts, or CDNs

Done when this passes with all 123 tests:
.venv\Scripts\python -m pytest -q
```


