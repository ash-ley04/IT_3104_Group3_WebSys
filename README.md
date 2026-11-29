# ANI — Agricultural Production & Financial Analytics System

Farmers record harvests, expenses and sales. ANI calculates yield, cost and profit by crop and cycle, shows
dashboards and reports, and **Annie**, the built-in AI assistant, answers questions about the farmer's own
records. Built from the *ANI – Detailed System Flow & Feature Guide* and the *Web App UI/UX Design*.

| Layer | Tech |
|---|---|
| Frontend | HTML, CSS, vanilla JavaScript (no build step), Chart.js (vendored) |
| Backend | Python 3.10+ / Flask, SQLAlchemy |
| Database | SQLite out of the box · MySQL 8 for deployment (`schema.sql` included) |
| Annie | Anthropic API with tool calling, **plus** a built-in rule-based "basic mode" (no API key needed) |
| Reports | CSV + PDF (ReportLab) |

## Run it (2 minutes)

```bash
cd ani
python -m venv .venv && source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env

python manage.py init-db          # creates tables + units + categories
python manage.py seed-demo        # optional: Farm A from the UI mock-ups
python manage.py run              # http://127.0.0.1:5000
```

Demo logins (password `ani12345`): `juan@example.com` (owner) · `pedro@example.com` (farmer) ·
`maria@example.com` (adviser, read-only) · `admin@example.com` (administrator).
Seed data reproduces the blueprint's example: rice ₱15,000 − ₱7,000 = **₱8,000 (53.33%)**.

For a real start, skip `seed-demo` and run `python manage.py create-admin you@school.edu`. The system starts empty;
users register ("Request an account"), the administrator approves them, and they create their farm on first login.

## Publishing

See **DEPLOY.md** (PythonAnywhere free tier, or Render). Files included: `Procfile`, `render.yaml`, `run.py` (`gunicorn run:app`).

## Interactive features (v4)

- **Quick actions**: press **Ctrl+K** (or **/**, or the ⌘ button in the top bar) to jump to any page, add an activity, harvest,
  expense, sale or crop cycle, switch theme, open Annie or sign out. Arrow keys + Enter. Code: `frontend/js/palette.js`.
- **Clickable dashboard cards**: Total harvest, revenue, expenses and net profit open their detail pages.
- **Landing page**: the "Everything connected" card is a clickable walkthrough of Crop → Activity → Expense → Harvest → Sale →
  Profit (it auto-advances until you click). "Try the numbers" is a live profit calculator (nothing is saved). Cards tilt
  slightly under the pointer.

## Look & feel (v3)

- **Welcome animation**: when ANI opens you see a short "Welcome to ANI" intro (logo, glowing ring, letters dropping in, then
  the curtains open). It plays once per browser session, can be skipped with the Skip button / any key, and is off for people
  who set "reduce motion". Code: `frontend/js/intro.js`.
- **Logo**: `frontend/img/logo.png` (also used for the favicon and home-screen icon).
- **Dark / light mode**: the sun/moon switch is in the top bar, the landing page and the sign-in page. Switching reveals the new
  theme as a circle growing from the button. The choice is remembered in the browser (`localStorage`, key `ani.theme`); dark is
  the default. Colours live in the `[data-theme]` tokens at the top of `frontend/css/app.css`, chart colours in `frontend/js/theme.js`.
- **Annie the mascot** (new art, split into layers in `frontend/img/annie-*.png`) appears only where she is useful: the landing page, the floating "Ask Annie" button, the chat panel and the
  Annie page. She is no longer in the sidebar, dashboard or sign-in pages. She dances in place, waves her hand, kicks her foot and sways; she hops when clicked, "thinks" while she
  answers, and her eyes blink and look around. Expressions: calm, happy, wink, love, excited, surprised, thinking, sad and sleepy;
  her face follows the chat. Mascot component: `ANI.fx.mascot()` in `frontend/js/fx.js`; face in `frontend/js/face.js`;
  `img/annie.png` is the full original artwork (not used by the app).
- **Animations**: loading bar on page changes, staggered page entrance, number count-up and trend lines on KPI cards, animated
  charts, scroll reveal, pointer-following card glow, button ripples, animated aurora background. Everything switches off for
  people who set "reduce motion" in their operating system.

## What is built (mapped to the blueprint)

- **§2 Roles & permissions** – farmer, owner, adviser (read-only), cooperative (read-only), administrator.
  Farm-level access (`user_farms`) is enforced **in the backend**; another farm's records return 404.
  Administrators manage accounts and get *no* access to farm records or Annie. Every write is audited.
- **§3/5 Modules** – Dashboard, Farm Profile (+ who has access), Crop Management (cycles, timeline, history),
  Activity Records, Harvest Records, Financial Management, Analytics & Reports, Annie, Accounts, Settings.
- **§4 Flow rules** – an activity cost creates **one linked expense** (never two); sold ≤ harvested (unit-converted,
  after loss/own use); area over farm size needs confirmation; harvest can't precede planting; negatives rejected;
  edits/removals update every total; deletes are soft (archived).
- **§7 Analytics** – one calculation engine (`backend/services/analytics.py`) used by dashboard, reports **and Annie**.
  Cycles still growing show **In progress**, not a loss; failed cycles show their real result; ratios are N/A when
  their denominator is zero; expenses with no crop count in farm totals but not in a crop's profit (and the UI says so).
- **§8 Annie** – floating chat button on every page, full Annie page with history, "Explain this" on KPI cards/charts,
  draft records with **Confirm / Cancel**, data checks ("Any records I forgot?"), how-to help, general info clearly labelled,
  refusal of disease diagnosis / forecasts / chemical dosage. See "Annie's safety model" below.
- **§10 Security** – hashed passwords, login lockout + rate limits, session timeout, CSRF token on all writes,
  ORM (no string SQL), CSP/nosniff headers, all user text rendered as plain text (never HTML), CSV formula-injection guard.
- **§13 Acceptance checklist** – covered by `tests/` (38 tests) and a headless-browser walkthrough.

## Annie's safety model

Annie (`backend/annie/`) can only call a **fixed list of approved functions** (`tools.py`). They are bound to the signed-in
user's farm *after* the normal permission check; the model cannot pick a farm/user or write SQL (unknown tools and extra
arguments are ignored). Read tools only read; `draft_*` tools only create a **pending draft**; nothing is saved until the user
presses Confirm, and permissions are re-checked at that moment. There is no delete/update tool. Numbers always come from the
calculation engine, never from the model's arithmetic. Text typed by the user and text inside records is treated as untrusted data.

- **No API key** → *basic mode*: rule-based answers, runs entirely on your server, nothing leaves it.
- **With `ANTHROPIC_API_KEY`** in `.env` → AI mode (`ANNIE_MODEL`, default `claude-sonnet-5-5`). Only tool results needed for
  an answer are sent; passwords/personal details never are. If the AI service fails, Annie falls back to basic mode and says so.
  *Confirm with your school/organisation that sending farm figures to an external AI service is acceptable (blueprint §10.2).*

## Use MySQL instead of SQLite

```bash
# 1) create the schema (generated from the models; includes units + categories)
mysql -u root -p < schema.sql
# 2) point ANI at it in .env
DATABASE_URL=mysql+pymysql://ani_user:password@localhost:3306/ani?charset=utf8mb4
```
`docker compose up -d` starts a MySQL 8 container that loads `schema.sql` automatically (credentials in `docker-compose.yml`).
Regenerate `schema.sql` after model changes with `python manage.py export-schema`.

## Deploy

```bash
ANI_ENV=production SECRET_KEY=<long random> COOKIE_SECURE=1 gunicorn -w 3 -b 0.0.0.0:8000 run:app
```
Put it behind HTTPS (nginx/Caddy). In production the app refuses to start with a weak `SECRET_KEY` and refuses `seed-demo`.
Back up the database regularly.

## Tests

```bash
pytest -q          # 38 tests: permissions, calculations, linked expenses, sales rules, Annie safety, exports…
```

## Project layout

```
backend/
  models.py            tables (spec §9)            services/records.py    business rules (all writes)
  common.py            auth, permissions, validation   services/analytics.py  the ONLY place figures are calculated
  routes/              REST API (auth, farms, records, reports, annie, accounts)
  annie/tools.py       Annie's approved functions   annie/engine.py        AI tool-loop + basic mode
frontend/              index.html, css/app.css, js/*.js, vendor/chart.umd.js
manage.py              init-db · seed-demo · create-admin · export-schema · run
schema.sql             MySQL DDL        tests/       pytest suite
```

## Known limitations (be upfront in your project defense)

- **Password reset has no email**: the reset link is written to the server log, or an administrator sets a temporary
  password in Accounts. Plug an SMTP sender into `routes/auth.py → forgot()`.
- **MySQL** is supported by design (DDL generated from the models) but was not run against a live MySQL server while building;
  everything was tested on SQLite. Test your MySQL setup before relying on it.
- **Annie AI mode** was tested with a simulated model (tool loop, tool-misuse attempts, outage fallback), not against the live API.
- Rate limiting is in-memory (fine for one process; use a shared store such as Redis for many workers).
- Schema changes use `create_all`; adopt Alembic migrations once you have real data.
- Not built (blueprint §12.1 says not to promise them): sensors, disease detection, forecasting, market prices, GPS mapping.
  Phase-5 extras only partly covered: cooperative role is read-only per farm (no aggregated view yet); Filipino/Taglish in Annie
  is limited to a few keywords; the PDF report is tables without charts.
- Seed-demo dates are in 2026, so with today's date the demo's Corn/Eggplant cycles show "past expected harvest" reminders.
