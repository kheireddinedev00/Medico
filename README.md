# Medico — Respiratory Clinical Decision Support Assistant

An AI assistant that helps a **physician** reason through a respiratory consultation, and
helps a **nurse** decide who in the waiting room is seen first.

It suggests a differential diagnosis, ICD-10 codes, investigations and treatment, explains
its reasoning, and cites the reference material it was given. It does **not** diagnose. The
physician decides, and the record stores what the assistant suggested and what the
physician chose, separately and permanently.

> **Not a medical device.** Decision support for qualified clinicians. Not validated for
> clinical use and not a substitute for professional judgement. All test patients are
> fictional and contain no real patient data.

**New to the project?** Read [`Claude outputs/Medico_How_It_Was_Built.pdf`](Claude%20outputs/Medico_How_It_Was_Built.pdf) —
80 pages explaining how the whole thing was built from scratch, including web development
from zero. This README is the practical companion: what it does, how to run it, how to
change it.

---

## Contents

- [What it does](#what-it-does)
- [How it is built](#how-it-is-built)
- [The three safety properties](#the-three-safety-properties)
- [Running it](#running-it) — start here to get it working
- [How a consultation flows](#how-a-consultation-flows)
- [SOAP notes](#soap-notes)
- [Patient triage](#patient-triage)
- [The HTTP engine](#the-http-engine)
- [Project layout](#project-layout)
- [Adding your own material](#adding-your-own-material)
- [Configuration](#configuration)
- [Testing](#testing)
- [Troubleshooting](#troubleshooting)
- [Known limits](#known-limits)

---

## What it does

Four kinds of account, each with a deliberately different reach.

| Role | Can do | Deliberately cannot |
|---|---|---|
| **Nurse** | Register patients, take their history, run the waiting room, record vitals (which triages the patient), assign a patient to a doctor, override a triage priority with a stated reason | Run a consultation, analyse a report, see clinic statistics |
| **Doctor** | Everything clinical: consultations, the assistant, diagnoses, codes, investigations, prescriptions, SOAP notes, report analysis, priority overrides | Add people to the queue (one list, one owner), change the reference library, create accounts |
| **Administrator** | Staff accounts, the reference library, delete a patient, clinic statistics, plus everything a nurse can do | — |
| **Patient** | Read their own chart and their own reports | See anything else at all |

Roles are enforced on the route definitions in [`api/routes/api.php`](api/routes/api.php),
not inside the controllers, so the whole permission model can be read in one file.

### The main features

- **Differential diagnosis** — ranked, with reasoning tied to specific findings, and
  citations pointing at real guideline pages.
- **ICD-10 coding** — suggestions validated against a curated 300-code list.
- **Investigations** — suggested tests, each with a rationale.
- **Treatment** — suggestions screened in code against the patient's recorded allergies.
- **Report reading** — lab results photographed or uploaded as PDF are transcribed by a
  vision model, then analysed as a separate, explicit act.
- **SOAP notes** — any visit, at any stage, with no model involved.
- **Triage** — NEWS2 plus a red-flag layer orders the waiting room.
- **Statistics** — how the clinic is actually running, for the administrator.
- **Audit log** — who did what, to what, before and after.

---

## How it is built

Three programs that talk to each other over HTTP.

```
    BROWSER
       |  fetch(), JSON, Bearer token
       v
    [ REACT + VITE ]  port 5173    the interface: screens and state
       |  HTTP, JSON
       v
    [ LARAVEL API ]   port 8000    accounts, roles, the record, files,
       |                           the audit log, MySQL
       |  HTTP, JSON, X-Service-Key
       v
    [ PYTHON ENGINE ] port 8001    ALL clinical logic, ALL AI
       v
    OpenRouter (the language model)  +  Chroma (the reference corpus)
```

Why three and not one:

- **The AI ecosystem is Python.** Embeddings, Chroma, LangChain, PyTorch, PDF handling —
  none of it has a serious PHP equivalent.
- **Clinical logic must exist exactly once.** Every clinical rule lives in the engine. The
  Laravel side asks and stores the answer. It will often seem easier to check
  `status === 'COMPLETED'` in PHP — and the moment two languages both decide what a valid
  transition is, they eventually disagree, and the disagreement is found by a doctor rather
  than by a test.
- **The failure modes differ.** An AI assessment takes ~20 seconds and can be rate-limited.
  A patient list takes 2ms. Separate processes mean the slow, flaky thing cannot make the
  fast, reliable thing slow and flaky. If the engine is down, the nurse's save still
  succeeds and the row stays unscored — triage is an enrichment of the queue, and it does
  not get to break it.

No service holds another's address in its code. The interface finds the API through
`VITE_API_URL`, the API finds the engine through `ENGINE_URL`. Moving either is an edit to
an env file.

---

## The three safety properties

These are enforced by **code** and covered by **tests** — not requested in a prompt.
The distinction is the whole project: a prompt is a strong suggestion to a system that is
fluent whether or not it is correct, and only code is a guarantee.

**1. The assistant cannot write to the record.**
`chatbot.consultation.assess()` takes no repository — there is no object in scope capable
of persistence. Every write happens in [`clinical/session.py`](clinical/session.py), in
response to a method the physician's interface called.

**2. A drug the patient is allergic to is never offered.**
Everything the model suggests is screened in
[`clinical/medications.py`](clinical/medications.py) against recorded allergies, current
medications and chronic conditions. Allergy-class matches are **withheld** — removed from
the list entirely and shown separately with the reason — rather than flagged. A warning
beside a contraindicated drug is still a recommendation of it.

**3. Nothing is claimed with false precision.**
A likelihood expressed as a percentage is rejected outright; a percentage implies a
calibration the model does not have. A citation pointing at a source that was not actually
retrieved is dropped before the physician sees it, because a fabricated citation is worse
than no citation — it looks like evidence.

The triage agent has [its own three](#the-triage-agents-three-safety-properties), in the
same style.

---

## Running it

Three processes, each with its own environment file. **Copy all three `.env.example` files
before starting anything.**

| Service | Folder | Its env | Needs to be told |
|---|---|---|---|
| engine — Python, FastAPI, port 8001 | project root | `.env` | model keys, data paths |
| API — Laravel, port 8000 | `api/` | `api/.env` | the database, and `ENGINE_URL` |
| interface — React, Vite, port 5173 | `web/` | `web/.env` | `VITE_API_URL` |

Both have working defaults for the local setup below, so a missing `.env` does not stop you
— but the engine will not start without an `OPENROUTER_API_KEY`.

### Prerequisites

- Python 3.11+
- PHP 8.2+ and Composer
- Node 18+
- MySQL — XAMPP provides both this and Apache
- An [OpenRouter](https://openrouter.ai) API key (free tier is enough; see
  [Configuration](#configuration) for the zero-cost setup)

### Step 1 — the engine

```bash
python -m venv venv
venv/Scripts/pip install -r requirements.txt
cp .env.example .env
```

Then open `.env` and set `OPENROUTER_API_KEY`.

`cryptography` is a hard requirement, not an optional extra — the GINA PDF is encrypted and
`rag.ingest` fails without it.

### Step 2 — build the reference corpus

```bash
python -m rag.ingest --dry-run    # what would be ingested, without touching the store
python -m rag.ingest              # build it
```

Two of the five source PDFs (GOLD and GINA) are copyrighted and are **not** in the
repository. Their entries in `data/references/sources.json` carry a `url` so a fresh clone
knows what to download. The WHO publications are committed.

### Step 3 — the database

The Laravel API and the interface need MySQL. The engine does not — it stores nothing
between requests; the chart arrives with each call and leaves with the response.

Start MySQL (XAMPP's control panel, or `C:\xampp\mysql\bin\mysqld.exe`), then create the
databases once:

```sql
CREATE DATABASE respiratory_cdss CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE DATABASE respiratory_cdss_test CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'cdss'@'127.0.0.1' IDENTIFIED BY 'your-password';
GRANT ALL PRIVILEGES ON respiratory_cdss.* TO 'cdss'@'127.0.0.1';
GRANT ALL PRIVILEGES ON respiratory_cdss_test.* TO 'cdss'@'127.0.0.1';
```

The second database is for the test suite, so a test run never touches the clinic's data.

### Step 4 — the API

```bash
cd api
cp .env.example .env        # then set DB_PASSWORD
composer install
php artisan key:generate
php artisan migrate --seed
php artisan config:cache
```

That last command is **not optional here** — see [the next section](#step-5--serve-the-api-through-apache-not-artisan-serve).

### Step 5 — serve the API through Apache, not `artisan serve`

`php artisan serve` handles **one request at a time**. An AI assessment takes about twenty
seconds, and while it runs every other call queues behind it — the waiting-room count, the
engine badge, the page the doctor tried to open. The application appears frozen for work it
is not doing.

XAMPP's Apache serves them in parallel. Measured here, 160 requests eight at a time:
**6.98s through `artisan serve`, 1.93s through Apache.**

`PHP_CLI_SERVER_WORKERS` does not help — it is fork-based and POSIX-only, so on Windows it
does nothing at all.

The virtual host lives in `C:\xampp\apache\conf\extra\httpd-vhosts.conf`:

```apache
Listen 8000

<VirtualHost *:8000>
    DocumentRoot "C:/Users/HP/Desktop/medical-ai-assistant/api/public"
    <Directory "C:/Users/HP/Desktop/medical-ai-assistant/api/public">
        AllowOverride All
        Require local
        Options -Indexes +FollowSymLinks
    </Directory>
</VirtualHost>
```

Port 8000 on purpose: it is what the interface already proxies to, so nothing else changes.
`DocumentRoot` points at `api/public`, **not** at `api/` — only the public folder should
ever be web-reachable, which is why uploaded patient documents live in
`api/storage/app/private/`.

Start it with `C:\xampp\apache\bin\httpd.exe` or XAMPP's control panel, and **do not run
`php artisan serve` at the same time** — they want the same port and they are alternatives.

#### Why the config must be cached

Apache on Windows runs PHP as threads inside one process, on a thread-safe build. Laravel
parses `.env` on every request, and racing that parse across threads makes a request lose
its environment and fall back to framework defaults — it then looks for a database called
`laravel` and returns a 500. It is rare and it is real: **one request in eighty** before
caching, none in a hundred and sixty after. Caching the config parses `.env` once, at build
time, and takes the race out of the request path.

The cost is that `api/.env` is no longer read at runtime. **After editing it, run
`php artisan config:cache` again** or the change will not take effect.

The test suite is insulated from the cache by `APP_CONFIG_CACHE` in `phpunit.xml`, so
`php artisan test` still reads its own settings and still uses the test database — without
that guard a test run would have rebuilt the clinic's database instead of the test one.

### Step 6 — turn OPcache on

Not optional if you want the interface to feel quick. Without it PHP recompiles the whole
framework on every request: `/api/patients` measured **200ms with it off and 65ms with it
on**, for a query the database answers in 1.2ms.

It ships with PHP and is simply commented out. In `php.ini` — `php --ini` says which one —
uncomment and set:

```ini
zend_extension=opcache
opcache.enable=1
opcache.enable_cli=1
opcache.memory_consumption=192
opcache.validate_timestamps=1
opcache.revalidate_freq=0
```

`enable_cli` is for artisan commands and the test suite; Apache uses `opcache.enable`. Keep
`validate_timestamps` on with `revalidate_freq=0`: PHP then checks whether a file changed on
each request and recompiles only when it has, which is what stops you debugging code you
already edited.

Restart Apache afterwards — a running server keeps the settings it booted with.

### Step 7 — the interface

```bash
cd web && npm install && npm run dev
```

### Starting it, day to day

```bash
# 1. the engine
venv/Scripts/python -m uvicorn service.app:app --reload --port 8001

# 2. the API — start XAMPP's Apache
C:\xampp\apache\bin\httpd.exe

# 3. the interface
cd web && npm run dev
```

Open the interface at **http://localhost:5173**. Vite binds to IPv6 here, so
`http://127.0.0.1:5173` does not answer at all — that applies to the interface only; the API
and the engine both listen on `127.0.0.1`.

The engine's interactive API documentation is at http://127.0.0.1:8001/docs.

---

## How a consultation flows

```
INITIAL_ASSESSMENT   findings entered, differential suggested, physician picks a diagnosis
        ↓
ICD10_SELECTION      codes suggested, physician picks one (optional)
        ├─ Option A ─→ TEST_SELECTION → WAITING_FOR_TESTS
        │                                      ↓  results uploaded and analysed
        │                                 RESULTS_REVIEW  ← re-assessed with the results
        │                                      ↓
        └─ Option B ──────────────────→ TREATMENT_SELECTION
                                               ↓
                                        FOLLOW_UP / COMPLETED
```

Transitions are enforced in
[`clinical/consultation_state.py`](clinical/consultation_state.py). A visit cannot reach a
closed state without a diagnosis having been chosen, and cannot reach results review
without tests having been ordered. An illegal move returns **409** with a message written
for a clinician — the interface shows it verbatim.

Two transitions exist for reasons worth knowing. `TEST_SELECTION → TREATMENT_SELECTION`
gives a doctor who opened the investigation list and then decided against ordering anything
a way out; without it, the only exit is to claim tests were ordered when none were. And
`RESULTS_REVIEW → TEST_SELECTION` exists because results that raise a new question lead to
more tests, and a machine that could not express that would force a second visit for one
encounter.

### Nothing is saved until a diagnosis is chosen

Consultation responses carry a **`persisted`** flag, and it is not a loading state. `false`
means the physician has not committed to a diagnosis and the visit is not in the record — a
doctor who closes the tab now leaves nothing behind. The interface shows that honestly
rather than pretending the consultation is saved.

That rule lives in the engine, which answers `persist: true|false` on every transition. The
backend honours it and forms no opinion of its own, because restating a clinical rule in a
second language is how the two drift apart.

---

## SOAP notes

Any visit can be written up as a SOAP note, at any stage, at any time — from the
consultation screen, or over the API:

```
GET /api/consultations/{visit}/soap
```

The engine builds it at `POST /soap` ([`soap/note.py`](soap/note.py)), Laravel stores the
edited version, and `GET /api/consultations/{visit}/soap/saved` returns what was saved.

Three things are true of every note:

- **No model is involved.** The note is the record rearranged under four headings. Every
  line traces to a stored field, so there is nothing in it to fact-check.
- **The assistant stays labelled.** Assessment holds the physician's working diagnosis. What
  the assistant proposed appears below it under its own heading, never merged in.
- **Nothing is stored.** Notes are rebuilt from the chart on request, so a note cannot go
  stale against the record. A note for a past visit shows only what was known on that day —
  a diagnosis reached later does not appear in its background.

Generating a note is read-only and never touches the record.

---

## Patient triage

A separate agent, in [`triage/`](triage/). It decides who in the waiting room is seen first.
It shares the record models and the model plumbing with the assistant and nothing else —
delete the directory and the consultation flow is untouched.

It runs when a nurse records vitals. Recording vitals **is** what triages: one action for
the nurse, because a screen with a separate "score them now" button is a screen where half
the queue ends up unscored.

### How it decides

```
request → validation → NEWS2 → red flags → RULE FLOOR → AI → decision
                                                ↑              │
                                                └── may raise, never lower

FINAL = max(rule_floor, ai_adjustment)
```

Four deterministic outcomes set the floor — the NEWS2 band, a single parameter scoring 3,
any red flag that fired, and the floor for incomplete or out-of-scope data — and the model's
one lever raises a patient **to URGENT and no further**, computed in one function in
[`triage/decision.py`](triage/decision.py).

That ceiling is a design decision worth knowing about. An earlier version escalated by one
level, which put a model-detected probable acute coronary syndrome at STANDARD — too weak to
be worth having. The model can now always get someone looked at promptly; it can never, on
its own, declare a CRITICAL. That claim belongs to the rules and the clinician. It is
configurable in `data/triage_rules.json`.

### The triage agent's three safety properties

1. **The model cannot lower a priority.** Not by policy — arithmetically. Every combination
   goes through `highest()`, which only ever returns the more urgent of its arguments, and
   `RawInterpretation` has no priority field for a model to fill in. A model that returns
   one at all fails schema validation and its whole contribution is discarded.
2. **The agent works without the model.** Every failure — no key, timeout, 429, malformed
   JSON — returns a result with `interpretation.available` false and the rules outcome
   intact. Nothing in `triage/interpret.py` raises. In the last full evaluation run the
   free-tier model was reachable for 23 of 32 cases; the other 9 were triaged correctly
   anyway. `TRIAGE_RULES_ONLY=1` makes rules-only a supported mode, not a broken one.
3. **Nothing is invented.** A missing observation is reported, not imputed. It scores
   *nothing* rather than zero, because zero is the score for a value that was measured and
   found normal. A patient whose observations are incomplete cannot be ranked LOW.

### Where the numbers come from

`data/triage_rules.json` holds every clinical threshold. The engine contains none — it looks
values up and adds them together. That is what lets a clinician review the thresholds
without reading Python. The file is refused at load if its bands overlap, leave a gap, or
name a priority that does not exist, and there is **no degraded mode**: a broken rule set
stops the agent rather than letting it sort patients on defaults nobody reviewed.

The scale is NEWS2 (Royal College of Physicians, 2017), which is validated for acutely ill
adults. Patients it is not validated for — anyone under 16, and anyone recorded as pregnant
— are not scored on it. They are returned `OUT_OF_SCOPE` and escalated to a clinician, which
is deliberate over-triage and the honest cost of admitting the scale does not apply.

NEWS2 Scale 2 is **opt-in and never inferred**. Guessing it from a COPD diagnosis would be
the most dangerous inference in the codebase: a COPD patient without a prescribed target
range who desaturates to 89% scores 0 on Scale 2 and 3 on Scale 1, and the second is
correct. The caller has to say so explicitly.

**The thresholds are transcribed and not yet verified.** `verification_status` in the rule
file says so, `GET /triage/rules` reports it, and a test asserts the admission is still
there. Check them cell-by-cell against the RCP chart before the defence.

### Evaluation

```bash
venv/Scripts/python -m evaluation.run_eval --rules-only --repeat 3
venv/Scripts/python -m evaluation.verify_news2     # against an independent implementation
```

`data/triage_cases/cases.json` currently holds **36** labelled synthetic cases — no real
patient data. The headline metric is **critical sensitivity**, not accuracy: in triage the
two kinds of error are not comparable, and a single accuracy figure averages away the
asymmetry that makes the problem hard. The harness exits non-zero if any CRITICAL case is
missed, so it can gate a commit.

The last recorded run reported 32/32 agreement rules-only and 31/32 with the model, from
when the set held 32 cases — **re-run the harness for a current figure, and note that the
number means less than it looks.** The cases and the rules were written by the same authors,
so it measures internal consistency, not clinical validity. Real accuracy needs cases
labelled by someone who has not seen the rule set.

### Sorting a queue with it

Every result carries `priority_rank`: `CRITICAL` 3, `URGENT` 2, `STANDARD` 1, `LOW` 0.

```sql
ORDER BY priority_rank DESC, arrived_at ASC
```

That is the whole ordering policy, and shipping the integer is what keeps it in the engine
rather than in the backend's language. It is derived from `priority` on every validation, so
a stored row whose rank no longer matches its priority is corrected on read instead of
sorting wrongly for the rest of the day.

Three things a backend has to get right, none of which the engine can enforce for it:

- **An unscored patient is not a low-priority patient.** A row with no observations has no
  rank. Sort those last and label them "not scored" — ranking someone LOW because nobody
  measured them is the failure most likely to hurt a real person.
- **Nothing runs on a timer.** Triage runs once per patient per set of observations, and the
  ordering is a sort over stored ranks. A new arrival does not re-score anyone else, because
  nobody else's observations changed.
- **Deterioration is not detected.** A score is a function of the observations; re-running it
  on unchanged observations returns the same answer. What the agent offers instead is
  staleness — `retriage_interval_minutes` per priority in the rule file — which is a prompt
  for a human to go and measure someone, not a substitute for it.

### Where it lives in this project

| Piece | Where |
|---|---|
| The engine call, and the only thing that makes it | `api/app/Engine/TriageRunner.php` |
| Scoring on save, re-triage, the override | `api/app/Http/Controllers/WaitingRoomController.php` |
| Priority badge, the reasoning behind it, the override form | `web/src/pages/WaitingRoomPage.jsx` |
| Integration tests | `api/tests/Feature/TriageTest.php` |

The vitals form asks for the chief complaint and for consciousness and supplemental oxygen
alongside the numbers — the first because half the priority comes from it, the other two
because they are NEWS2 parameters and without them the scale can only ever score five of
seven.

The queue screen can be sorted **by priority** (the default) or **by arrival**, because "who
is next" and "where is Mrs Haddad" are different questions and a list that only answers the
first gets worked around. The switch changes the order and nothing else — priorities are
still computed, still stored, and still shown on every row. The preference is per browser,
not per clinic: one person looking for a patient must not reorder everyone else's screen.
While arrival order is on and someone urgent is waiting, the list says so and offers the way
back.

The clinician's override is stored **beside** the agent's answer and never over it, with a
reason the API requires. `suggested_priority` keeps what the agent said, `nurse_priority`
what the clinician chose, and both travel to the screen — the same shape as the assistant's
differential sitting beside the physician's working diagnosis, and for the same reason.
Set `ENGINE_TRIAGE_RULES_ONLY=true` to run the queue without the model.

---

## The HTTP engine

The same clinical code behind a REST API, for a web backend to call:

```bash
venv/Scripts/python -m uvicorn service.app:app --reload --port 8001
```

Interactive documentation at http://127.0.0.1:8001/docs.

Two properties define it, and they are the mirror image of each other:

- **It stores nothing.** There is no database behind the service process. Each request
  carries the chart — profile, visit, history, reports — and each response carries what the
  engine produced. The caller owns the record and does all the writing.
- **It decides nothing that the engine does not already decide.** Every route delegates to a
  function that already existed. The backend does not evaluate transitions, screen drugs or
  validate codes; it asks and stores the answer. Clinical logic implemented twice, in two
  languages, is clinical logic that will eventually disagree with itself.

`GET /reference/workflow` serves the state machine and `GET /reference/triage-rules` serves
the priority ladder and red-flag list, so a front end can grey out what the engine would
refuse — and explain a priority — without keeping its own copy of the rules to drift
against. `GET /health` reports the rule set version and whether its thresholds have been
verified.

Set `SERVICE_API_KEY` in `.env` and send it as `X-Service-Key`. The service answers clinical
questions about named patients: **bind it to localhost, and do not expose the port.**

---

## Project layout

```
chatbot/          talking to the model — prompt, one assessment call.
                  llm.py is shared plumbing: both AI modules call run_structured
clinical/         clinical reasoning — differential, ICD-10, investigations,
                  medications + safety screen, consultation state machine, session
triage/           the triage agent — validation, NEWS2, red flags, AI interpretation,
                  decision, waiting room. Its own module, its own rule file
patient/          the record — profile, visit, report, and the context builder
rag/              the reference library — curation, chunking, embedding, retrieval
report_reader/    reports — extraction (transcription only) and analysis (separate)
soap/             SOAP notes — a rendering of the record, no reasoning, standalone
storage/          the repository protocols, and a SQLite implementation of them.
                  Nothing in the running system uses the SQLite side any more —
                  the backend persists. It is kept as the test suite's store
service/          the engine over HTTP — stateless, stores nothing, adds no logic
evaluation/       the triage evaluation harness — synthetic cases only
api/              the Laravel backend (see below)
web/              the React interface
data/             the corpus, the ICD-10 list, the triage rules, the vector store
tests/            520 pytest tests
```

Inside the backend:

```
api/
├── routes/api.php          EVERY endpoint. Start reading here.
├── app/Http/Controllers/   one class per area
├── app/Http/Middleware/    EnsureRole — the role check
├── app/Models/             one class per table
├── app/Engine/             the boundary with Python:
│                             EngineClient   the ONLY caller of the engine
│                             ChartBuilder   assembles the chart per request
│                             VisitWriter    writes an engine result to MySQL
│                             DraftVisits    consultations not yet in the record
│                             TriageRunner   the only caller of triage
│                             Engine*Exception  failures → right HTTP codes
├── database/migrations/    the schema, as versioned scripts
├── database/seed/          the fixture data: patients.json, icd10_respiratory.json
├── storage/app/private/    uploaded reports and reference PDFs — NOT web-reachable
└── tests/Feature/          tests that call real endpoints
```

### Two boundaries are load-bearing

**`storage/repository.py` is a seam.** The clinical layer depends only on those protocols,
so replacing SQLite with a web backend meant writing one adapter and changing nothing else —
`service/repositories.py` is that adapter, and it is 82 lines. Both implementations still
exist, which is the demonstration: the same clinical code runs against a database and
against a dictionary filled from an HTTP request.

**Extraction and analysis are separate.** `report_reader/extractor.py` transcribes and
interprets nothing, so the stored JSON stays a faithful record of what was printed.
`report_reader/analyzer.py` interprets, only when the physician asks it to. Within the
analyser, deciding a value is out of range is arithmetic done in code — the model only
describes what the flags show, and a printed laboratory flag always beats our own
comparison.

**The two AI modules are separate.** `triage/` imports `chatbot.llm` for the model call and
`clinical.json_reply` for JSON recovery — shared plumbing, not clinical logic — and nothing
else. Nothing in `clinical/` or `chatbot/` imports it, and deleting the directory leaves the
consultation flow working. `soap/` likewise depends on the patient models and nothing
depends on it.

> There were command-line front ends for consultations, report reading, SOAP notes, triage
> and the record store. They are gone: the web application does all of it, and a second
> interface onto the same clinical layer was two things to keep in step for no gain. The
> layer itself is untouched.

---

## Adding your own material

### Reference documents for the assistant

1. Put the PDF in `data/references/`.
2. Add an entry to `data/references/sources.json` with its citation and the page ranges that
   contain clinical guidance. **A file not declared there is ignored** — this is deliberate,
   so the corpus stays curated and every chunk keeps its provenance.
3. `python -m rag.ingest --dry-run` to check what would be kept, then `python -m rag.ingest`
   to rebuild.

Page ranges rather than whole documents, for a concrete reason: the WHO PAL manual is 138
pages of which roughly 24 are clinical — the rest is advocacy, health-system assessment,
training logistics and programme monitoring. Ingesting all of it means the assistant
retrieves a paragraph about district coordinators when it asks about wheeze, and a retrieved
irrelevance is worse than no evidence, because the model will try to use it.

**Check characters-per-page before declaring a source.** The GOLD *pocket guide* was tried
first and rejected — about 50 of its 69 pages are images with no extractable text. Cited
page numbers are PDF pages, not the document's printed page numbers.

**Stop the engine first.** It keeps the reference library open for as long as it runs, so it
holds a lock on the store's files, and rebuilding while it runs fails on Windows.

### ICD-10 codes

`data/icd10_respiratory.json` holds 300 codes: the WHO 2019 export of chapter J (J00–J99),
plus 19 codes from chapters A, C, I, R and U — tuberculosis, COVID-19, lung cancer,
pulmonary embolism, heart failure and the respiratory symptom codes — which a J00–J99 export
does not contain but the assistant regularly needs. **Those 19 were written by hand from
model knowledge and are not traceable to the WHO source named in the file.**

Because the list is populated, the permitted codes are injected into the prompt, anything not
on the list is dropped, and the description shown to the physician comes from this file
rather than from the model. Emptying the `codes` array reverts to checking code *format*
only. `GET /reference/icd10` reports which mode it is in.

To extend it, add entries of the form:

```json
{ "code": "J44.1", "description": "...", "synonyms": ["COPD exacerbation"] }
```

`synonyms` is optional and only helps matching — put words a doctor would type that are not
in the official description. Keep the file grouped by ICD chapter, the way it already is.

**Adding a code takes three steps, and skipping the third is the one that bites.** The
assistant validates against the file; the doctor's search box reads the database, and they
are not the same thing.

1. Add it to `data/icd10_respiratory.json`, then restart the engine so it reloads the list.
2. Copy the file to `api/database/seed/icd10_respiratory.json` — the backend's own copy, so
   seeding needs nothing outside `api/`.
3. Load it into the database:

```bash
cd api && php artisan db:seed --class=Icd10CodeSeeder
```

That seeder does the code list and nothing else. Run it as often as you like: it is an upsert
keyed on the code, so it adds what is new and refreshes what changed. Use it rather than a
full `php artisan db:seed`, which also resets the fixture patients to their file state and
would discard any edits made to those charts through the application.

It never removes codes. One deleted from the file stays in the table, because a past visit
coded with it would otherwise become unreadable.

### Test patients

Edit `api/database/seed/patients.json` and re-run `cd api && php artisan db:seed`. The file
is the master copy; the database is a loaded copy of it.

It lives inside the backend on purpose. Seeding reads nothing outside `api/`, so the backend
can be checked out or deployed on its own and still populate its own database with no other
service running.

---

## Configuration

Three services, three environment files, none of them in the repository:

| File | Example | Configures |
|---|---|---|
| `.env` | `.env.example` | the engine — model keys, data paths, `SERVICE_API_KEY` |
| `api/.env` | `api/.env.example` | the API — database credentials, `ENGINE_URL`, `ENGINE_KEY` |
| `web/.env` | `web/.env.example` | the interface — `VITE_API_URL` |

`ENGINE_KEY` on the Laravel side must match `SERVICE_API_KEY` on the engine's, and an empty
value on both means no check — only safe while the port is bound to localhost.

`VITE_API_URL` defaults to the relative path `/api`, which the dev server proxies to Laravel.
That keeps the browser and the API on one origin, so there is no CORS configuration to
maintain and the token is never sent cross-site. Set it to an absolute URL when the two are
deployed to different hosts — which then needs CORS configured on the Laravel side and the
origin added to `config/sanctum.php`.

### The engine's settings

| Setting | Default | Meaning |
|---|---|---|
| `OPENROUTER_API_KEY` | — | Required |
| `OPENROUTER_MODEL` | `google/gemma-4-31b-it:free` | The reasoning model |
| `VLM_MODEL` | `google/gemma-4-31b-it:free` | The report-reading model |
| `VLM_MAX_TOKENS` | 8192 | Response cap. Unset, the API reserves the model's full ceiling and can 402 on limited credit |
| `PDF_RENDER_DPI` | 200 | Resolution when rendering PDF pages to images |
| `MIN_IMAGE_LONG_EDGE` | 1600 | Images smaller than this are upscaled before being sent |
| `EMBEDDING_MODEL` | `all-MiniLM-L6-v2` | Runs locally on the CPU, no key, no cost |
| `EVIDENCE_CHUNKS` | 6 | Reference excerpts retrieved per assessment |
| `CONTEXT_RECENT_VISITS` | 3 | Past visits summarised into the prompt |
| `CONTEXT_RECENT_REPORTS` | 4 | Past reports summarised into the prompt |
| `SERVICE_API_KEY` | empty | Shared secret the backend sends as `X-Service-Key` |
| `TRIAGE_MODEL` | `OPENROUTER_MODEL` | The triage interpretation model |
| `TRIAGE_LLM_TIMEOUT` | 20 | Seconds before triage gives up on the model and returns the rules result. Short on purpose — expiring it is a normal outcome |
| `TRIAGE_LLM_RETRIES` | 1 | Lower than the assistant's 6 — triage degrades gracefully, so waiting out a 429 costs more than it buys |
| `TRIAGE_RULES_ONLY` | 0 | Set to 1 to run triage with no model at all |

### The zero-cost model setup

Both the assistant and the report reader use `google/gemma-4-31b-it:free` through OpenRouter,
with a personal Google AI Studio key attached under **OpenRouter Settings → Integrations
(BYOK)**. Gemma is multimodal, so one model and one key cover both text reasoning and
report-image extraction — no second provider key is needed.

Why BYOK rather than the plain free tier: OpenRouter's shared free pool rate-limited almost
every request. A personal key routes the calls onto a personal free Google quota, giving free
*and* reliable.

Why Gemma rather than a larger free model: the Google key only covers Google models, and
MedGemma — the eventual target model — is Gemma-based, so prompt tuning transfers. The model
is a config string, so swapping is one line.

Embeddings run locally, so retrieval costs nothing and no guideline text ever leaves the
machine.

---

## Testing

```bash
python -m pytest -q                                   # 520 tests, offline
cd api && php artisan test                            # needs MySQL running
python -m evaluation.run_eval --rules-only            # score triage
python -m evaluation.verify_news2                     # check the NEWS2 tables
```

The Python suite never calls the model or the network — `assess()` takes `retriever` and
`llm` as injectable arguments precisely so a fake can be supplied, which is what makes the
suite deterministic.

The Laravel suite makes real HTTP requests to real routes against the test database, so it
exercises routing, middleware, validation, the controller and MySQL together.

Tests exist for each safety property specifically, not just the happy path — including one
asserting that the "transcribed, not verified" admission in the triage rule file has not
been quietly deleted.

### The full command list

| Command | What it does |
|---|---|
| `python -m rag.ingest --dry-run` | What would be ingested, without touching the store |
| `python -m rag.ingest` | Rebuild the vector store — **stop the engine first** |
| `python -m evaluation.run_eval --rules-only` | Score the triage agent against the labelled cases |
| `python -m evaluation.verify_news2` | Check the NEWS2 tables against an independent implementation |
| `python -m pytest -q` | The Python test suite |
| `cd api && php artisan test` | The Laravel test suite (needs MySQL) |
| `cd api && php artisan migrate` | Apply new migrations |
| `cd api && php artisan db:seed` | Reload the fixture record |
| `cd api && php artisan db:seed --class=Icd10CodeSeeder` | Reload only the code list |
| `cd api && php artisan config:cache` | **Run after every edit to `api/.env`** |
| `cd web && npm run build` | Production build of the interface |
| `cd web && npm run lint` | Lint the interface |

---

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| A change to `api/.env` has no effect | The config is cached. Run `cd api && php artisan config:cache` |
| Occasional 500s mentioning a database called `laravel` | The config is **not** cached and threads are racing the `.env` parse. Cache it |
| `python -m rag.ingest` fails with a file lock | The engine is running and holds the Chroma store open. Stop it, ingest, restart |
| `rag.ingest` fails on a PDF | It may be encrypted — `cryptography` must be installed. Or it may be scanned images with no extractable text |
| Port 8000 already in use | Apache and `php artisan serve` are both running. They are alternatives |
| `http://127.0.0.1:5173` does not answer | Vite binds to IPv6 here. Use `http://localhost:5173` |
| The interface is slow on every page | OPcache is off. See [Step 6](#step-6--turn-opcache-on) |
| The whole app freezes during an assessment | You are on `php artisan serve`, which handles one request at a time. Use Apache |
| The assistant returns a 503 | The engine is unreachable, or the model failed. The record is untouched — this is never rendered as an empty answer |
| A step is refused with a 409 | The state machine forbids that move. The message explains which moves are legal from here |
| The engine will not start | `OPENROUTER_API_KEY` is not set in `.env` |
| Triage returns no priority | The engine was unreachable when the vitals were saved. The save still succeeded; use re-triage |
| A new ICD-10 code does not appear in the doctor's search | You did step 1 but not steps 2–3. See [ICD-10 codes](#icd-10-codes) |

---

## Known limits

- **ICD-10 coding rules are not implemented.** Even with the curated list, choosing J44.0
  over J44.1 is a clinical judgement, not a lookup.
- **19 of the 300 ICD-10 codes are unverified,** written by hand from model knowledge rather
  than taken from the WHO export named in the file.
- **The interaction tables in `clinical/medications.py` are small and hand-written.** They
  cover respiratory primary care. A deployment would replace them with a licensed interaction
  database.
- **The corpus is uneven.** It holds five sources — the GOLD 2026 COPD report, the GINA 2026
  asthma summary, NICE NG250 on pneumonia, the WHO COVID-19 living guideline, and the WHO PAL
  manual — covering COPD, asthma, pneumonia and COVID-19 well. Tuberculosis and lung cancer
  are moderate. **Pharyngitis, sinusitis and allergic rhinitis are close to absent**, so the
  assistant will suggest them from clinical findings with no citation.
- **The triage thresholds are transcribed, not verified.** The NEWS2 tables in
  `data/triage_rules.json` were written from the published scale and have not been checked
  cell-by-cell against the RCP document. The file says so and `GET /triage/rules` reports it.
- **The triage red-flag list is a phrase list.** It catches "chest pain" and misses "my chest
  feels like someone is sitting on it" — which is what the AI layer is for, and why that
  layer can raise a priority. Negation is scoped to a short window before the phrase, so
  "chest pain ruled out last week" still fires. Over-triage, by design.
- **NEWS2 is a deterioration score, not a front-door triage scale.** It is validated for
  acutely ill adults in hospital, and using it to order a waiting room is this project's own
  mapping, stated explicitly in the `escalation` block of the rule file. A full ED triage
  system would use a purpose-built scale (ESI, Manchester, CTAS).
- **Triage evaluation is internal.** The 36 cases and the rules were written by the same
  authors, so the agreement figures measure consistency, not clinical accuracy.
- **Triage covers adults only.** Under-16s and pregnant patients are detected and escalated
  rather than scored, which is safe but crude.
- **Clinical accuracy is unevaluated.** Nobody has assessed whether the differentials are
  good medicine. This is the largest open piece of validation work.
- **The interface has no automated tests.** The API is tested; the screens are tested by hand.
- **Token storage is not production-grade.** The token sits in `localStorage`, readable by any
  JavaScript on the page. A production build would hold it in memory with a refresh cookie.
- **Records cannot be corrected.** Notes are append-only and a completed visit cannot be
  reopened; a mistake means a new visit.
- **The audit trail names a role, not always a person.** Clinical acts are logged, but a
  triage override records a free-text clinician name rather than a fully attributed identity
  everywhere.

---

## Disclaimer

Decision support for qualified clinicians. Not a medical device, not validated for clinical
use, and not a substitute for professional judgement. The test patients are fictional and
contain no real patient data.
