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
