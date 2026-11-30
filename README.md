Natural Language → SQL
A lightweight web application that converts plain-English requests into

SQL using the Google Gemini API. Built with Flask and a server-rendered

HTML/CSS interface, it supports multiple SQL dialects and lets users

provide the database schema that the model should use.
Important: This project generates SQL text; it does not connect to

or execute queries against a database. Review generated statements

before running them, especially INSERT, UPDATE, DELETE, and DDL

statements.
Contents
·	Problem & solution
·	Architecture
·	Features
·	Technology stack
·	Installation
·	Docker & Docker Compose
·	Configuration
·	API
·	Project structure
·	Limitations & security notes
Problem & solution
Writing SQL can be a barrier for people who understand the data they

need but are less familiar with SQL syntax, joins, aggregations, or

database-specific dialects. Even experienced users may spend time

translating business questions into queries and adapting syntax between

database platforms.
This project provides a natural-language interface for that translation:
1.	The user describes the desired result in plain English.
2.	The user selects a target SQL dialect and a schema template, or

supplies a custom schema.
3.	The application sends the request, schema, and dialect to Google

Gemini.
4.	The application parses the model response and returns the SQL, a

short explanation, the dialect, and the tables identified by the

model.
The supplied schema gives the model context about available tables,

columns, and relationships. If the schema does not contain enough

information, the model can return an unsuccessful result with an

explanation instead of a query.
Architecture
The application uses a small Flask backend and a browser-based frontend.

There is no separate frontend build pipeline and no application

database.
┌───────────────────────────────────────────────┐
│                  Web browser                  │
│                                               │
│  HTML template + CSS + client-side JavaScript │
│  - Prompt and schema editor                   │
│  - SQL dialect / schema selection             │
│  - Result, copy, download, local history      │
└───────────────────────┬───────────────────────┘
                        │ HTTP
                        ▼
┌───────────────────────────────────────────────┐
│                 Flask app                     │
│                                               │
│  GET /                 Serve the UI           │
│  /api/*                SQL API blueprint      │
│                                               │
│  Request validation → SQL generation service  │
│                     → Gemini service          │
└───────────────────────┬───────────────────────┘
                        │ HTTPS / Gemini API
                        ▼
┌───────────────────────────────────────────────┐
│              Google Gemini API                │
│  Natural-language interpretation and SQL     │
│  generation using schema + dialect context    │
└───────────────────────────────────────────────┘

Request flow
1.	The browser sends prompt, schema, and dialect as JSON to
POST /api/generate-sql.
2.	The Flask route applies an in-memory per-IP rate limit, checks the

content type and JSON body, and calls the request validator.
3.	SQLGenerationService builds the model prompt using the system

instructions and supplied schema.
4.	GeminiService calls the Google Gemini API using the google-genai

SDK. If that SDK is unavailable, it falls back to the Gemini REST

API through Python's standard library.
5.	The service parses the model's JSON response, removes accidental

Markdown fences, and checks that a successful response contains

non-empty SQL.
6.	Flask returns a JSON response to the browser. Query history is

stored in the browser's localStorage, not on the server.
Features
·	Natural-language-to-SQL: Convert a plain-English data request

into a SQL statement.
·	Multiple SQL dialects: The UI offers PostgreSQL, MySQL, SQLite,

BigQuery, Snowflake, and SQL Server. The backend configuration also

allows Oracle.
·	Schema context: Start with built-in schema templates

(e-commerce, SaaS analytics, and healthcare/clinics) or edit/provide

a custom schema.
·	Query types: The prompt instructs the model to support DQL

(SELECT, CTEs, joins, aggregations, subqueries, and window

functions), DML (INSERT, UPDATE, DELETE, MERGE/upsert), and

DDL (CREATE, ALTER, DROP, TRUNCATE, indexes).
·	Explanation and table metadata: Return a model-generated

explanation, target dialect, and tables_used alongside the SQL.
·	Query history: Keep previous generated queries in browser
localStorage; history remains local to that browser.
·	Copy and download: Copy generated SQL or download it as a .sql

file.
·	Input validation: Validate required prompt, prompt/schema

length, JSON content type, and supported dialect.
·	Basic rate limiting: Limit generation requests per client IP

using an in-memory, per-process limiter.
·	Health endpoint: Expose a lightweight health-check route.
Technology stack
The repository does not pin exact dependency versions. The versions

below are the minimums or declarations present in requirements.txt;

the actual installed versions depend on the environment in which

dependencies are installed.

Technology                        Version declared Purpose

Python                        3.10+ (stated in the Backend runtime

existing project README)
Flask                                    >=3.0.0 HTTP server, routing,

templates, and JSON

API
google-genai                             >=1.0.0 Google Gemini Python

SDK
python-dotenv                            >=1.0.0 Load environment

variables from .env
pytest                                   >=8.0.0 Test framework
pytest-mock                             >=3.12.0 Mocking support for

tests
gunicorn                                  Unpinned WSGI server

dependency, suitable

for production-style

serving
HTML5 / CSS3 /                      Browser-native Frontend UI and

JavaScript                                         interactions; no

Node.js build step
Why this stack?
·	Flask keeps the backend small and provides routing, JSON

responses, and template rendering without a large framework.
·	Google Gemini performs the natural-language interpretation and

SQL generation.
·	HTML, CSS, and browser JavaScript keep the UI lightweight and

avoid a separate frontend toolchain.
·	python-dotenv makes local configuration convenient while keeping

secrets out of source code.
·	Gunicorn is included as a WSGI server option for deployment.
Installation
Prerequisites
·	Python 3.10 or newer.
·	A Google Gemini API key from Google AI

Studio.
·	Git (optional, for cloning the repository).
1. Clone the repository
git clone <your-repository-url>
cd SQL-query-generator

If you downloaded the source ZIP instead, extract it and open a terminal

in the project directory (the directory containing run.py and

requirements.txt).
2. Create and activate a virtual environment
macOS / Linux
python3 -m venv .venv
source .venv/bin/activate

Windows PowerShell
py -m venv .venv
.venv\Scripts\Activate.ps1

3. Install dependencies
python -m pip install --upgrade pip
pip install -r requirements.txt

4. Configure the environment
Create a .env file in the project root:
GEMINI_API_KEY=your_gemini_api_key
GEMINI_MODEL=gemini-2.5-flash
SECRET_KEY=replace-with-a-long-random-secret
FLASK_ENV=development
MAX_PROMPT_LENGTH=1000
MAX_SCHEMA_LENGTH=10000
RATE_LIMIT_PER_MINUTE=30

See Configuration for details. Do not commit .env or

expose your Gemini API key in frontend code.
5. Start the application
python run.py

Open http://localhost:3000 if your Flask environment is configured to

use port 3000. The checked-in run.py calls Flask's default app.run()

settings and does not explicitly set a port, so without a

deployment/server configuration the default Flask port is 5000. In

that case open http://localhost:5000.
To choose a port explicitly during local development, you can run:
flask --app run:app run --host 0.0.0.0 --port 3000 --debug

Docker & Docker Compose
The supplied repository does not currently include a Dockerfile or

compose.yaml. To run it in Docker, add the following files to the

project root.
1. Create Dockerfile
FROM python:3.12-slim

WORKDIR /app

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

COPY requirements.txt .
RUN pip install --no-cache-dir --upgrade pip \
    && pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000

CMD ["gunicorn", "--bind", "0.0.0.0:8000", "--workers", "2", "run:app"]

2. Create compose.yaml
services:
  web:
    build: .
    container_name: natural-language-to-sql
    ports:
      - "8000:8000"
    env_file:
      - .env
    restart: unless-stopped

3. Create .env
Use the environment variables listed in the Configuration section. At

minimum, set GEMINI_API_KEY.
4. Build and start
docker compose up --build

Open http://localhost:8000.
Stop the service:
docker compose down

View logs:
docker compose logs -f web

The container does not need a database volume: this application does not

persist server-side application data. Browser query history remains in

the user's browser storage.
Configuration
All settings are read from environment variables by the root

config.py. python-dotenv loads values from a local .env file when

present.

Variable                  Default                                 Description

GEMINI_API_KEY          Empty                                   Required API key used

by the backend to call

Gemini.
GEMINI_MODEL            gemini-2.5-flash                      Gemini model name.
SECRET_KEY              dev-secret-key-change-in-production   Flask secret key; set a

strong random value for

deployment.
FLASK_ENV               development                           Selects the

configuration mapping

(development,

testing, or

production).
MAX_PROMPT_LENGTH       1000                                  Maximum accepted prompt

length in characters.
MAX_SCHEMA_LENGTH       10000                                 Maximum accepted schema

length in characters.
RATE_LIMIT_PER_MINUTE   30                                    Configured per-minute

request limit.
DEFAULT_DIALECT         postgresql                            Backend default SQL

dialect (currently

configured in Python,

not read from an

environment variable).
The request body is also limited to 2 MB in the Flask configuration. The

backend's configured allowed dialects are PostgreSQL, MySQL, SQLite,

BigQuery, Snowflake, SQL Server, and Oracle. The browser selector

currently displays the first six.
API
All API routes are prefixed with /api.
GET /api/health
Health check.
Example response
{
  "status": "healthy",
  "service": "text-to-sql"
}

GET /api/schema/default
Returns the default schema and backend-supported dialects.
POST /api/generate-sql
Generate SQL from a natural-language prompt.
Request
{
  "prompt": "Show the top 5 customers by total order amount",
  "schema": "Table: customers\\nColumns: id INTEGER, name VARCHAR\\nTable: orders\\nColumns: id INTEGER, customer_id INTEGER, total_amount DECIMAL",
  "dialect": "postgresql"
}

prompt is required. schema and dialect are optional; when omitted,

the backend uses its configured default schema and PostgreSQL dialect.
Successful response shape
{
  "success": true,
  "sql": "SELECT ...",
  "explanation": "This query ...",
  "dialect": "postgresql",
  "tables_used": ["customers", "orders"],
  "error": null
}

A model or validation failure returns success: false or an HTTP error

with an error code and explanatory message. Exact SQL and

explanations depend on the prompt, schema, and Gemini model response.
Quick test with curl
curl -X POST http://localhost:5000/api/generate-sql \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "List the 10 most recent orders",
    "dialect": "postgresql"
  }'

Change the host port if you are running the app on a different port or

through Docker.
Project structure
.
├── app/
│   ├── __init__.py                 # Flask application factory and UI route
│   ├── config.py                   # Re-exports root configuration
│   ├── extensions.py               # In-memory rate limiter
│   ├── prompts/
│   │   └── text_to_sql_prompt.py   # Gemini system instructions and prompt builder
│   ├── routes/
│   │   └── sql_routes.py           # Health, schema, and SQL generation endpoints
│   ├── services/
│   │   ├── gemini_service.py       # Gemini SDK / REST API integration
│   │   └── sql_generation_service.py # Model response parsing and validation
│   └── validators/
│       └── request_validator.py   # Request validation
├── static/
│   └── css/
│       └── style.css               # Frontend styles
├── templates/
│   └── index.html                  # Web interface and client-side JavaScript
├── config.py                       # Environment and application configuration
├── requirements.txt                # Python dependencies
└── run.py                          # Application entry point

Limitations & security notes
·	Generated SQL is not executed. The app returns SQL text only. It

does not open a database connection or verify the query against a

live database.
·	Review before execution. The prompt supports data-changing and

schema-changing SQL. Always inspect generated statements and run

them with appropriate permissions and safeguards.
·	Schema quality matters. The model can only infer table and

column relationships from the schema text supplied to it.
·	Model output is probabilistic. Generated SQL may be

syntactically or semantically incorrect. Validate it against your

target database.
·	Keep credentials server-side. Never put GEMINI_API_KEY in

HTML, JavaScript, screenshots, or committed files.
·	Use a production secret. Replace the development SECRET_KEY

and run with debug mode disabled in deployment.
·	Rate limiting is process-local. The built-in limiter stores

timestamps in memory; it resets on restart and is not shared across

multiple Gunicorn workers or instances. Use a shared rate-limiting

store for a multi-worker production deployment.
·	No authentication is implemented. Do not expose an unrestricted

instance publicly without adding access control and operational

safeguards.
Contributing
Issues and pull requests are welcome. Before submitting a change, verify

the app starts, test the affected API behavior, and avoid committing

secrets or local environment files.
License
No license file was included in the supplied project. Add a LICENSE

file before presenting the repository as open source.
