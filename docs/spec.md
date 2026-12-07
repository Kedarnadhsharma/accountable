# Spec: the Accountable MVP

Requirements and design for the MVP described in `docs/intent.md`, using the stack in `docs/TECH_STACK.md` and the brand in `.claude/skills/brand`.

## Questions

Each question has the answer this spec assumes. If an assumption is wrong, tell me and I'll change the spec before any code is written.

1. **Late deals (answered: yes).** "Still open after its expected close date" is taken as open (not Won or Lost) with a close date before today. Today's date comes from the computer's clock. Is that right? *Assumed: yes.*
2. **Stage-change entries.** Activities are only note, call or email. Stage changes are shown in the same timeline but are a separate, automatic entry type that can't be edited, and can't be marked done. They are deleted with their deal. Can they be deleted on their own? *Assumed: no.*
3. **Stage changes in a contact's timeline.** A contact's timeline shows the activities logged on the contact and on the deals where they are the main contact? *Assumed: only activities logged on the contact itself, plus a "Deals" list on the contact page. Deal timelines stay on the deal.*
4. **Moving to Won or Lost.** The close date becomes the day the deal moved, as "expected or actual close date" suggests. Moving back out of Won or Lost sets it back to its previous value? *Assumed: set to today on Won or Lost and left alone otherwise, and the user can edit it.*
5. **Won month.** The dashboard's monthly won figures use the deal's close date for the month. *Assumed: yes.*
6. **Funnel (answered).** Lost deals are included. A deal counts toward a stage if it is in that stage or a later one, or if its stage-change history shows it was in that stage before being lost. So a deal lost from Proposal counts in New, Qualified and Proposal, and the funnel ends with a separate Lost bar for the value of lost deals. Won deals count in every stage up to Won. Deals created in a later stage with no history count from the stage they started in. *Open to change: I chose history over counting every lost deal in every stage, which would overstate the early stages.*
7. **Follow-ups.** A follow-up is an activity with a follow-up date that isn't done. Overdue means the date is before today; upcoming means today or later. The dashboard shows both lists together, overdue first, and each row can be marked done there. *Assumed: yes, with no limit on how far ahead.*
8. **Activity "when it happened".** Date and time, defaulting to now, can be set to a past date. *Assumed: yes. Future values are allowed, because a planned call is an activity too.*
9. **Deal probability.** A whole number from 0 to 100. Editing the stage in the deal form (not only dragging) also resets the probability to the stage default, unless the probability was also changed in the same edit. *Assumed: yes.*
10. **Lost deals on the board.** The Lost column is shown like the others, but its figures are not counted in the board's totals. Won deals are also not counted: the board totals cover open deals only. *Assumed: yes.*
11. **Deleting an organization with deals.** The dialog names the deals and has no delete button, only Close. *Assumed: yes.*
12. **Database location.** A single file at `data/accountable.db` in the repo, ignored by git. The test database is `data/test.db`. *Assumed: fine.*
13. **Ports.** Backend on 8000, frontend on 5173, with the frontend proxying `/api` to the backend. *Assumed: fine.*
14. **Charts and fonts offline.** No internet means the fonts must be bundled rather than loaded from Google Fonts. *Assumed: use `@fontsource` packages.*
15. **Security.** Two more questions are at the end of the Security section: whether no sign-in is acceptable for the MVP, and whether a backup command is needed.

## Goals

A complete single-user sales CRM that runs locally with `npm run dev`, with five sections (Dashboard, Organizations, Contacts, Deals, Pipeline), four record types, working sample data, and the look defined by the brand. Everything in `docs/intent.md` is in scope. Everything it lists as "not in the MVP" is out.

## Requirements

### How requirements are identified

Every requirement has a unique ID in the form `REQ-<AREA>-<NN>`, and every security requirement has one in the form `SEC-<NN>`. IDs are never reused or renumbered. If a requirement is dropped, it stays in the list marked "Withdrawn", and a new requirement gets the next free number. The "Traceability" section at the end lists every ID, with columns to fill in when the build is done: where it was built and which tests prove it.

| Area | Covers |
| --- | --- |
| `DATA` | Records, fields and rules |
| `DASH` | Dashboard |
| `ORG` | Organizations section |
| `CON` | Contacts section |
| `DEAL` | Deals section |
| `PIPE` | Pipeline |
| `TBL` | Behaviour shared by the three tables |
| `ACT` | Activities and timelines |
| `DEL` | Deleting |
| `LATE` | Late deals |
| `SEED` | Sample data and reset |
| `NFR` | Running, persistence, performance, display, accessibility |
| `SEC` | Security (separate numbering, see "Security") |

### Records and fields

| ID | Record | Fields | Rules |
| --- | --- | --- | --- |
| REQ-DATA-01 | Organization | name (required), website, industry, notes | Has many contacts and many deals. |
| REQ-DATA-02 | Contact | name (required), email, phone, job title, organization (optional), status: lead, qualified or customer (required, default lead) | Email, if given, must look like an email address. |
| REQ-DATA-03 | Deal | name (required), organization (required), main contact (optional), stage (required, default New), value in USD (required, 0 or more, whole dollars), probability 0 to 100, close date (required), position in its column | The main contact, if given, should belong to the chosen organization. The form only offers that organization's contacts. |
| REQ-DATA-04 | Activity | type: note, call or email (required), contact or deal (exactly one, required), description (required), happened at, follow-up date (optional), done (default false) | Done can only be set when there is a follow-up date. |
| REQ-DATA-05 | Stage change | deal, from stage, to stage, happened at | Created by the system whenever a deal's stage changes. Read-only. |

| ID | Requirement |
| --- | --- |
| REQ-DATA-06 | Stages are New, Qualified, Proposal, Negotiation, Won and Lost, in that order, with default probabilities 10%, 25%, 50%, 75%, 100% and 0%. |
| REQ-DATA-07 | A deal takes the default probability of its new stage whenever its stage changes, by drag or by editing. A probability set by hand is kept until the stage changes, unless it is changed in the same edit as the stage. |
| REQ-DATA-08 | When a deal moves to Won or Lost, its close date becomes that day. |

### Sections

**Dashboard** (landing page, `/`)

| ID | Requirement |
| --- | --- |
| REQ-DASH-01 | Summary figures: open pipeline value, expected revenue (value × probability, summed over open deals), revenue won this month, deals won this month, and number of overdue follow-ups. |
| REQ-DASH-02 | Line chart: revenue won by month for the last 12 months. |
| REQ-DASH-03 | Bar chart: deals won by month for the same months. |
| REQ-DASH-04 | Pipeline visual: a funnel of value reaching each stage, including lost deals (see question 6), with the value and deal count for each stage and a final Lost bar. |
| REQ-DASH-05 | Recent activity: the latest 10 entries across all activities and stage changes, newest first. Each links to its contact or deal. |
| REQ-DASH-06 | Follow-ups: overdue and upcoming, each with a "Mark done" button and a link to the contact or deal. Marking done updates the list and the overdue figure right away. |
| REQ-DASH-07 | The dashboard is the landing page, and its figures match the data and change when a deal is marked won or a follow-up is added. |

**Organizations** (`/organizations`, `/organizations/:id`)

| ID | Requirement |
| --- | --- |
| REQ-ORG-01 | Table: name, industry, website, number of contacts, number of deals. |
| REQ-ORG-02 | Detail page: the fields, its contacts (linked) and its deals (linked, with stage and value). |

**Contacts** (`/contacts`, `/contacts/:id`)

| ID | Requirement |
| --- | --- |
| REQ-CON-01 | Table: name, email, phone, job title, organization, status. |
| REQ-CON-02 | A status filter (All, Lead, Qualified, Customer) sits above the table. |
| REQ-CON-03 | Detail page: the fields, the organization (linked), the deals they are main contact of, a button to log an activity, and a timeline of activities, newest first. |

**Deals** (`/deals`, `/deals/:id`)

| ID | Requirement |
| --- | --- |
| REQ-DEAL-01 | Table: name, organization, main contact, stage, value, probability, close date. Late deals are marked in the row (see REQ-LATE-01). |
| REQ-DEAL-02 | Detail page: the fields, organization and main contact (linked), a button to log an activity, and a timeline of activities and stage changes, newest first. |

**Pipeline** (`/pipeline`)

| ID | Requirement |
| --- | --- |
| REQ-PIPE-01 | One column per stage, in stage order. Each column has a header in its stage colour showing the stage, deal count, total value and expected revenue. |
| REQ-PIPE-02 | A summary panel above the board shows the total value and expected revenue of open deals, the open and late deal counts, and a bar splitting open value by stage. The layout is mockup B in `docs/mockups/`. |
| REQ-PIPE-03 | Cards show deal name, organization, value, probability and close date. Late deals are marked. |
| REQ-PIPE-04 | Drag a card to another column or to a place within a column. A card can be dropped at any position, including the top and bottom, and keeps that position after a refresh. |
| REQ-PIPE-05 | Each column has an "Add deal" button that opens the deal form with that stage preset, and the new deal starts at that stage. |
| REQ-PIPE-06 | Totals update immediately when a card is dropped, without waiting for the server. The move is rolled back with an error message if the server rejects it. |
| REQ-PIPE-07 | Clicking a card opens the deal's page. |
| REQ-PIPE-08 | The board and column totals cover open deals only. Won and Lost columns show their count and value and are labelled as closed. |

### Tables (all three lists)

| ID | Requirement |
| --- | --- |
| REQ-TBL-01 | Search box that filters across the visible text columns as you type. |
| REQ-TBL-02 | Click a column heading to sort ascending, again for descending. An arrow shows the current sort. |
| REQ-TBL-03 | "New" button that opens an add form in a side panel. |
| REQ-TBL-04 | Edit and delete buttons on each row. Edit opens the same panel as add. |
| REQ-TBL-05 | No pagination. |
| REQ-TBL-06 | Empty states say what is missing and offer the add button. A search with no matches says so. |

### Activities

| ID | Requirement |
| --- | --- |
| REQ-ACT-01 | "Log activity" on contact and deal pages opens a form: type, description, when, follow-up date (optional). |
| REQ-ACT-02 | Each timeline entry has edit and delete, and a "Mark done" control when it has an open follow-up. |
| REQ-ACT-03 | Stage changes appear as "Moved from Proposal to Negotiation" with no edit or delete, in the deal's timeline and in the dashboard's recent activity. |
| REQ-ACT-04 | Timelines show the newest entry first. |
| REQ-ACT-05 | A follow-up shows on the dashboard as upcoming or overdue until it is marked done. |

### Deleting

| ID | Requirement |
| --- | --- |
| REQ-DEL-01 | All deletes open a confirmation dialog stating the effect, with counts. The counts come from the server so they match what will actually happen. |
| REQ-DEL-02 | Organization: "3 contacts will be kept and lose this organization." |
| REQ-DEL-03 | Organization with deals: "This organization has 2 deals and can't be deleted until they are deleted or moved:" followed by the deal names as links. The dialog offers no delete button. |
| REQ-DEL-04 | Contact: "4 activities will be deleted. 1 deal will be kept and have no main contact." |
| REQ-DEL-05 | Deal: "5 activities and 3 stage changes will be deleted." |
| REQ-DEL-06 | Activity: "This activity will be deleted." Nothing else is affected. |

### Late deals

| ID | Requirement |
| --- | --- |
| REQ-LATE-01 | A deal is late when its stage is not Won or Lost and its close date is before today. In tables the close date is shown in Raspberry with a "Late" tag. On the pipeline card the same tag and colour are used. Colour is never the only signal. |

### Sample data

Created by the backend when the database file is new, and by `npm run seed`. Dates are generated relative to today so the data always looks current.

| ID | Requirement |
| --- | --- |
| REQ-SEED-01 | 12 organizations in at least 6 industries (for example analytics, healthcare, logistics, retail, finance, education). |
| REQ-SEED-02 | 40 contacts: about 12 leads, 12 qualified and 16 customers; 3 without an organization. |
| REQ-SEED-03 | 30 deals: about 5 New, 5 Qualified, 5 Proposal, 4 Negotiation, 6 Won, 5 Lost. Values from $10,000 to $250,000. The Won deals close across the last 6 months with at least one in every month. The open deals close over the next 4 months, and 3 of them have a close date in the past. |
| REQ-SEED-04 | About 60 activities, a mix of notes, calls and emails, with about 8 follow-ups due in the next 2 weeks and 4 overdue, and some follow-ups already done. |
| REQ-SEED-05 | A stage-change entry for each stage a deal has moved through, so every deal past New has a full history. Lost deals are lost from different stages (some from New, some from Qualified, Proposal or Negotiation), which gives the funnel realistic early-stage figures. |
| REQ-SEED-06 | `npm run seed` resets the database to the sample data. |

### Non-functional

| ID | Requirement |
| --- | --- |
| REQ-NFR-01 | Runs with `npm run dev`, works on Mac, Linux and Windows, needs no internet. |
| REQ-NFR-02 | All changes are written to SQLite straight away, and are still there after a refresh and after a restart. |
| REQ-NFR-03 | 500 contacts and 200 deals filter, sort and drag with no visible delay. |
| REQ-NFR-04 | Light mode, laptop or desktop width (design for 1280 px and up, usable at 1024 px). |
| REQ-NFR-05 | No errors in the browser console. |
| REQ-NFR-06 | Keyboard: dialogs trap focus and close on Escape, form fields have labels, drag and drop has a keyboard alternative (see Pipeline design). |
| REQ-NFR-07 | The look follows the brand: fonts, colours, surfaces and tone from `.claude/skills/brand`. |
| REQ-NFR-08 | `npm test` runs all tests and fails if any fails. Tests use their own database and never change the user's data. |

## Design

### Architecture

Code is grouped by business area, with a small shared core. Adding a later module (for example invoices) means adding a folder on each side and leaving the existing ones alone.

```
accountable/
  package.json            npm scripts, workspace: frontend
  pyproject.toml, uv.lock
  scripts/                check_traceability.py, generate API types
  backend/
    app/
      main.py             creates the app, mounts each module's router
      seed.py             sample data, reset command
      core/               config, database engine, security middleware, errors
      stages.py           stage list, order, default probabilities (one source of truth)
      organizations/      router.py, schemas.py, tables.py, queries.py
      contacts/           same
      deals/              same, plus ordering.py (drag positions) and the move rules
      activities/         same, plus the stage-change entries
      dashboard/          read-only figures built from the other modules
    tests/                one folder per module above, plus core and seed
  frontend/
    src/
      app/                router, layout shell, query client
      shared/             DataTable, SidePanel, ConfirmDelete, tags, formatting, API client, generated API types, brand tokens
      features/
        organizations/    list page, detail page, form, query hooks
        contacts/         same
        deals/            same
        pipeline/         board, columns, cards, summary panel, drag logic
        activities/       timeline, log-activity form
        dashboard/        figures, charts, funnel, follow-ups
  e2e/                    Playwright Test
  data/                   accountable.db (git-ignored)
```

Rules that keep it modular without extra layers:

- **Backend modules:** each owns its tables, its request and response models, its queries (SQLAlchemy Core) and its router. `queries.py` holds plain functions, with no base classes or generic repositories. Rules that go beyond a single query (moving a deal, delete impact, stage-change entries) sit in a named function in the module that owns them.
- **Tables:** all modules register their tables on one shared metadata object in `core/`, so foreign keys work. Modules import each other's tables only for joins and delete rules, never each other's routers.
- **Dashboard:** it only reads, and it is the one module allowed to read across all the others.
- **Frontend features:** a feature may use `shared/` and may link to another feature's pages. It does not import another feature's internals. Components used by two or more features move to `shared/`.
- **Stages:** the backend owns the stage list and default probabilities and serves them at `GET /api/stages`. The frontend adds only each stage's colour and icon.
- **API types:** TypeScript types for requests and responses are generated from FastAPI's OpenAPI output (`npm run types`), so the two sides cannot disagree. The generated file is committed.
- **Sign-in later:** all routers are mounted in `main.py`, so one shared dependency in `core/` can guard them. No user columns are added now.
- **No migration tool in the MVP.** The database is created from the table definitions when the file is new. A table change before there is real data is handled by running `npm run seed`. Adding migrations is a decision for when the data matters or the move to Supabase begins.

The frontend only talks to the backend's JSON API under `/api`. The backend is the only thing that touches the database.

### Libraries

The stack says to prefer mature libraries. Proposed:

| Need | Library |
| --- | --- |
| Routing | React Router |
| Server data and optimistic updates | TanStack Query |
| Tables (sort, filter) | TanStack Table |
| Drag and drop | dnd-kit (with its sortable preset and keyboard sensor) |
| Charts | Recharts |
| Styling | Tailwind CSS, with the brand colours and fonts as theme tokens |
| Forms and validation | React Hook Form with Zod |
| Fonts | `@fontsource/instrument-sans`, `@fontsource/instrument-serif`, `@fontsource/jetbrains-mono` |
| API types for the frontend | `openapi-typescript`, generated from FastAPI's OpenAPI output |
| Backend validation | Pydantic (comes with FastAPI) |
| Backend server | Uvicorn |

### Data model

SQLite, accessed with SQLAlchemy Core table definitions and expression language, no raw SQL. Foreign keys are switched on for every connection.

```
organizations(id, name, website, industry, notes, created_at, updated_at)
contacts(id, name, email, phone, job_title, organization_id NULL -> organizations ON DELETE SET NULL, status, created_at, updated_at)
deals(id, name, organization_id -> organizations ON DELETE RESTRICT, contact_id NULL -> contacts ON DELETE SET NULL,
      stage, value, probability, close_date, position, created_at, updated_at)
activities(id, type, contact_id NULL -> contacts ON DELETE CASCADE, deal_id NULL -> deals ON DELETE CASCADE,
           description, happened_at, follow_up_date NULL, done, created_at, updated_at)
          CHECK exactly one of contact_id, deal_id is set
stage_changes(id, deal_id -> deals ON DELETE CASCADE, from_stage, to_stage, happened_at)
```

- Ids are integers. Dates are ISO strings (`YYYY-MM-DD`), timestamps are ISO 8601 UTC. Values are integer dollars.
- `stage` and `status` and `type` are text with CHECK constraints listing the allowed values.
- Indexes on `deals(stage, position)`, `activities(contact_id)`, `activities(deal_id)`, `activities(follow_up_date)`.
- The database enforces the delete rules in REQ-DEL-01 to REQ-DEL-06, and the API checks first so it can return counts and a clear message.

#### Deal ordering

`position` is a float within a stage. Dropping a card between two others gets the midpoint of their positions; at the top it gets the first position minus 1; at the bottom, the last plus 1. When two positions get closer than a small threshold, the server renumbers that column to 1, 2, 3 and so on. New deals go to the bottom of their column. The pipeline and the deals table both return deals in this order within a stage.

### API

JSON, under `/api`. Errors use `{ "detail": "message" }` with 404 for missing records, 409 for blocked deletes and 422 for invalid input.

| Method and path | Purpose |
| --- | --- |
| `GET /stages` | The stage list in order, with default probabilities. |
| `GET /organizations` | List with contact and deal counts. |
| `POST /organizations` | Create. |
| `GET /organizations/{id}` | One, with its contacts and deals. |
| `PATCH /organizations/{id}` | Update. |
| `GET /organizations/{id}/delete-impact` | Counts and deal names for the dialog. |
| `DELETE /organizations/{id}` | Delete. 409 if it has deals. |
| `GET/POST /contacts`, `GET/PATCH/DELETE /contacts/{id}`, `GET /contacts/{id}/delete-impact` | Same shape. `GET /contacts?status=lead` filters. Detail includes the organization, deals and activities. |
| `GET/POST /deals`, `GET/PATCH/DELETE /deals/{id}`, `GET /deals/{id}/delete-impact` | Same shape. Detail includes the organization, main contact and timeline. |
| `POST /deals/{id}/move` | Body `{ stage, before_id?, after_id? }`. Sets stage and position, applies the new stage's probability if the stage changed, writes a stage-change entry, returns the updated deal. |
| `POST /activities` | Create, with `contact_id` or `deal_id`. |
| `PATCH /activities/{id}` | Update, including marking done. |
| `DELETE /activities/{id}` | Delete. |
| `GET /dashboard` | All dashboard figures, series, funnel, recent activity and follow-ups in one response, so the page loads in one call. |

Search and sorting happen in the browser, since volumes are small. `PATCH` on a deal that changes the stage behaves like a move to the bottom of the new column.

The server computes "today" for follow-ups and late deals in the computer's local time zone, and the dashboard response includes it, so the frontend and backend agree.

### Frontend behaviour

- **Layout:** a fixed left sidebar with the product name and the five sections, and a content area on the `#F0F4F5` page background. White rounded panels hold content, with no outlines.
- **Data fetching:** TanStack Query holds one cache per list. Any change invalidates the affected lists and the dashboard.
- **Add and edit:** a side panel slides in from the right with the form. Errors show beside the field. Save closes the panel and the row appears or updates.
- **Pipeline moves:** on drop, the cache is updated at once (card position, stage, probability, and the column and board totals computed from the cached deals), then `POST /deals/{id}/move` is sent. On failure the cache is restored and an error message shows.
- **Keyboard drag:** cards can be picked up with Space, moved with the arrow keys and dropped with Space.
- **Totals** are computed in one shared function used by the board, so the columns and the header always agree.

### Look and feel

From the brand skill.

- **Fonts:** Instrument Sans for headings and body. Instrument Serif only for the dashboard greeting line. JetBrains Mono for ids, and for money and other figures in tables and cards, so digits line up.
- **Colour:**
  - Midnight `#073B4C` for text. Sea Mist is for dark backgrounds only, so it is not used.
  - Page `#F0F4F5`, panels and cards white.
  - Primary buttons Sea Green `#06D6A0` with Midnight text.
  - Late and destructive actions Raspberry `#EF476F`, with white text on filled buttons.
  - Links and information use Cerulean `#118AB2`.
  - Sea Green and Marigold are too bright for small text, so small text in those hues uses a darkened version, checked for contrast.
- **Stage colours** (used on pipeline columns, stage tags and the funnel): New Sea Green, Qualified Marigold, Proposal Coral, Negotiation Cerulean, Won Midnight, Lost a muted grey-blue. Won and Lost are told apart by label and icon as well as colour. The first three follow the brand's "three things side by side" order, with Cerulean fourth.
- **Contact status colours:** lead Marigold, qualified Cerulean, customer Sea Green, shown as tags with a text label.
- **Charts:** line chart in Cerulean, bar chart in Sea Green, funnel in the stage colours. Axis text in Midnight at reduced weight, light gridlines, tooltips with the exact figure.
- **Surfaces:** rounded panels with no outline and a soft shadow only if needed to separate from the page. No one-sided borders, no single-line border at the top of the page, no gradient fills.
- **Tone:** plain business English. Short labels such as "New deal", "Log activity", "Mark done". No exclamation marks. Money is always shown with its currency: column headings and chart axes say USD, and figures use the `US$` prefix, for example `US$85,000`. Empty states are one plain sentence.

### User flows

**Add a deal from the pipeline**

```mermaid
flowchart TD
    A[Pipeline] --> B[Click Add deal in a column]
    B --> C[Side panel opens, stage preset]
    C --> D{Form valid?}
    D -- No --> E[Errors shown beside fields] --> C
    D -- Yes --> F[Save]
    F --> G[Card appears at the bottom of the column]
    G --> H[Column and board totals update]
```

**Move a deal between stages**

```mermaid
flowchart TD
    A[Drag card] --> B[Drop in a column, at any position]
    B --> C[Board updates at once: position, stage, probability, totals]
    C --> D[Server saves the move]
    D --> E{Saved?}
    E -- Yes --> F[Stage change entry added to the deal timeline and recent activity]
    E -- No --> G[Board restored, error message shown]
```

**Log a follow-up and finish it**

```mermaid
flowchart TD
    A[Open a contact or deal] --> B[Log activity]
    B --> C[Choose type, write description, set follow-up date]
    C --> D[Save]
    D --> E[Entry at the top of the timeline]
    D --> F[Follow-up listed on the dashboard, upcoming or overdue]
    F --> G[Mark done, on the dashboard or the timeline]
    G --> H[Removed from follow-ups, overdue count updates]
```

**Delete a record**

```mermaid
flowchart TD
    A[Click delete on a row] --> B[Dialog fetches the impact from the server]
    B --> C{Organization with deals?}
    C -- Yes --> D[Dialog names the deals, only Close is offered]
    C -- No --> E[Dialog states what is deleted and what is kept, with counts]
    E --> F{Confirm?}
    F -- Cancel --> G[Nothing changes]
    F -- Delete --> H[Record removed, list and dashboard refresh]
```

**Navigation map**

```mermaid
flowchart LR
    Dash[Dashboard] --> Deal
    Dash --> Contact
    Org[Organizations] --> OrgD[Organization page]
    OrgD --> Contact[Contact page]
    OrgD --> Deal[Deal page]
    Con[Contacts] --> Contact
    Deals[Deals] --> Deal
    Pipe[Pipeline] --> Deal
    Contact --> OrgD
    Contact --> Deal
    Deal --> OrgD
    Deal --> Contact
```

### Wireframes

Low fidelity, at 1280 px wide. They show layout and content, not final styling.

**Shell (all screens)**

```
+----------------+---------------------------------------------------------+
| Accountable    |  Page title                              [ New deal ]   |
|                |                                                         |
| > Dashboard    |  (page content in white rounded panels on #F0F4F5)      |
|   Organizations|                                                         |
|   Contacts     |                                                         |
|   Deals        |                                                         |
|   Pipeline     |                                                         |
|                |                                                         |
+----------------+---------------------------------------------------------+
```

**Dashboard**

```
+---------------------------------------------------------------------------+
| Good morning                                              (Instrument Serif)|
| +-----------+ +-----------+ +-----------+ +-----------+ +-----------+     |
| | Open      | | Expected  | | Won this  | | Deals won | | Overdue   |     |
| | pipeline  | | revenue   | | month     | | this month| | follow-ups|     |
| | US$1.2M   | | US$540k   | | US$180k   | | 3         | | 4         |     |
| +-----------+ +-----------+ +-----------+ +-----------+ +-----------+     |
| +-----------------------------------+ +---------------------------------+ |
| | Revenue won by month (USD)        | | Deals won by month              | |
| |        .--.      .-'              | |   ##       ##                   | |
| |   .--'`    `-..-'                 | |   ##  ##   ##  ##   ##          | |
| | Jan  Mar  May  Jul  Sep  Nov      | | Jan  Mar  May  Jul  Sep  Nov    | |
| +-----------------------------------+ +---------------------------------+ |
| +-----------------------------------+ +---------------------------------+ |
| | Pipeline funnel                   | | Follow-ups                      | |
| | New         ################ 1.4M | | OVERDUE                         | |
| | Qualified   ############     1.1M | | [ ] Call Dana, Acme   3 Dec  [x]| |
| | Proposal    ########         800k | | UPCOMING                        | |
| | Negotiation #####            450k | | [ ] Send quote, Orbit 8 Dec  [x]| |
| | Won         ###              300k | +---------------------------------+ |
| | Lost        ##               210k | | Recent activity                 | |
| +-----------------------------------+ | Moved from Proposal to Negotia..| |
|                                       | Call with Sam Lee, Orbit        | |
|                                       +---------------------------------+ |
+---------------------------------------------------------------------------+
```

**List page (Organizations, Contacts, Deals share this layout)**

```
+---------------------------------------------------------------------------+
| Contacts                                                  [ New contact ] |
| +-----------------------------------------------------------------------+ |
| | [ Search...        ]   Status: ( All | Lead | Qualified | Customer )  | |
| |-----------------------------------------------------------------------| |
| | Name v        Email        Phone     Job title   Organization  Status | |
| | Dana Cruz     dana@...     555-...   CTO         Acme          Lead   | |
| | Sam Lee       sam@...      555-...   Buyer       Orbit         Customer| |
| |                                                         [edit] [delete]| |
| +-----------------------------------------------------------------------+ |
+---------------------------------------------------------------------------+
```

The Deals table has the same layout with deal columns. A late deal shows its close date in Raspberry with a "Late" tag.

**Add or edit panel**

```
                                         +-----------------------------+
 (page dimmed)                           | New deal              [ X ] |
                                         |                             |
                                         | Name *        [___________] |
                                         | Organization *[ v         ] |
                                         | Main contact  [ v         ] |
                                         | Stage         [ New v     ] |
                                         | Value (USD) * [___________] |
                                         | Probability % [ 10        ] |
                                         | Close date *  [ yyyy-mm-dd] |
                                         |                             |
                                         |        [ Cancel ] [ Save ]  |
                                         +-----------------------------+
```

**Pipeline** (chosen design: mockup B, `docs/mockups/pipeline-b-colour-headers.html`)

```
+---------------------------------------------------------------------------+
| Pipeline                                                    [ New deal ]  |
| +-----------------------------------------------------------------------+ |
| | Open value     Expected revenue   Open deals   Late                   | |
| | US$1,391,000   US$661,050         14           3                      | |
| | [====== New ===][=== Qualified ===][==== Proposal ====][= Negotiation =]| |
| | o New US$153k  o Qualified US$338k  o Proposal US$455k  o Negot. US$445k| |
| +-----------------------------------------------------------------------+ |
| +--------+ +----------+ +----------+ +-------------+ +-------+ +--------+ |
| |New    4| |Qualified4| |Proposal 3| |Negotiation 3| |Won   2| |Lost   2| |
| |$153k   | |$338k     | |$455k     | |$445k        | |$130k  | |$64k    | |
| | Exp $15k| | Exp $85k | | Exp $228k| | Exp $334k   | | closed| | closed | |
| |(filled header in stage colour)                                         |
| |[+ Add] | |[+ Add]   | |[+ Add]   | |[+ Add]      | |[+ Add]| |[+ Add] | |
| |+------+| |+--------+| |+--------+| |+-----------+| |+-----+| |+------+| |
| ||Deal  || ||Deal    || ||Deal    || ||Deal       || ||Deal || ||Deal  || |
| ||Org   || ||Org     || ||Org     || ||Org        || ||Org  || ||Org   || |
| ||$40k 10%|| ||$85k 25%|| ||$120k 50%|| ||$95k 75% || ||$58k || ||$39k  || |
| ||22 Jan || ||14 Feb  || ||20 Dec  || ||3 Dec LATE|| ||24 Nov|| ||19 Nov|| |
| |+------+| |+--------+| |+--------+| |+-----------+| |+-----+| |+------+| |
| +--------+ +----------+ +----------+ +-------------+ +-------+ +--------+ |
+---------------------------------------------------------------------------+
```

- The summary panel at the top shows open value, expected revenue, open deals and late deals, with a bar that splits open value by stage (New to Negotiation) and a legend with each stage's value.
- Each column has a header filled with the stage colour (New Sea Green, Qualified Marigold, Proposal Coral, Negotiation Cerulean, Won Midnight, Lost grey-blue), showing the stage, deal count, value and expected revenue. Won and Lost headers show "closed" instead of expected revenue.
- Below the header sit the "Add deal" button and the cards, on the page background with no lane behind them.
- Cards are white. A late card has a pale Raspberry background and a "Late" tag.
- The header and column figures cover open deals only (see question 10). Won and Lost columns show their count and value, and the headers say they are closed.

**Deal detail** (contact detail is the same without the stage strip)

```
+---------------------------------------------------------------------------+
| < Deals   Renewal, Acme                           [ Edit ] [ Delete ]     |
| +-----------------------------------+ +---------------------------------+ |
| | Stage: Proposal    Value US$85,000| | Organization: Acme   (link)     | |
| | Probability 50%    Close 9 Feb 26 | | Main contact: Dana Cruz (link)  | |
| | Late                              | |                                 | |
| +-----------------------------------+ +---------------------------------+ |
| Timeline                                              [ Log activity ]    |
| +-----------------------------------------------------------------------+ |
| | Call   Discussed pricing. Follow-up 12 Dec         [edit][delete][Done]| |
| | Moved from Qualified to Proposal                   (no actions)       | |
| | Note   Intro meeting notes                         [edit][delete]     | |
| +-----------------------------------------------------------------------+ |
+---------------------------------------------------------------------------+
```

**Delete dialog**

```
        +------------------------------------------+
        | Delete Dana Cruz?                        |
        | 4 activities will be deleted.            |
        | 1 deal will be kept and have no main     |
        | contact.                                 |
        |                  [ Cancel ] [ Delete ]   |
        +------------------------------------------+
```

### Testing

Matches `docs/TECH_STACK.md`.

- **Backend (pytest):** each endpoint, validation errors, delete rules and counts, probability changes on stage change, stage-change entries, position maths and renumbering, dashboard figures against a small known data set, sample data counts. Uses `data/test.db` recreated per run.
- **Frontend (Vitest):** totals and expected-revenue function, late-deal check, funnel calculation, table sort and search, form validation, delete dialog text.
- **End to end (Playwright Test, installed Chrome):** starts the app against the test database. One test per success criterion in `docs/intent.md`, including a drag between columns and within a column that survives a reload, delete dialogs for each record type, a follow-up showing on the dashboard and being marked done, and a check that the browser console has no errors on every page.
- **Manual pass:** before calling the MVP done, run it in a real browser as described in success criterion 8 and look at every screen.

### Build order

1. Repo scaffolding, npm scripts, backend with database, tables and sample data, `npm run seed`.
2. Organizations, contacts and deals API with tests.
3. Activities, stage changes and the move endpoint with tests.
4. Frontend shell, brand tokens, shared table, side panel and delete dialog.
5. Organizations, Contacts and Deals pages with detail pages and timelines.
6. Pipeline board.
7. Dashboard API and page.
8. Security items from the Security section (host binding, origin and host checks, headers, limits) are built with steps 1 and 2 and tested as they go.
9. End-to-end tests, manual browser pass, update `docs/STATUS.md`.

## Security

The MVP has one user on their own computer and no sign-in. That keeps the exposure small, but a local web server with no login can still be reached by other programs, other devices on the network and other websites open in the same browser. Requirements are split into what the MVP does and what is for later.

### In the MVP

| ID | Area | Requirement |
| --- | --- | --- |
| SEC-01 | Network exposure | The backend and the dev server listen on `127.0.0.1` only, so other devices on the network cannot reach them. Binding to anything else needs an explicit setting. |
| SEC-02 | Cross-site requests | A website open in the same browser must not be able to read or change the data. The API accepts only JSON bodies (`Content-Type: application/json`), sends no permissive CORS headers, and rejects requests whose `Origin` or `Host` is not `localhost` or `127.0.0.1` on the app's ports. The Host check also blocks DNS rebinding. |
| SEC-03 | Input validation | Every request body and query parameter is validated by Pydantic: types, lengths (for example name 200 characters, notes 5,000), allowed values for stage, status and type, number ranges for value and probability, date formats. Invalid input gets a 422 and changes nothing. |
| SEC-04 | SQL injection | All database access uses SQLAlchemy Core expressions with bound parameters. No raw SQL and no string-built queries. |
| SEC-05 | Cross-site scripting | React escapes text by default. `dangerouslySetInnerHTML` is not used. A website value is only rendered as a link if it starts with `http://` or `https://`, so `javascript:` links can't be stored and clicked. |
| SEC-06 | Browser headers | The app is served with `Content-Security-Policy` (own origin only for scripts, styles, fonts and connections; no inline scripts), `X-Content-Type-Options: nosniff`, `Referrer-Policy: no-referrer` and `X-Frame-Options: DENY`. Fonts are bundled, so no third-party origins are needed. |
| SEC-07 | Error handling | The API returns short messages and never stack traces or file paths. Details go to the local log only. |
| SEC-08 | Request limits | A maximum request body size, and a maximum length for search text. |
| SEC-09 | Data files | `data/` is git-ignored and the database file is created readable and writable by the current user only. The seed command only touches the configured database path. |
| SEC-10 | Logging | The log records method, path, status and timing. It does not record request bodies, so names, emails and notes stay out of logs. |
| SEC-11 | Dependencies | Lockfiles are committed (`package-lock.json`, `uv.lock`). `npm audit` and `pip-audit` are documented and run before release. Dependencies are pinned and kept to well-maintained libraries. |
| SEC-12 | Secrets | The MVP has none. Any later secret comes from environment variables, and `.env` files are git-ignored. |
| SEC-13 | Tests | Backend tests cover rejected origins and hosts, oversized bodies, invalid input, and the link-scheme rule. An end-to-end test confirms the pages load with the security headers and no console errors. |

### For later

These are outside the MVP, but the design leaves room for them.

| Area | Requirement |
| --- | --- |
| Sign-in | Supabase provides sign-in. Every API route requires a valid session token, checked on the server. |
| Authorisation | Each record belongs to an owner or team. Postgres row-level security enforces it, not only the API. Roles (for example owner, member, read-only) decide who can delete. |
| Transport | HTTPS only on Render, with HTTP redirected and HSTS on. Cookies, if used, are `Secure`, `HttpOnly` and `SameSite`. |
| CSRF | With cookie-based sessions, add CSRF tokens or `SameSite=Strict`. Bearer tokens in headers avoid the issue. |
| Rate limiting | Limit sign-in attempts and write requests per user and per address. |
| Audit trail | Record who created, changed or deleted what and when, which the intent already flags as a later need. |
| Data protection | Contacts hold personal data. Encryption at rest through the hosted database, a documented backup and restore process, a way to delete a person's data on request, and a privacy notice. |
| Secrets and config | Secrets held in Render's environment settings, rotated on a schedule, never in the repository. A secret scanner in CI. |
| Supply chain | Automated dependency updates and scanning in CI, and a review step for new dependencies. |
| Monitoring | Error tracking and alerts for repeated failed sign-ins or unusual deletes. |

### Questions for you

- Is it acceptable that anyone with access to your computer and browser can see the data, since the MVP has no sign-in? Disk encryption (FileVault, BitLocker) is the practical protection for now.
- Should the MVP include a one-command backup of the database file? It's not in the intent. *Assumed: no, copy `data/accountable.db`.*

## Traceability

One row per requirement ID. "Intent criterion" is the success criterion in `docs/intent.md` the requirement supports (n/a means the intent doesn't number it). "Plan phase" is the phase in `docs/plan.md` that builds it. Fill in "Built in" and "Tested by" when the build is done, using file paths and test names, so each ID can be followed from the spec to the code to the proof. Set "Status" to Done, Partial, Withdrawn or Not built.

| ID | Summary | Intent criterion | Plan phase | Built in | Tested by | Status |
| --- | --- | --- | --- | --- | --- | --- |
| REQ-DATA-01 | Organization - name (required), website, industry, notes - Has many contacts... | 2 | 1-3 | | | |
| REQ-DATA-02 | Contact - name (required), email, phone, job title, organization (optional),... | 2 | 1-3 | | | |
| REQ-DATA-03 | Deal - name (required), organization (required), main contact (optional),... | 2 | 1-3 | | | |
| REQ-DATA-04 | Activity - type: note, call or email (required), contact or deal (exactly... | 2 | 1-3 | | | |
| REQ-DATA-05 | Stage change - deal, from stage, to stage, happened at - Created by the... | 2 | 1-3 | | | |
| REQ-DATA-06 | Stages are New, Qualified, Proposal, Negotiation, Won and Lost, in that... | 2 | 1-3 | | | |
| REQ-DATA-07 | A deal takes the default probability of its new stage whenever its stage... | 4 | 3 | | | |
| REQ-DATA-08 | When a deal moves to Won or Lost, its close date becomes that day. | 4 | 3 | | | |
| REQ-DASH-01 | Summary figures: open pipeline value, expected revenue (value × probability,... | 5, 6, 7 | 4, 8 | | | |
| REQ-DASH-02 | Line chart: revenue won by month for the last 12 months. | 5, 6, 7 | 4, 8 | | | |
| REQ-DASH-03 | Bar chart: deals won by month for the same months. | 5, 6, 7 | 4, 8 | | | |
| REQ-DASH-04 | Pipeline visual: a funnel of value reaching each stage, including lost deals... | 5, 6, 7 | 4, 8 | | | |
| REQ-DASH-05 | Recent activity: the latest 10 entries across all activities and stage... | 5, 6, 7 | 4, 8 | | | |
| REQ-DASH-06 | Follow-ups: overdue and upcoming, each with a "Mark done" button and a link... | 5, 6, 7 | 4, 8 | | | |
| REQ-DASH-07 | The dashboard is the landing page, and its figures match the data and change... | 6 | 4, 8 | | | |
| REQ-ORG-01 | Table: name, industry, website, number of contacts, number of deals. | 2, 3 | 6 | | | |
| REQ-ORG-02 | Detail page: the fields, its contacts (linked) and its deals (linked, with... | 2, 3 | 6 | | | |
| REQ-CON-01 | Table: name, email, phone, job title, organization, status. | 2, 3 | 6 | | | |
| REQ-CON-02 | A status filter (All, Lead, Qualified, Customer) sits above the table. | 2, 3 | 6 | | | |
| REQ-CON-03 | Detail page: the fields, the organization (linked), the deals they are main... | 2, 3 | 6 | | | |
| REQ-DEAL-01 | Table: name, organization, main contact, stage, value, probability, close... | 2, 4 | 6 | | | |
| REQ-DEAL-02 | Detail page: the fields, organization and main contact (linked), a button to... | 2, 4 | 6 | | | |
| REQ-PIPE-01 | One column per stage, in stage order. Each column has a header in its stage... | 4 | 7 | | | |
| REQ-PIPE-02 | A summary panel above the board shows the total value and expected revenue... | 4 | 7 | | | |
| REQ-PIPE-03 | Cards show deal name, organization, value, probability and close date. Late... | 4 | 7 | | | |
| REQ-PIPE-04 | Drag a card to another column or to a place within a column. A card can be... | 4 | 7 | | | |
| REQ-PIPE-05 | Each column has an "Add deal" button that opens the deal form with that... | 4 | 7 | | | |
| REQ-PIPE-06 | Totals update immediately when a card is dropped, without waiting for the... | 4 | 7 | | | |
| REQ-PIPE-07 | Clicking a card opens the deal's page. | 4 | 7 | | | |
| REQ-PIPE-08 | The board and column totals cover open deals only. Won and Lost columns show... | 4 | 7 | | | |
| REQ-TBL-01 | Search box that filters across the visible text columns as you type. | 2 | 5, 6 | | | |
| REQ-TBL-02 | Click a column heading to sort ascending, again for descending. An arrow... | 2 | 5, 6 | | | |
| REQ-TBL-03 | "New" button that opens an add form in a side panel. | 2 | 5, 6 | | | |
| REQ-TBL-04 | Edit and delete buttons on each row. Edit opens the same panel as add. | 2 | 5, 6 | | | |
| REQ-TBL-05 | No pagination. | 2 | 5, 6 | | | |
| REQ-TBL-06 | Empty states say what is missing and offer the add button. A search with no... | 2 | 5, 6 | | | |
| REQ-ACT-01 | "Log activity" on contact and deal pages opens a form: type, description,... | 5 | 3, 6 | | | |
| REQ-ACT-02 | Each timeline entry has edit and delete, and a "Mark done" control when it... | 5 | 3, 6 | | | |
| REQ-ACT-03 | Stage changes appear as "Moved from Proposal to Negotiation" with no edit or... | 5 | 3, 6 | | | |
| REQ-ACT-04 | Timelines show the newest entry first. | 5 | 3, 6 | | | |
| REQ-ACT-05 | A follow-up shows on the dashboard as upcoming or overdue until it is marked... | 5 | 4, 8 | | | |
| REQ-DEL-01 | All deletes open a confirmation dialog stating the effect, with counts. The... | 2 | 2, 6 | | | |
| REQ-DEL-02 | Organization: "3 contacts will be kept and lose this organization." | 2 | 2, 6 | | | |
| REQ-DEL-03 | Organization with deals: "This organization has 2 deals and can't be deleted... | 2 | 2, 6 | | | |
| REQ-DEL-04 | Contact: "4 activities will be deleted. 1 deal will be kept and have no main... | 2 | 2, 6 | | | |
| REQ-DEL-05 | Deal: "5 activities and 3 stage changes will be deleted." | 2 | 2, 6 | | | |
| REQ-DEL-06 | Activity: "This activity will be deleted." Nothing else is affected. | 2 | 2, 6 | | | |
| REQ-LATE-01 | A deal is late when its stage is not Won or Lost and its close date is... | 4 | 6, 7 | | | |
| REQ-SEED-01 | 12 organizations in at least 6 industries (for example analytics,... | 1, 2 | 1 | | | |
| REQ-SEED-02 | 40 contacts: about 12 leads, 12 qualified and 16 customers; 3 without an... | 1, 2 | 1 | | | |
| REQ-SEED-03 | 30 deals: about 5 New, 5 Qualified, 5 Proposal, 4 Negotiation, 6 Won, 5... | 1, 2 | 1 | | | |
| REQ-SEED-04 | About 60 activities, a mix of notes, calls and emails, with about 8... | 1, 2 | 1 | | | |
| REQ-SEED-05 | A stage-change entry for each stage a deal has moved through, so every deal... | 1, 2 | 1 | | | |
| REQ-SEED-06 | `npm run seed` resets the database to the sample data. | 2 | 1 | | | |
| REQ-NFR-01 | Runs with `npm run dev`, works on Mac, Linux and Windows, needs no internet. | 1 | 0, 9 | | | |
| REQ-NFR-02 | All changes are written to SQLite straight away, and are still there after a... | 2 | 1, 9 | | | |
| REQ-NFR-03 | 500 contacts and 200 deals filter, sort and drag with no visible delay. | 1, 7, 8 | 0, 9 | | | |
| REQ-NFR-04 | Light mode, laptop or desktop width (design for 1280 px and up, usable at... | 1, 7, 8 | 0, 9 | | | |
| REQ-NFR-05 | No errors in the browser console. | 8 | 9 | | | |
| REQ-NFR-06 | Keyboard: dialogs trap focus and close on Escape, form fields have labels,... | 1, 7, 8 | 0, 9 | | | |
| REQ-NFR-07 | The look follows the brand: fonts, colours, surfaces and tone from... | 7 | 5, 8 | | | |
| REQ-NFR-08 | `npm test` runs all tests and fails if any fails. Tests use their own... | 8 | 0, 9 | | | |
| SEC-01 | Network exposure - The backend and the dev server listen on `127.0.0.1`... | n/a | 1, 9 | | | |
| SEC-02 | Cross-site requests - A website open in the same browser must not be able to... | n/a | 1, 9 | | | |
| SEC-03 | Input validation - Every request body and query parameter is validated by... | n/a | 1, 9 | | | |
| SEC-04 | SQL injection - All database access uses SQLAlchemy Core expressions with... | n/a | 1, 9 | | | |
| SEC-05 | Cross-site scripting - React escapes text by default.... | n/a | 1, 9 | | | |
| SEC-06 | Browser headers - The app is served with `Content-Security-Policy` (own... | n/a | 1, 9 | | | |
| SEC-07 | Error handling - The API returns short messages and never stack traces or... | n/a | 1, 9 | | | |
| SEC-08 | Request limits - A maximum request body size, and a maximum length for... | n/a | 1, 9 | | | |
| SEC-09 | Data files - `data/` is git-ignored and the database file is created... | n/a | 1, 9 | | | |
| SEC-10 | Logging - The log records method, path, status and timing. It does not... | n/a | 1, 9 | | | |
| SEC-11 | Dependencies - Lockfiles are committed (`package-lock.json`, `uv.lock`).... | n/a | 1, 9 | | | |
| SEC-12 | Secrets - The MVP has none. Any later secret comes from environment... | n/a | 1, 9 | | | |
| SEC-13 | Tests - Backend tests cover rejected origins and hosts, oversized bodies,... | n/a | 1, 9 | | | |
