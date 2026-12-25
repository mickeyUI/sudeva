# SUDEVA

**Scholarship & University Data Extraction and Verification Agent**

![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-API-009688?logo=fastapi&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-CDP-2EAD33?logo=playwright&logoColor=white)
![Browserbase](https://img.shields.io/badge/Browserbase-Cloud%20Browser-111827)
![Supabase](https://img.shields.io/badge/Supabase-Persistence-3ECF8E?logo=supabase&logoColor=white)

SUDEVA is an asynchronous FastAPI service that uses remote cloud browsers (Browserbase + Playwright) and LLM tool-calling agents (Groq & Gemini) to autonomously navigate official university and scholarship websites, extract structured admissions and financial-aid data, and verify existing records against live pages.

---

## Table of Contents

- [Features](#features)
- [Architecture](#architecture)
- [Extraction & Verification Pipeline](#extraction--verification-pipeline)
- [Job Lifecycle & SSE Streaming](#job-lifecycle--sse-streaming)
- [Quick Start](#quick-start)
  - [Prerequisites](#prerequisites)
  - [Local Installation](#local-installation)
  - [Environment Variables](#environment-variables)
  - [Supabase Schema](#supabase-schema)
  - [Running the Server](#running-the-server)
  - [Docker](#docker)
- [API Reference](#api-reference)
  - [Endpoints](#endpoints)
  - [Usage Examples](#usage-examples)
  - [Sample Output](#sample-output)
- [Extraction Hubs & Domains](#extraction-hubs--domains)
- [Common App Fallback](#common-app-fallback)
- [Testing](#testing)
- [Project Structure](#project-structure)
- [Operational Notes](#operational-notes)

---

## Features

- **Dual-Mode Agent (`extract` & `verify`)** — Extract structured records from scratch or verify existing fields against live institutional sources.
- **Auto Entity Classification** — Automatically detects whether a target URL represents a `university` or a `scholarship` when `entity_type="auto"`.
- **Multi-Tab Hub Crawling** — Fans out across domain-focused hub workers in parallel browser tabs (admissions, financial aid, institutional profile for universities; overview, funding, application for scholarships).
- **Interactive Content Expansion** — Detects and clicks collapsed accordions, tabs, and ARIA controls to reveal hidden requirements and deadlines before extraction.
- **Gap Resolver & Common App Fallback** — Attempts to fill missing university fields via targeted follow-up searches and an optional authenticated Common App profile fallback.
- **Thread-Safe API Key Rotation** — Round-robin rotation and automatic failover across pools of `BROWSERBASE_API_KEY*` and `GROQ_API_KEY*` environment variables, with cooldown protection.
- **Real-Time Progress Streaming** — Server-Sent Events (`/get_results`) stream live stage updates, field counts, keepalives, and terminal results.
- **Structured Observability** — Per-job stage timings, token usage, and sanitized trace events persisted to Supabase (`/job_trace`) without storing raw prompts or scraped page contents.

---

## Architecture

```mermaid
flowchart LR
    Client["Client / Frontend"] -->|HTTP / SSE| API["FastAPI Service (main.py)"]
    API -->|Submit Jobs| Pool["ThreadPoolExecutor (max_workers=3)"]
    API <-->|Job State & Events| DB["Supabase (research_jobs & research_job_events)"]

    Pool --> Agent["Research Agent (playwright_tools.py)"]
    Agent -->|CDP Connection| BB["Browserbase Cloud Chromium"]
    BB --> Playwright["Async Multi-Tab Playwright"]

    Agent -->|Tool Calling & Extraction| Groq["Groq Key Pool"]
    Agent -->|Fallback / Analysis| Gemini["Gemini API"]
    Agent -->|Gap Lookup| Search["DuckDuckGo Search (ddgs)"]
    Agent -->|Fallback Extraction| CommonApp["Common App Fallback"]
    Agent -->|Persist Results & Traces| DB
```

---

## Extraction & Verification Pipeline

```mermaid
flowchart TD
    Start["Job Started (extract / verify)"] --> Init["Create Browserbase Session via CDP"]
    Init --> Classify{"entity_type == 'auto'?"}
    Classify -->|Yes| Detect["Classify Page (university / scholarship)"]
    Classify -->|No| UseGiven["Use Requested entity_type"]
    Detect --> Hubs
    UseGiven --> Hubs

    Hubs["Dispatch Parallel Hub Workers (Async Tabs)"]
    Hubs --> Expand["Detect & Click Accordions / Tabs"]
    Expand --> Clean["DOM Boilerplate Removal & Text Cleanup"]
    Clean --> LLM["LLM Extraction / Verification Tool Calls"]
    LLM --> Save["Merge Notes & Update Progress in Supabase"]

    Save --> Missing{"Missing Fields?"}
    Missing -->|No| Finish["Complete Job & Persist Result + Trace"]
    Missing -->|Yes| Gap["Gap Resolver (Targeted Search & Re-check)"]
    Gap --> CA{"University & Still Missing?"}
    CA -->|Yes & Session Available| Fallback["Common App Fallback Extraction"]
    CA -->|No| Finish
    Fallback --> Finish
```

---

## Job Lifecycle & SSE Streaming

```mermaid
sequenceDiagram
    participant C as Client
    participant A as FastAPI (main.py)
    participant D as Supabase (db.py)
    participant W as Worker Thread

    C->>A: POST /research or /verify
    A->>D: Insert job (status: queued)
    A->>W: Submit start_researching()
    A-->>C: 202 Accepted { job_id, status: "queued" }

    C->>A: GET /get_results?job_id=...
    activate A
    loop Poll every 0.4s (15s keepalive)
        W->>D: Update progress_json
        A->>D: Read job state
        A-->>C: event: progress
    end

    alt Completed
        W->>D: Save result_json, stage_timings, trace events
        A-->>C: event: completed
    else Failed
        W->>D: Save error & trace events
        A-->>C: event: failed
    else Cancelled
        C->>A: POST /cancel?job_id=...
        A->>W: Set cancel_event & cancel Future
        A->>D: Update status: cancelled
        A-->>C: event: cancelled
    end
    deactivate A
```

---

## Quick Start

### Prerequisites

- **Python 3.13+** (matches the container runtime in `Dockerfile`)
- **Browserbase** account and API key (remote Chromium; SUDEVA never launches a local browser)
- **Supabase** project (used for job state, results, and trace events)
- **Groq** API key and **Gemini** API key

### Local Installation

```bash
git clone <repository-url>
cd sudeva

python -m venv .venv
# Linux / macOS
source .venv/bin/activate
# Windows (PowerShell)
.venv\Scripts\Activate.ps1

pip install -r requirements.txt
```

### Environment Variables

Create a `.env` file in the repository root. SUDEVA automatically discovers additional keys sharing the `BROWSERBASE_API_KEY*` or `GROQ_API_KEY*` prefixes for round-robin rotation and failover.

| Variable | Required | Description |
| --- | :---: | --- |
| `SUPABASE_URL` | Yes | Supabase project URL. |
| `SUPABASE_SECRET_KEY` | Yes | Supabase secret / service-role key (also checks `SUPABASE_SERVICE_ROLE_KEY`). Falls back to `SUPABASE_PUBLISHABLE_KEY` with a warning, though RLS will block writes on private tables. |
| `BROWSERBASE_API_KEY` | Yes | Primary Browserbase API key. Add `BROWSERBASE_API_KEY_2`, etc. to form a key pool. |
| `GROQ_API_KEY` | Yes | Primary Groq API key. Additional keys prefixed with `GROQ_API_KEY` (e.g., `GROQ_API_KEY2`, `GROQ_API_KEY_*`) are automatically pooled. |
| `GEMINI_API_KEY` | Yes | Google Gemini API key used by the agent and Common App fallback. |
| `WEB_RESEARCH_LOG_LEVEL` | No | Console log level: `DEBUG`, `INFO` (default), `WARNING`, `ERROR`, or `CRITICAL`. |
| `PORT` | No | Server port when running via Docker (defaults to `8000`). |

Example `.env`:

```env
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_SECRET_KEY=your-secret-or-service-role-key

BROWSERBASE_API_KEY=bb_live_...
# Optional additional keys for rotation/failover:
# BROWSERBASE_API_KEY_2=bb_live_...

GROQ_API_KEY=gsk_...
# Optional additional keys for rotation/failover:
# GROQ_API_KEY2=gsk_...

GEMINI_API_KEY=AIza...
WEB_RESEARCH_LOG_LEVEL=INFO
```

### Supabase Schema

Create the following two tables in your Supabase Postgres database before starting the server:

```sql
CREATE TABLE IF NOT EXISTS research_jobs (
    job_id TEXT PRIMARY KEY,
    target_url TEXT,
    college_name TEXT,
    mode TEXT NOT NULL DEFAULT 'extract',
    entity_type TEXT NOT NULL DEFAULT 'auto',
    status TEXT NOT NULL,
    progress_json JSONB,
    result_json JSONB,
    error TEXT,
    execution_duration_seconds DOUBLE PRECISION,
    total_tokens INTEGER,
    stage_timings_json JSONB,
    created_at TIMESTAMPTZ NOT NULL,
    updated_at TIMESTAMPTZ NOT NULL
);

CREATE TABLE IF NOT EXISTS research_job_events (
    job_id TEXT NOT NULL REFERENCES research_jobs(job_id) ON DELETE CASCADE,
    event_index INTEGER NOT NULL,
    event_type TEXT NOT NULL,
    recorded_at TIMESTAMPTZ NOT NULL,
    event_json JSONB NOT NULL,
    PRIMARY KEY (job_id, event_index)
);
```

### Running the Server

```bash
uvicorn main:app --host 0.0.0.0 --port 8000 --workers 1
```

> Use `--workers 1` so in-memory job cancellation tracking (`ACTIVE_JOBS`) stays consistent with the `ThreadPoolExecutor`.

### Docker

The included `Dockerfile` uses `python:3.13-slim` and installs `libatomic1` (required by Playwright's bundled Node.js driver for CDP connections to Browserbase).

```bash
docker build -t sudeva .
docker run --rm -p 8000:8000 --env-file .env sudeva
```

---

## API Reference

### Endpoints

| Method | Path | Description |
| --- | --- | --- |
| `POST` | `/research` | Queue an asynchronous extraction job (`202 Accepted`). |
| `POST` | `/verify` | Queue an asynchronous verification job against `existing_data` (`202 Accepted`). |
| `GET` | `/get_results?job_id=<id>` | Stream live job progress and final result via Server-Sent Events (SSE). |
| `POST` | `/cancel?job_id=<id>` | Request cancellation of a queued or running job. |
| `GET` | `/previous_results` | Fetch a completed result by optional `job_id`, or the latest completed job if omitted. |
| `GET` | `/job_trace?job_id=<id>` | Return sanitized model and tool trace events (no raw prompts or page contents). |
| `GET` | `/live` | Lightweight liveness probe (`{"status": "alive"}`). |
| `GET` | `/health` | Readiness probe (`200 ok` once Supabase is initialized, `503 initializing` otherwise). |

### Usage Examples

**Start an extraction job:**

```bash
curl -X POST http://localhost:8000/research \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://www.harvard.edu/",
    "college_name": "Harvard University",
    "fresh": false,
    "entity_type": "university"
  }'
```

**Start a verification job:**

```bash
curl -X POST http://localhost:8000/verify \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://www.harvard.edu/",
    "college_name": "Harvard University",
    "entity_type": "university",
    "fields_to_verify": ["application_fee", "need_blind", "sat_required"],
    "existing_data": {
      "application_fee": "$85",
      "need_blind": true,
      "sat_required": false
    }
  }'
```

**Stream live progress via SSE:**

```bash
curl -N "http://localhost:8000/get_results?job_id=<job_id>"
```

**Inspect job trace events:**

```bash
curl "http://localhost:8000/job_trace?job_id=<job_id>"
```

**Cancel a running job:**

```bash
curl -X POST "http://localhost:8000/cancel?job_id=<job_id>"
```

### Sample Output

Excerpt from a completed university extraction result (`scholarship_result.json`):

```json
{
  "organization": "Harvard University",
  "eligible_countries": [
    "all over the world (international applicants are welcome)"
  ],
  "education_levels": [
    "undergraduate (first-year / transfer)"
  ],
  "deadline": [
    { "deadline_type": "EA", "date": "2025-11-01" },
    { "deadline_type": "RD", "date": "2026-01-01" },
    { "deadline_type": "TR", "date": "2026-03-01" }
  ],
  "application_fee": "$95 fee (or request a fee waiver)",
  "accepted_application_platform": ["Common App"],
  "need_blind": true,
  "sat_required": true,
  "accepted_english_proficiency_tests": ["TOEFL", "IELTS", "Duolingo"]
}
```

---

## Extraction Hubs & Domains

Each entity type is split into parallel hub workers to keep crawling focused and minimize context bloat:

| Entity Type | Hub ID | Focus |
| --- | --- | --- |
| `university` | `university_admissions_hub` | Deadlines (ED/EA/RD), testing (SAT/ACT, TOEFL/IELTS/Duolingo), GPA, required documents, essays, fees, recommendations, platforms. |
| `university` | `university_financial_aid_hub` | Need-blind vs. need-aware policy, tuition waiver thresholds, funding types, demonstrated need coverage. |
| `university` | `university_institutional_hub` | Official name, country, campus locations, institution type, education levels, majors/fields, accolades, eligible countries. |
| `scholarship` | `scholarship_overview_hub` | Scholarship name, description, sponsor details, study levels/modes, eligibility criteria, GPA/age limits, host universities. |
| `scholarship` | `scholarship_funding_hub` | Award amount, coverage scope, stipends, and financial benefits. |
| `scholarship` | `scholarship_application_hub` | Application process, required documents, deadlines, and program duration. |

---

## Common App Fallback

For universities with missing admissions or requirement fields after the primary website crawl, `commonapp_fallback.py` can supplement data using Common App.

- It checks `commonapp_session.json` for a valid JWT session token before attempting authenticated navigation.
- Do **not** commit real session cookies or tokens to a public repository. Keep `commonapp_session.json` strictly local or add it to `.gitignore` if you populate it with real credentials.

---

## Testing

The test suite uses Python's standard `unittest` framework and runs offline unit checks for crawler optimizations, multi-tab execution, live logging, and stage timings:

```bash
python -m unittest discover -s . -p "test_*.py" -v
```

To run an individual test module:

```bash
python -m unittest test_multitab_crawler.py -v
```

---

## Project Structure

```text
sudeva/
├── main.py                        # FastAPI app, routes, ThreadPoolExecutor, SSE streaming
├── playwright_tools.py            # Core async multi-tab crawling, extraction, and verification agent
├── helper_functions.py            # Schemas, hub definitions, Groq key pool, session & tracing helpers
├── browserbase_utils.py           # Thread-safe Browserbase key rotation, failover & CDP connection
├── db.py                          # Supabase persistence for research_jobs & research_job_events
├── commonapp_fallback.py          # Common App fallback extractor for missing university fields
├── search_tool.py                 # DuckDuckGo search integration & page scanning helpers
├── app_logging.py                 # Structured console logging and URL sanitization
├── Dockerfile                     # Production container definition (python:3.13-slim + libatomic1)
├── requirements.txt               # Python dependencies
├── scholarship_result.json        # Example extraction output
├── test_crawler_optimizations.py  # Crawler optimization unit tests
├── test_live_logging.py           # Logging & URL sanitization unit tests
├── test_multitab_crawler.py       # Multi-tab hub worker unit tests
└── test_stage_timings.py          # Stage timing & tracing unit tests
```

---

## Operational Notes

- **Browserbase Cooldown:** If every configured Browserbase API key fails to create/connect to a session, `browserbase_manager` enters a temporary cooldown (`300s` default) and `/research` and `/verify` return `503 Service Unavailable`.
- **Stale Job Recovery:** On startup, `mark_stale_jobs_failed()` automatically marks any leftover `queued` or `running` jobs from a previous crash/restart as `failed`.
- **CORS:** Allowed origins are configured in `main.py` via `CORSMiddleware`. Update `allow_origins` before deploying behind your own frontend domain.
- **URL Sanitization:** `safe_url_for_log()` strips credentials, query strings, and fragments before writing URLs to application logs or trace events.
