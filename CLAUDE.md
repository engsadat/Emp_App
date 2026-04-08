# CLAUDE.md

## Project Overview

An Employee Management App built with Python Flask and Supabase PostgreSQL. Manages employee records, roles, departments, and related HR data. Uses Supabase's REST API via httpx (not the Supabase Python SDK). Frontend is server-rendered with Jinja2 templates.

## Tech Stack

- **Backend:** Python Flask
- **Database:** Supabase PostgreSQL
- **HTTP Client:** httpx (calls Supabase REST API directly)
- **Config:** python-dotenv (`.env` file with `SUPABASE_URL` and `SUPABASE_KEY`)
- **Frontend:** Jinja2 templates + static CSS

## Build & Run Commands

```bash
pip install -r requirements.txt
python app.py                    # runs on http://localhost:5000
```

## Multi-Model Workflow

This project uses a handoff workflow documented in `PLAN.md`: Claude plans, Antigravity designs UI, GLM codes, Claude reviews. Refer to `PLAN.md` for detailed specs including page layouts, design tokens, and code specs.
