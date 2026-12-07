# Plan: the Accountable MVP

How `docs/spec.md` gets built to meet `docs/intent.md`. Paths are relative to the repo root. No code has been written yet.

**Traceability.** Every requirement in `docs/spec.md` has an ID (`REQ-<AREA>-<NN>` or `SEC-<NN>`). This plan uses those IDs in every section: each file, each phase and each test says which requirements it covers. When the build is done, the "Traceability" table at the end of the spec is filled in from this plan, so each ID can be followed from requirement to code to test. Rules:

1. Every ID in the spec is covered by at least one phase, at least one file and at least one test. A requirement with no test is listed in the Proof section as "checked by hand", with the reason.
2. Every test names the IDs it covers in its title, for example `test_REQ_DEL_03_blocks_org_with_deals` in pytest, and `'REQ-DEL-03: organization with deals cannot be deleted'` in Vitest and Playwright. The IDs can then be found with a plain text search.
3. Every commit that implements a requirement mentions its IDs in the message.
4. A requirement that changes or is dropped keeps its ID in the spec, marked "Withdrawn", and the plan is updated to match.

## Files that change

Nothing of the app exists yet, so almost everything is new. `README.md` is left as it is.

### Repo root

| File | Change | Requirements |
| --- | --- | --- |
| `package.json` | New. npm workspace `frontend`. Scripts `dev`, `test`, `seed`, plus `test:frontend`, `test:backend`, `test:e2e`. | REQ-NFR-01, REQ-NFR-08, REQ-SEED-06 |
| `package-lock.json` | New, committed. | SEC-11 |
| `pyproject.toml`, `uv.lock` | New. FastAPI, Uvicorn, SQLAlchemy, Pydantic, pytest, httpx, pip-audit. | SEC-11 |
| `.gitignore` | New or extended: `data/`, `node_modules/`, `.venv/`, build output, Playwright reports. | SEC-09, SEC-12 |
| `data/` | Created at run time. `accountable.db` for use, `test.db` for tests. Git-ignored. | REQ-NFR-02, REQ-NFR-08, SEC-09 |
| `scripts/generate-api-types.mjs` | New in Phase 1. Reads FastAPI's OpenAPI output and writes the frontend's `api-types.ts`. Run by `npm run types`. | REQ-NFR-02 |
| `scripts/check_traceability.py` | New in Phase 9. Reads the IDs in `docs/spec.md` and fails if an ID has no test title naming it (unless marked Manual or Withdrawn). Run by `npm test`. | REQ-NFR-08, and all IDs (the check itself) |
| `docs/STATUS.md` | Replaced: how to run the app, what is done, the three commands, how to reset the data. | REQ-NFR-01, REQ-SEED-06 |
| `docs/spec.md` | Fill in the Traceability table (Built in, Tested by, Status) at the end. Otherwise only if a decision changes during the build. | All (Traceability table) |

### Backend (`backend/`)

Grouped by business area. Each module folder has `router.py` (endpoints), `schemas.py` (request and response models), `tables.py` (table definitions) and `queries.py` (plain functions using SQLAlchemy Core).

| File | Purpose | Requirements |
| --- | --- | --- |
| `app/main.py` | Creates the app, mounts each module's router, wires error handlers and the security middleware. | SEC-01, SEC-02, SEC-06, SEC-07, SEC-08, SEC-10 |
| `app/core/config.py` | Database path (normal or test), host and port, all from environment. | REQ-NFR-08, SEC-01, SEC-12 |
| `app/core/db.py` | Engine, foreign keys on, shared metadata, creating the tables when the database file is new. | REQ-DATA-01 to REQ-DATA-05, REQ-NFR-02, SEC-04 |
| `app/core/security.py` | Host and Origin checks, browser headers, body size limit. | SEC-01, SEC-02, SEC-06, SEC-08 |
| `app/core/errors.py` | Error handlers that return short messages with no stack trace, and request logging without bodies. | SEC-07, SEC-10 |
| `app/stages.py`, `GET /api/stages` | Stage list, order and default probabilities. One source of truth, also served to the frontend. | REQ-DATA-06, REQ-DATA-07 |
| `app/organizations/` | Organization tables, models with validation, queries, router, delete impact and delete rules. | REQ-DATA-01, REQ-ORG-01, REQ-DEL-01 to REQ-DEL-03, SEC-03 |
| `app/contacts/` | Contact tables, models, queries, router, status filter, delete impact and delete rules. | REQ-DATA-02, REQ-CON-01, REQ-CON-02, REQ-DEL-01, REQ-DEL-04, SEC-03 |
| `app/deals/` | Deal tables, models, queries, router, delete rules, `ordering.py` (drop positions, renumbering) and the move rules. | REQ-DATA-03, REQ-DATA-07, REQ-DATA-08, REQ-PIPE-04, REQ-PIPE-05, REQ-DEL-01, REQ-DEL-05 |
| `app/activities/` | Activity and stage-change tables, models, queries, router, timelines, mark done. | REQ-DATA-04, REQ-DATA-05, REQ-ACT-03 to REQ-ACT-05, REQ-DEL-06 |
| `app/dashboard/` | Read-only figures, 12-month series, funnel, recent activity, follow-ups. | REQ-DASH-01 to REQ-DASH-07, REQ-ACT-05 |
| `app/seed.py` | Sample data relative to today, and the `npm run seed` entry point. | REQ-SEED-01 to REQ-SEED-06 |
| `tests/` | `conftest.py`, then one folder per module above plus `core` and `seed`. | REQ-NFR-08, and the backend tests in Proof |

### Frontend (`frontend/`)

Grouped by feature. A feature may use `shared/` and link to another feature's pages, but does not import another feature's internals.

| File | Purpose | Requirements |
| --- | --- | --- |
| `package.json`, `vite.config.ts`, `tsconfig.json`, `index.html` | Vite and React setup. Dev proxy of `/api` to the backend. Vitest config. | REQ-NFR-01, REQ-NFR-04 |
| `src/app/` | Entry, router, query client, layout shell with the sidebar. | REQ-NFR-04, REQ-DASH-07 |
| `src/shared/styles/` | Tailwind setup, brand colours, fonts (`@fontsource` imports), stage and status colours. | REQ-NFR-07, REQ-NFR-01, REQ-NFR-04 |
| `src/shared/api/` | Typed fetch client, generated API types (`api-types.ts`), the stages hook. | REQ-NFR-02, REQ-PIPE-06 |
| `src/shared/lib/` | Pure functions: pipeline totals, late-deal check, funnel, money and date formatting, link-scheme check. | REQ-LATE-01, REQ-PIPE-02, REQ-PIPE-08, REQ-DASH-04, SEC-05 |
| `src/shared/ui/` | `DataTable`, `SidePanel`, `ConfirmDelete`, `StageTag`, `StatusTag`, `EmptyState`, `Toast`. | REQ-TBL-01 to REQ-TBL-06, REQ-DEL-01, REQ-NFR-06, REQ-NFR-07 |
| `src/features/organizations/` | List page, detail page, form with Zod schema, query hooks. | REQ-DATA-01, REQ-ORG-01, REQ-ORG-02, REQ-DEL-02, REQ-DEL-03 |
| `src/features/contacts/` | List page with status filter, detail page, form, query hooks. | REQ-DATA-02, REQ-CON-01 to REQ-CON-03, REQ-DEL-04 |
| `src/features/deals/` | List page, detail page, form, query hooks, late marking. | REQ-DATA-03, REQ-DATA-07, REQ-DEAL-01, REQ-DEAL-02, REQ-LATE-01, REQ-DEL-05 |
| `src/features/activities/` | `Timeline`, log-activity form, query hooks. | REQ-DATA-04, REQ-ACT-01 to REQ-ACT-04, REQ-DEL-06 |
| `src/features/pipeline/` | Board, columns, cards, summary panel, drag-and-drop wiring, optimistic move. | REQ-PIPE-01 to REQ-PIPE-08, REQ-NFR-03, REQ-NFR-06 |
| `src/features/dashboard/` | Figures, line and bar charts, funnel, recent activity, follow-ups with mark done. | REQ-DASH-01 to REQ-DASH-07, REQ-ACT-05 |
| `src/**/*.test.ts(x)` | Vitest tests beside the code. | REQ-NFR-08, and the frontend tests in Proof |

### End to end (`e2e/`)

| File | Purpose | Requirements |
| --- | --- | --- |
| `playwright.config.ts` | Installed Chrome, starts the app on the test database, one worker. | REQ-NFR-08, REQ-NFR-01 |
| `fixtures.ts` | Resets the test database before each test, fails a test on any console error. | REQ-NFR-05, REQ-NFR-08 |
| `*.spec.ts` | One spec file per area (see Proof). | See the end-to-end table in Proof |

## Order of work

Each phase ends with its tests passing and a short update to `docs/STATUS.md`. Later phases build on earlier ones, so they run in this order.

### Phase 0: Set up and check the tools

1. Confirm Node 24 or later, Python 3.12 and `uv` are installed. Confirm `npm install` and `uv sync` can reach their registries.
2. Create `package.json`, `pyproject.toml`, `.gitignore`, the folder layout, and empty test runners.
3. Wire `npm run dev`, `npm test` and `npm run seed` so each runs, even if they do nothing yet.

Requirements covered: REQ-NFR-01, REQ-NFR-08.

Done when: `npm test` runs a placeholder test in each of the three test layers and passes.

### Phase 1: Backend foundation and data

1. `core/` (config, database engine, security, errors) and the module folders with their tables, constraints and indexes.
2. Stage definitions and the sample data generator.
3. `npm run seed`, and automatic seeding when the database file is new.
4. Security middleware: localhost binding, Host and Origin checks, headers, body limit, short error responses.

Requirements covered: REQ-DATA-01 to REQ-DATA-06, REQ-SEED-01 to REQ-SEED-06, REQ-NFR-02, SEC-01, SEC-02, SEC-06 to SEC-10, SEC-12.

Done when: the seed creates the counts in the spec, resetting it twice gives the same shape, and the security tests pass.

### Phase 2: Records API

1. Organizations, contacts and deals: list, get, create, update, delete, delete-impact.
2. Delete rules and 409 for an organization with deals.
3. Validation: required fields, ranges, enums, email format, main contact belongs to the organization.

Requirements covered: REQ-DATA-01 to REQ-DATA-03, REQ-DEL-01 to REQ-DEL-05, REQ-ORG-01, REQ-CON-02, SEC-03, SEC-04.

Done when: every endpoint has passing tests, including each delete rule and its counts.

### Phase 3: Activities, stage changes and ordering

1. Activities: create, update (including done), delete, and the one-parent rule.
2. Stage-change entries written whenever a stage changes, by move or by edit.
3. `POST /deals/{id}/move` with position maths, probability reset on stage change, and renumbering.
4. Contact and deal detail responses with their timelines, newest first.

Requirements covered: REQ-DATA-04, REQ-DATA-05, REQ-DATA-07, REQ-DATA-08, REQ-DEL-06, REQ-ACT-03, REQ-ACT-04, REQ-PIPE-04, REQ-PIPE-05.

Done when: moves at the top, middle, bottom and across columns hold their order, and a hand-set probability survives until the stage changes.

### Phase 4: Dashboard API

1. Summary figures, revenue and deals won by month (12 months), funnel including lost deals, recent activity, follow-ups split into overdue and upcoming.

Requirements covered: REQ-DASH-01 to REQ-DASH-07, REQ-ACT-05.

Done when: a small known data set gives exactly the expected figures, and marking a deal won or a follow-up done changes them.

### Phase 5: Frontend shell and shared parts

1. Vite, React, Tailwind, `app/` shell, bundled fonts, brand tokens, and generated API types (`npm run types`).
2. Layout with sidebar, and the `shared/ui` parts: `DataTable` (search, sort), `SidePanel`, `ConfirmDelete`, tags, empty states, toast. The `Timeline` is built with the activities feature in Phase 6.
3. Pure `shared/lib` functions with their unit tests.

Requirements covered: REQ-TBL-01 to REQ-TBL-06, REQ-LATE-01, REQ-NFR-04, REQ-NFR-06, REQ-NFR-07, SEC-05.

Done when: a throwaway page using the shared parts matches the brand by eye, and the `lib/` tests pass.

### Phase 6: Organizations, Contacts and Deals

1. List pages with search, sort, add, edit, delete, and the contact status filter.
2. Detail pages with linked records and timelines.
3. Log, edit, delete and mark-done activity forms on contact and deal pages.
4. Late-deal marking in the deals table.

Requirements covered: REQ-ORG-01, REQ-ORG-02, REQ-CON-01 to REQ-CON-03, REQ-DEAL-01, REQ-DEAL-02, REQ-ACT-01 to REQ-ACT-05, REQ-DEL-01 to REQ-DEL-06, REQ-LATE-01, REQ-DATA-07.

Done when: success criteria 1 to 3 and 5 hold in a browser.

### Phase 7: Pipeline

1. Static board in the chosen design (mockup B): summary panel, coloured headers, cards, add deal per column.
2. Drag and drop with dnd-kit, including keyboard moves.
3. Optimistic update and rollback, with totals computed from the cached deals.

Requirements covered: REQ-PIPE-01 to REQ-PIPE-08, REQ-DATA-07, REQ-DATA-08, REQ-LATE-01, REQ-NFR-03, REQ-NFR-06.

Done when: success criterion 4 holds, including a drop that stays after refresh and totals that change as the card moves.

### Phase 8: Dashboard

1. Summary figures, line chart, bar chart, funnel, recent activity, follow-ups with mark done.
2. Visual polish against the brand.

Requirements covered: REQ-DASH-01 to REQ-DASH-07, REQ-NFR-07.

Done when: success criteria 6 and 7 hold for the dashboard.

### Phase 9: Proof and finish

1. Complete the end-to-end specs, one per success criterion.
2. Run `npm audit` and `pip-audit`, and fix or note what they find.
3. Manual pass in a real browser: every section, every action, every screen by eye, console open. Fix what turns up.
4. Check a clean start: fresh clone, one command, sample data on every screen, reset command works.
5. Finish `docs/STATUS.md`.
6. Fill in the "Traceability" table at the end of `docs/spec.md`: for each ID, the files that implement it, the tests that prove it (found by searching for the ID), and its status. Run the traceability check (below) and fix any gap.

Requirements covered: All requirements: every ID gets its "Built in", "Tested by" and "Status" filled in. Also REQ-NFR-01, REQ-NFR-05, REQ-NFR-07, SEC-11, SEC-13.

Done when: `npm test` passes from a clean checkout, the manual pass is written up in `docs/STATUS.md`, and the traceability check finds no ID without code, a test (or a recorded manual check) and a status.

## Risks

| Risk | Why it matters | What to do |
| --- | --- | --- |
| Node version. This machine has Node 20, and the stack asks for 24 or later. | Vite, tooling and scripts may refuse to run or behave differently. | Check in Phase 0. Install Node 24 (for example with nvm) and add an `engines` field so a wrong version fails clearly. |
| Package registries are blocked here (an `npm install` returned 403 earlier). | Nothing can be installed, so nothing can be built. | Check in Phase 0, before any other work. Fix the registry settings or use the approved mirror. |
| Playwright must use the installed Chrome. Playwright's own MCP failed to connect earlier. | End-to-end tests and the manual pass depend on it. | Use `@playwright/test` with `channel: "chrome"`, and prove it launches in Phase 0. |
| Drag and drop with ordering is the hardest part. | Wrong positions, cards that jump after refresh, or totals that lag are the intent's main complaints. | Build and test the position maths on the backend first (Phase 3). Use dnd-kit's sortable preset. Test top, middle, bottom, across and within columns in unit and end-to-end tests. |
| Optimistic updates drift from the server. | The board could show something the database doesn't hold. | Refetch the pipeline after every move settles. Test the rollback path. |
| Floating-point positions run out of room after many moves in the same gap. | Two cards get equal positions and the order becomes unstable. | Renumber the column when gaps get small, and test it directly. |
| "Today" differs between the backend, the frontend and the tests. | Late deals and overdue follow-ups would disagree between screens or flip during a test run. | The backend supplies today in every response that needs it. Tests set it through a configuration value. |
| Sample data goes stale. | Late deals and follow-ups stop looking right as time passes. | Generate every date relative to today at seed time. |
| Tests touching real data. | Running tests could wipe the user's own records. | The test database path is separate and tests refuse to start if the path is the normal one. |
| Seeding on a new database could run over an existing one. | Data loss. | Seed only when the file doesn't exist or the tables are empty. `npm run seed` is the only reset and says what it will do. |
| Funnel with lost deals depends on stage history. | Wrong early-stage figures if history is missing. | The sample data writes full histories. The funnel counts a deal from its first stage when none exists. Test both. |
| Security checks block the dev setup. | Host or Origin checks may reject the Vite proxy and make development painful. | Allow `localhost` and `127.0.0.1` on the two known ports, and test with the proxy in Phase 1. |
| Windows and Linux are promised but only Mac is at hand. | Path separators, shell syntax in npm scripts and file permissions can differ. | Keep scripts in Node or Python rather than shell. Avoid shell-only syntax in `package.json`. Treat the file-permission rule as best effort on Windows. |
| Brand drift. | Bright colours as small text fail contrast, and borders or gradients creep in. | Define tokens once. Check contrast of darkened text colours. Review each screen against the brand skill. |
| No migration tool. | A table change after the user has real data could lose it. | Before there is real data, changes are made by editing the table definitions and running `npm run seed`. Once the data matters, or the move to Supabase starts, add migrations. Noted in the spec. |
| Frontend and backend types drift apart. | A renamed field breaks a screen without any error at build time. | Generate the frontend types from the OpenAPI output and run the generator in `npm test`, failing if the committed file is stale. |
| Scope growth. | The intent excludes sign-in, dark mode, import and export, and more. | Anything on that list goes to a later intent, not into this build. |

## Proof

`npm test` runs everything below and fails if any test fails. The tests use `data/test.db`, so running them never changes the user's data.

### Backend unit tests (pytest)

| Area | Tests | Covers |
| --- | --- | --- |
| Schema and constraints | Tables exist with foreign keys on. Invalid stage, status and type are rejected by the database. An activity with both or neither parent is rejected. | REQ-DATA-01 to REQ-DATA-06 |
| Seed | Counts and mix match the spec (organizations, contacts by status, deals by stage, activities, follow-ups due and overdue). Won deals close in each of the last 6 months. At least 3 open deals are late. Every deal past New has stage-change history. Seeding twice gives the same shape. | REQ-SEED-01 to REQ-SEED-06 |
| Organizations | Create, read, update, list with counts. Required name. Delete keeps contacts and clears their organization. Delete with deals returns 409 naming the deals. Delete-impact counts are right. | REQ-DATA-01, REQ-ORG-01, REQ-DEL-01 to REQ-DEL-03 |
| Contacts | Create, read, update, list, status filter. Email format. Optional organization. Delete removes activities and clears the main contact on deals. Delete-impact counts. | REQ-DATA-02, REQ-CON-01, REQ-CON-02, REQ-DEL-01, REQ-DEL-04 |
| Deals | Create with organization required and contact optional. Main contact must belong to the organization. Value and probability ranges. New deal goes to the bottom of its column. Delete removes activities and stage changes. Delete-impact counts. | REQ-DATA-03, REQ-PIPE-05, REQ-DEL-01, REQ-DEL-05 |
| Stage change by edit | Changing the stage in an edit resets the probability, unless the probability changed in the same edit. A stage change writes an entry. An edit that leaves the stage alone writes none. | REQ-DATA-05, REQ-DATA-07 |
| Move | Moves to the top, middle and bottom of a column, across columns, and within a column. New stage's probability applies and a hand-set one is kept until the stage changes. Stage-change entry written with the right from and to. Moving to Won or Lost sets the close date to today. Renumbering when gaps get small keeps the order. Unknown deal or bad neighbour returns an error and changes nothing. | REQ-PIPE-04, REQ-DATA-05, REQ-DATA-07, REQ-DATA-08 |
| Activities | Create on a contact or a deal. Done only with a follow-up date. Update and delete. Timeline order is newest first and mixes stage changes on deals. | REQ-DATA-04, REQ-ACT-03, REQ-ACT-04, REQ-DEL-06 |
| Dashboard | Against a small known data set: open value, expected revenue, won this month, deals won, overdue count, 12-month series with empty months as zero, funnel counts a deal in every stage it reached, lost deals counted from their history and in the final Lost bar, recent activity limited to 10 and newest first, follow-ups split into overdue and upcoming and ordered. Marking a deal won, adding a follow-up and marking one done each change the figures. | REQ-DASH-01 to REQ-DASH-07, REQ-ACT-05 |
| Logging and files | A request body containing a name and email never appears in the log. The database file is created with owner-only permissions on Mac and Linux. No secret or `.env` file is tracked by git. | SEC-09, SEC-10, SEC-12 |
| Security | Rejects a foreign `Origin` and an unknown `Host`. Accepts `localhost` and `127.0.0.1`. Rejects a non-JSON body and an oversized body. Returns no stack trace on errors. Sends the browser headers. Invalid input returns 422 and changes nothing. Tests refuse to run against the normal database path. | SEC-01 to SEC-04, SEC-06 to SEC-09, SEC-13 |

### Frontend unit tests (Vitest)

| Area | Tests | Covers |
| --- | --- | --- |
| Pipeline totals | Total value and expected revenue of open deals, per column and overall. Won and Lost left out of the open totals. Totals change when a deal moves. Empty columns give zero. | REQ-PIPE-01, REQ-PIPE-02, REQ-PIPE-06, REQ-PIPE-08 |
| Late deals | Late only when open and the close date is before today. Not late on the day itself, and never for Won or Lost. | REQ-LATE-01 |
| Funnel | Counts per stage, lost deals included, final Lost bar. | REQ-DASH-04 |
| Formatting | Money shows `US$` and thousands separators. Dates. Stage and status colours and labels. | REQ-NFR-07, REQ-DASH-01 |
| Link safety | Only `http://` and `https://` websites become links. | SEC-05 |
| Table | Search filters across columns, sorting toggles ascending and descending, and the search shows an empty state with no matches. | REQ-TBL-01, REQ-TBL-02, REQ-TBL-06 |
| Forms | Required fields, email format, value and probability ranges, the deal form offers only the chosen organization's contacts, an activity requires a follow-up date to be marked done. | REQ-DATA-02 to REQ-DATA-04, REQ-ACT-01 |
| Delete dialog | Text and counts for each record type, and an organization with deals shows the deal names and no delete button. | REQ-DEL-01 to REQ-DEL-06 |
| Pipeline move logic | The optimistic update puts the card at the right place with the right probability, and the rollback restores the earlier state. | REQ-PIPE-04, REQ-PIPE-06 |
| Components | Timeline shows entries newest first, and shows no edit or delete on a stage change. Tags show a text label as well as a colour. | REQ-ACT-02 to REQ-ACT-04, REQ-LATE-01, REQ-NFR-06 |

### End-to-end tests (Playwright Test, installed Chrome)

The database is reset before each test, and any browser console error fails the test.

| Spec | Success criterion | Covers | What it does |
| --- | --- | --- | --- |
| `start.spec.ts` | 1 | REQ-DASH-07, REQ-SEED-01 to REQ-SEED-05, REQ-NFR-01 | Opens the app and lands on the dashboard. Visits every section and sees sample data on each. |
| `organizations.spec.ts` | 2, 3 | REQ-ORG-01, REQ-ORG-02, REQ-TBL-01 to REQ-TBL-06, REQ-DEL-02, REQ-DEL-03 | Adds, searches, sorts, edits and deletes an organization. Opens one and sees its contacts and deals. Delete dialog shows counts. Deleting one with deals is blocked and names the deals. Change survives a reload. |
| `contacts.spec.ts` | 2, 3 | REQ-CON-01 to REQ-CON-03, REQ-TBL-01 to REQ-TBL-06, REQ-DEL-04 | Adds a lead, searches, sorts, edits and deletes. Filters by each status. Opens a contact and sees the organization and timeline. Delete dialog counts activities and deals. Change survives a reload. |
| `deals.spec.ts` | 2, 4 | REQ-DEAL-01, REQ-DEAL-02, REQ-DATA-07, REQ-LATE-01, REQ-TBL-01 to REQ-TBL-06, REQ-DEL-05 | Adds, searches, sorts, edits and deletes a deal. Changing the stage in the form changes the probability. Late deals are marked in the table. Change survives a reload. |
| `pipeline.spec.ts` | 4 | REQ-PIPE-01 to REQ-PIPE-08, REQ-DATA-07, REQ-DATA-08, REQ-LATE-01, REQ-NFR-03, REQ-NFR-06 | Drags a card to another column and sees its stage and probability change in the deals table. Drops a card at the top, middle and bottom of its own column and after a reload it is still there. Totals change as the card moves. Adds a deal in a column and it starts at that stage. Late cards are marked. Moves a card by keyboard. A failed move rolls back. |
| `activities.spec.ts` | 5 | REQ-ACT-01 to REQ-ACT-04, REQ-DATA-05, REQ-DEL-06 | Logs a note, call and email on a contact and a deal, with and without a follow-up. Entries show newest first. Edits and deletes them. A stage change adds "Moved from ... to ..." to the deal's timeline and the dashboard. |
| `dashboard.spec.ts` | 5, 6, 7 | REQ-DASH-01 to REQ-DASH-07, REQ-ACT-05 | Figures match the data. Overdue and upcoming follow-ups show and can be marked done. Marking a deal won changes the revenue and deal count. A new follow-up appears. The line chart, bar chart and funnel are on the page. |
| `delete-rules.spec.ts` | 2 | REQ-DEL-01 to REQ-DEL-06 | Each delete dialog states the right consequences, and the records behave as described afterwards. |
| `reset.spec.ts` | 2 | REQ-SEED-06 | Changes records, runs the reset command, and sees the sample data again. |
| `persistence.spec.ts` | 2 | REQ-NFR-02 | Changes in each section survive a reload and an app restart. |
| `scale.spec.ts` | 4 | REQ-NFR-03, REQ-TBL-01, REQ-TBL-02, REQ-PIPE-04 | Loads a database with 500 contacts and 200 deals. Search, sort and a card drag each finish within a set time (for example under 300 ms of work in the page). |
| `accessibility.spec.ts` | 7 | REQ-NFR-04, REQ-NFR-06 | Checks every page at 1280 px and 1024 px wide for no horizontal scrolling. Dialogs and the side panel trap focus and close on Escape. Every form field has a label. The pipeline can be used by keyboard alone. |
| `console.spec.ts` | 8 | REQ-NFR-05 | Visits every page and every dialog with the console watched, and fails on any error or warning. |
| `security.spec.ts` | n/a | SEC-02, SEC-06 | Pages load with the security headers. A request from another origin is refused. |

### Checks by hand

These are not automated, and they come last, before the MVP is called done (success criterion 8).

- Use the app as a salesperson would, through every section and every action, in a real browser. Covers all `REQ-` IDs, as the last check on top of the automated tests (success criterion 8).
- Look at each screen against the brand: fonts, colours, no borders on one edge, no gradient fills, plain labels, money with its currency. Covers REQ-NFR-07, REQ-DASH-02 to REQ-DASH-04 (how the charts look) and REQ-LATE-01 (late marking is clear).
- Run the documented start command on a clean checkout and confirm the first screen is the dashboard with data, with the network off. Covers REQ-NFR-01, REQ-SEED-01 to REQ-SEED-06, REQ-DASH-07.
- Run `npm audit` and `pip-audit` and record the result in `docs/STATUS.md`. Covers SEC-11.

### Traceability check

Before the MVP is called done, the "Traceability" table in `docs/spec.md` is filled in and checked:

1. List every ID in the spec (the `REQ-` and `SEC-` rows).
2. For each ID, search the code for where it is implemented and the tests for the ID in a test title. Record the file paths in "Built in" and the test names in "Tested by".
3. An ID with no test is allowed only if it appears in "Checks by hand" above, and the "Tested by" column says "Manual" with the date and who did it.
4. Set "Status" to Done, Partial, Not built or Withdrawn. Anything other than Done or Withdrawn is listed in `docs/STATUS.md` with the reason.
5. A short script, `scripts/check_traceability.py`, does steps 1 and 2 and fails if an ID in the spec has no test title containing it and isn't marked Manual or Withdrawn. It runs at the end of `npm test`, so the table cannot drift unnoticed. (New file, added in Phase 9.)

Requirements that need a person to judge them, and so end up marked Manual: REQ-NFR-07 (brand), REQ-NFR-01 (clean-checkout start, offline), SEC-11 (audit results), and the visual parts of REQ-DASH-02 to REQ-DASH-04.
