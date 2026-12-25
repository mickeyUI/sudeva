# SUDEVA

**Scholarship & University Data Extraction and Verification Agent**

![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-API-009688?logo=fastapi&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-Multi--Tab-2EAD33?logo=playwright&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-WAL-003B57?logo=sqlite&logoColor=white)

SUDEVA is an asynchronous FastAPI service that uses a local Playwright browser with a single-browser, multi-tab coordinator architecture and LLM tool-calling agents (Groq & Gemini) to autonomously navigate official university and scholarship websites, extract structured admissions and financial-aid data, and verify existing records against live pages.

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
  - [Running the Server](#running-the-server)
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
- **Single-Browser Multi-Tab Hub Crawling** — Fans out across domain-focused hub subagents in parallel tabs sharing one Playwright browser context via blackboard coordination.
- **Interactive Content Expansion** — Detects and clicks collapsed accordions, tabs, and ARIA controls to reveal hidden requirements and deadlines before extraction.
- **Gap Resolver & Common App Fallback** — Attempts to fill missing university fields via targeted follow-up searches and an optional authenticated Common App profile fallback.
- **Thread-Safe Groq Key Rotation** — Round-robin rotation and automatic failover across pools of `GROQ_API_KEY*` environment variables.
- **Real-Time Progress Streaming** — Server-Sent Events (`/get_results`) stream live stage updates, field counts, keepalives, and terminal results.
- **Local SQLite Persistence & Tracing** — Stores job state, results, stage timings, token usage, and sanitized trace events (`/job_trace`) in SQLite (`WAL` mode) without requiring an external database.

---

## Architecture

```mermaid
flowchart LR
    Client["Client / Frontend"] -->|HTTP / SSE| API["FastAPI Service (main.py)"]
    API -->|Submit Jobs| Pool["ThreadPoolExecutor (max_workers=3)"]
    API <-->|Job State & Events| DB["SQLite (research_jobs.db, WAL)"]

    Pool --> Coord["Coordinator Agent (playwright_tools.py)"]
    Coord -->|Shared Context| PW["Local Playwright (Multi-Tab Async)"]
    PW --> Sub1["Hub Worker Tabs"]

    Coord -->|Tool Calling & Extraction| Groq["Groq Key Pool"]
    Coord -->|Fallback / Analysis| Gemini["Gemini API"]
    Coord -->|Gap Lookup| Search["DuckDuckGo Search (ddgs)"]
    Coord -->|Fallback Extraction| CommonApp["Common App Fallback"]
    Coord -->|Persist Results & Traces| DB
```

---

## Extraction & Verification Pipeline

```mermaid
flowchart TD
    Start["Job Started (extract / verify)"] --> Init["Launch Local Playwright Browser"]
    Init --> Classify{"entity_type == 'auto'?"}
    Classify -->|Yes| Detect["Classify Page (university / scholarship)"]
    Classify -->|No| UseGiven["Use Requested entity_type"]
    Detect --> Hubs
    UseGiven --> Hubs

    Hubs["Dispatch Parallel Hub Subagents (Async Tabs)"]
    Hubs --> Expand["Detect & Click Accordions / Tabs"]
    Expand --> Clean["DOM Boilerplate Removal & Text Cleanup"]
    Clean --> LLM["LLM Extraction / Verification Tool Calls"]
    LLM --> Save["Merge Notes & Update Progress in SQLite"]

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
    participant D as SQLite (db.py)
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

- **Python 3.11+**
- **Playwright Chromium** browser binaries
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
playwright install chromium
```

### Environment Variables

Create a `.env` file in the repository root. SUDEVA automatically discovers additional keys sharing the `GROQ_API_KEY*` prefix for round-robin rotation and failover.

| Variable | Required | Description |
| --- | :---: | --- |
| `GROQ_API_KEY` | Yes | Primary Groq API key. Additional keys prefixed with `GROQ_API_KEY` (e.g., `GROQ_API_KEY2`, `GROQ_API_KEY_*`) are automatically pooled. |
| `GEMINI_API_KEY` | Yes | Google Gemini API key used by the agent and Common App fallback. |
| `WEB_RESEARCH_LOG_LEVEL` | No | Console log level: `DEBUG`, `INFO` (default), `WARNING`, `ERROR`, or `CRITICAL`. |

Example `.env`:

```env
GROQ_API_KEY=gsk_...
# Optional additional keys for rotation/failover:
# GROQ_API_KEY2=gsk_...

GEMINI_API_KEY=AIza...
WEB_RESEARCH_LOG_LEVEL=INFO
```

### Running the Server

SQLite tables (`research_jobs` and `research_job_events`) are created and migrated automatically on startup.

```bash
uvicorn main:app --host 0.0.0.0 --port 8000 --workers 1
```

> Use `--workers 1` so in-memory job cancellation tracking (`ACTIVE_JOBS`) stays consistent with the `ThreadPoolExecutor`.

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

Each entity type is split into parallel hub subagents to keep crawling focused and minimize context bloat:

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
- Do **not** commit real session cookies or tokens to a public repository. Keep `commonapp_session.json` strictly local and listed in `.gitignore`.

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
├── db.py                          # SQLite persistence (WAL) for research_jobs & research_job_events
├── commonapp_fallback.py          # Common App fallback extractor for missing university fields
├── search_tool.py                 # DuckDuckGo search integration & page scanning helpers
├── app_logging.py                 # Structured console logging and URL sanitization
├── requirements.txt               # Python dependencies
├── scholarship_result.json        # Example extraction output
├── test_crawler_optimizations.py  # Crawler optimization unit tests
├── test_live_logging.py           # Logging & URL sanitization unit tests
├── test_multitab_crawler.py       # Multi-tab hub worker unit tests
└── test_stage_timings.py          # Stage timing & tracing unit tests
```

---

## Operational Notes

- **Stale Job Recovery:** On startup, `mark_stale_jobs_failed()` automatically marks any leftover `queued` or `running` jobs from a previous crash/restart as `failed`.
- **SQLite Concurrency:** Connections use `PRAGMA journal_mode=WAL` with a busy timeout and module-level write lock for safe concurrent worker/API access.
- **CORS:** `allow_origins=["*"]` is enabled in `main.py` for local development. Restrict origins before deploying publicly.
- **URL Sanitization:** `safe_url_for_log()` strips credentials, query strings, and fragments before writing URLs to application logs or trace events.
