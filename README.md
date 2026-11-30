# Natural Language → SQL

A lightweight, full-stack **Text-to-SQL** web application powered by **Python Flask** and the **Google Gemini API**. It translates plain-English requests into dialect-accurate, formatted SQL queries (DQL, DML, and DDL) using user-defined database schemas—with a zero-dependency HTML5/CSS3/Vanilla JS frontend.

---

## 1. Problem & Solution

### The Problem
Writing accurate SQL queries requires familiarity with SQL syntax, dialect-specific functions (e.g., PostgreSQL vs. BigQuery vs. T-SQL), table relationships, and exact column names. For non-technical stakeholders (product managers, analysts, support teams) and even developers working with unfamiliar schemas, translating business questions into valid queries is slow and error-prone. Existing enterprise BI tools or heavy SPA frameworks often introduce complex build pipelines, database connection risks, or steep setup overhead.

### The Solution
**Natural Language → SQL** provides a fast, self-hostable, schema-aware query synthesis engine:
- Users describe what they want in plain English, select a target SQL dialect, and supply (or customize) a schema definition—**no live database connection required**.
- The backend enforces strict input validation, constructs a structured system prompt, and calls the Google Gemini API (`temperature=0.1`, JSON-structured output) to return clean SQL, used tables, and a human-readable explanation.
- A zero-build frontend renders syntax-highlighted SQL, allows 1-click copying or `.sql` export, and saves query history locally in the browser.

---

## 2. Architecture

The application follows a layered **Flask Application Factory** architecture with clear separation between routing, validation, prompt engineering, AI provider communication, and the presentation layer.

### System Design

```text
+-------------------------------------------------------------------+
|                        Browser Client (UI)                        |
|  templates/index.html + static/css/style.css + Vanilla JS         |
|  - Schema Templates & Live Editor    - SQL Syntax Highlighter     |
|  - LocalStorage History (max 20)     - Copy / .sql Export         |
+---------------------------------+---------------------------------+
                                  | HTTPS / JSON (POST /api/generate-sql)
                                  v
+-------------------------------------------------------------------+
|                     Flask Web Application (run.py)                |
|  app/__init__.py (create_app, Global Error Handlers 400-500)      |
+---------------------------------+---------------------------------+
                                  |
                                  v
+-------------------------------------------------------------------+
|                  API Blueprint (app/routes/sql_routes.py)         |
|  - GET  /                   -> Render index.html                  |
|  - GET  /api/health         -> Service health status              |
|  - GET  /api/schema/default -> Default schema & allowed dialects  |
|  - POST /api/generate-sql   -> Main Text-to-SQL endpoint          |
+-------+-------------------------+-------------------------+-------+
        |                         |                         |
        v                         v                         v
+---------------+       +-------------------+     +-----------------+
| Rate Limiter  |       | Request Validator |     | Prompt Builder  |
| app/          |       | app/validators/   |     | app/prompts/    |
| extensions.py |       | request_          |     | text_to_sql_    |
| (In-memory IP |       | validator.py      |     | prompt.py       |
| sliding 60s)  |       | (Lengths/Dialect) |     | (Rules + Schema)|
+---------------+       +-------------------+     +--------+--------+
                                                           |
                                                           v
                        +-------------------------------------------+
                        | SQL Orchestrator                          |
                        | app/services/sql_generation_service.py    |
                        | - Builds prompt, strips markdown fences,  |
                        |   validates JSON/SQL & normalizes output  |
                        +---------------------+---------------------+
                                              |
                                              v
                        +-------------------------------------------+
                        | Gemini AI Client                          |
                        | app/services/gemini_service.py            |
                        | 1. Primary: google-genai SDK              |
                        | 2. Fallback: urllib REST call (v1beta)    |
                        +---------------------+---------------------+
                                              |
                                              v
                        +-------------------------------------------+
                        |         Google Gemini API (Cloud)         |
                        +-------------------------------------------+
```

### Component Breakdown
1. **Entry & Config (`run.py`, `config.py`)**: Loads `.env` variables via `python-dotenv` and selects `DevelopmentConfig`, `TestingConfig`, or `ProductionConfig` based on `FLASK_ENV`.
2. **App Factory (`app/__init__.py`)**: Initializes Flask, registers the `sql_bp` blueprint under `/api`, serves the UI at `/`, and defines standardized JSON error handlers (`400`, `404`, `405`, `413`, `429`, `500`).
3. **API Layer (`app/routes/sql_routes.py`)**: Enforces IP-based rate limiting (`SimpleRateLimiter`), checks `application/json` content types, delegates validation, and maps service exceptions (`GeminiAuthError`, `GeminiRateLimitError`, `GeminiServiceError`) to HTTP status codes.
4. **Validation (`app/validators/request_validator.py`)**: Validates `prompt` (required, non-empty, `<= 1000` chars), `schema` (optional fallback to `DEFAULT_SCHEMA`, `<= 10000` chars), and `dialect` (must belong to `ALLOWED_DIALECTS`).
5. **Orchestration & Prompting (`app/services/sql_generation_service.py`, `app/prompts/text_to_sql_prompt.py`)**: Combines `SYSTEM_INSTRUCTION` (DQL/DML/DDL rules and JSON output contract) with the user prompt, calls `GeminiService`, strips any accidental markdown fences, and falls back gracefully if raw SQL is returned instead of JSON.
6. **AI Provider Client (`app/services/gemini_service.py`)**: Uses the official `google-genai` SDK with `response_mime_type="application/json"`. If the SDK is unavailable (`ImportError`), it automatically falls back to a direct HTTP request via Python's standard `urllib.request`.

---

## 3. Features

- **Full SQL Statement Coverage**:
  - **DQL**: `SELECT`, `WITH` (CTEs), subqueries, window functions, aggregations, and multi-table `JOIN`s.
  - **DML**: `INSERT`, `UPDATE`, `DELETE`, `MERGE`, `UPSERT`.
  - **DDL**: `CREATE TABLE`, `ALTER TABLE`, `DROP TABLE`, `TRUNCATE`, `CREATE INDEX`.
- **Multi-Dialect Support**: Generates syntax-valid queries for **PostgreSQL**, **MySQL**, **SQLite**, **Google BigQuery**, **Snowflake**, and **Microsoft SQL Server (T-SQL)** (plus `oracle` supported at the API/config validation layer).
- **Built-in & Custom Schema Templates**:
  - Preloaded templates for **E-Commerce**, **SaaS Analytics**, and **Healthcare & Clinics**.
  - Collapsible live schema editor with line counter for pasting or editing custom schemas.
  - Contextual example prompt chips that dynamically update per template.
- **Query Breakdown & Syntax Highlighting**:
  - Client-side zero-dependency SQL syntax highlighter (keywords, functions, strings, numbers).
  - Displays detected dialect badge, referenced tables badge, and plain-English logic explanation.
- **Productivity & Export**:
  - Keyboard shortcut (`Ctrl + Enter` / `Cmd + Enter`) to run queries.
  - 1-click **Copy SQL** and **Download `.sql`** file export.
  - Browser `localStorage` **Query History** modal (stores up to the last 20 queries with instant reload and clear-all support).
- **Security & Guardrails**:
  - Payload size cap (`2MB`), prompt/schema length caps, JSON validation, and per-IP sliding-window rate limiting (`30 req/min` default).
  - Schema-conflict detection (`INSUFFICIENT_SCHEMA` error response when requested columns/tables cannot be resolved).

---

## 4. Technologies

| Technology | Version | Role | Why It Was Chosen |
| :--- | :--- | :--- | :--- |
| **Python** | `3.10+` | Core backend runtime | Clean syntax, strong ecosystem for web APIs and AI SDKs, native type hinting. |
| **Flask** | `>= 3.0.0` | Web framework & REST API | Lightweight micro-framework ideal for serving both templates and clean JSON endpoints without ORM bloat. |
| **google-genai** | `>= 1.0.0` | Official Gemini SDK | Provides structured `GenerateContentConfig` support (`response_mime_type="application/json"` and `system_instruction`) with clean error handling. |
| **python-dotenv** | `>= 1.0.0` | Environment management | Loads `.env` secrets (`GEMINI_API_KEY`, `SECRET_KEY`) cleanly across local and containerized setups. |
| **Gunicorn** | Latest | Production WSGI server | Industry-standard multi-worker WSGI HTTP server for running Flask reliably in Docker and production. |
| **pytest & pytest-mock** | `>= 8.0.0` / `>= 3.12.0` | Testing & mocking | Enables fast unit/integration testing of routes, validators, and mocked Gemini API responses. |
| **HTML5 / CSS3 / Vanilla JS** | Native (ES6+) | Frontend UI | Zero Node.js/npm/bundler overhead; fast load times, custom dark theme, glassmorphism UI, and `localStorage` persistence. |

---

## 5. Installation & Docker

### Option A: Local Setup (Python Virtual Environment)

1. **Navigate to the project folder**:
   ```bash
   cd SQL-query-generator-main
   ```

2. **Create and activate a virtual environment**:
   ```bash
   # macOS / Linux
   python3 -m venv venv
   source venv/bin/activate

   # Windows (CMD / PowerShell)
   python -m venv venv
   venv\Scripts\activate
   ```

3. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure environment variables**:
   Create a `.env` file in the project root (copy from `.env.example` if present):
   ```bash
   cp .env.example .env
   ```
   Edit `.env` and add your [Google AI Studio](https://aistudio.google.com/app/apikey) API key:
   ```env
   GEMINI_API_KEY=AIzaSy...your_actual_key_here...
   FLASK_ENV=development
   ```

5. **Run the application**:
   ```bash
   python run.py
   ```
   Open your browser at **`http://127.0.0.1:5000`**.

---

### Option B: Docker & Docker Compose Setup

Because `gunicorn` is included in `requirements.txt` and the WSGI app is exposed as `app` in `run.py`, you can containerize the application cleanly.

1. **Create a `Dockerfile`** in the project root:
   ```dockerfile
   FROM python:3.11-slim

   WORKDIR /app

   ENV PYTHONDONTWRITEBYTECODE=1 \
       PYTHONUNBUFFERED=1

   COPY requirements.txt .
   RUN pip install --no-cache-dir -r requirements.txt

   COPY . .

   EXPOSE 5000

   CMD ["gunicorn", "--bind", "0.0.0.0:5000", "--workers", "2", "--timeout", "60", "run:app"]
   ```

2. **Create a `docker-compose.yml`** in the project root:
   ```yaml
   services:
     text-to-sql:
       build: .
       container_name: nl-to-sql
       ports:
         - "5000:5000"
       env_file:
         - .env
       environment:
         - FLASK_ENV=production
       restart: unless-stopped
       healthcheck:
         test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://localhost:5000/api/health')"]
         interval: 30s
         timeout: 5s
         retries: 3
   ```

3. **Build and start the container**:
   ```bash
   docker compose up --build -d
   ```

4. **Access & verify**:
   - Web UI: `http://localhost:5000`
   - Health check: `http://localhost:5000/api/health`
   - Stop container: `docker compose down`

---

### Environment Variables Reference

| Variable | Required | Default | Description |
| :--- | :---: | :--- | :--- |
| `GEMINI_API_KEY` | **Yes** | `""` | Google Gemini API key used by `GeminiService`. |
| `FLASK_ENV` | No | `development` | Configuration profile: `development`, `testing`, or `production`. |
| `SECRET_KEY` | No | `dev-secret-key-change-in-production` | Flask secret key (override with a secure random string in production). |
| `GEMINI_MODEL` | No | `gemini-2.5-flash` | Gemini model identifier configured in `config.py`. |
| `MAX_PROMPT_LENGTH` | No | `1000` | Maximum allowed character length for natural language prompts. |
| `MAX_SCHEMA_LENGTH` | No | `10000` | Maximum allowed character length for schema definitions. |
| `RATE_LIMIT_PER_MINUTE` | No | `30` | Rate limit configuration value in `config.py`. |

---

### API Endpoints Quick Reference

- `GET /` — Serves the web interface (`templates/index.html`).
- `GET /api/health` — Returns `{"status": "healthy", "service": "text-to-sql"}`.
- `GET /api/schema/default` — Returns the default E-Commerce schema, `default_dialect`, and `allowed_dialects`.
- `POST /api/generate-sql` — Accepts JSON `{ "prompt": "...", "schema": "...", "dialect": "postgresql" }` and returns:
  ```json
  {
    "success": true,
    "sql": "SELECT ...",
    "explanation": "This query...",
    "dialect": "postgresql",
    "tables_used": ["customers", "orders"],
    "error": null
  }
  ```
