# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Flask 3 web app — "Portal de Ingeniería" / "Centro de Aplicaciones Polyline SAC". Internal portal where users register their own web apps (URL + metadata), open them (which logs access history), mark favorites, and view per-user stats. Admins see/manage everything. UI strings and DB columns are in Spanish.

## Commands

```bash
pip install -r requirements.txt        # install deps
python create_users.py                 # init DB + seed admin (admin@polyline.com / Admin2024*)
python app.py                          # run dev server (Flask default)
gunicorn app:app                       # production entry (matches Procfile, for Render)
python reset_admin.py                  # reset admin password to default
python debug_login.py                  # diagnose login: dump users table + verify password hash
python TMP_check_routes.py             # dump registered URL rules
```

No test suite, linter, or formatter is configured.

## Configuration

`config.py` reads `.env` via `python-dotenv`. If `DATABASE_URL` is set, it's used directly (Render-style, expected `mysql+pymysql://...`); otherwise falls back to SQLite at `instance/portal.db`. See `.env.example` for the expected env vars (`SECRET_KEY`, `DATABASE_URL` or `DB_*`).

## Architecture

Standard Flask blueprint layout. `app.py:create_app()` wires `SQLAlchemy` + `Flask-Login` and registers six blueprints: `auth`, `dashboard`, `apps`, `profile`, `stats`, `admin` (URL prefix `/admin`). `db.create_all()` runs on startup — there is no migration framework, so schema changes to existing tables must be applied manually (see `create_users.py:agregar_columna_rol` for the pattern used to add the `rol` column to an existing MySQL `users` table).

### Models (`models/`)

- `User` — UserMixin; has `rol` ('admin' | 'user') with `is_admin` helper. Cascades delete to `applications`, `history`, `favorites`.
- `Application` — owned by a user. `categoria` is constrained to the `CATEGORIAS` list (Spanish labels); `estado` is one of `disponible` / `mantenimiento` / `fuera` (see `ESTADOS` and the `estado_badge` helper used in templates).
- `History` — append-only access log; one row per `open_app` click.
- `Favorite` — user/app join with `UniqueConstraint("user_id", "application_id")`.

`models/user.py` and `models/application.py` deliberately import related models at the bottom of the file to break circular imports — preserve that ordering when editing.

### Authorization pattern

Two-tier access control implemented inline in each blueprint, not via a central policy:

- **Visibility** (`dashboard.py`, `stats.py`): admins see system-wide aggregates; regular users see only their own. The convention is `if current_user.is_admin: ... else: ...filter(... == current_user.id)`. When adding new stats endpoints, follow this exact pattern.
- **Mutation** (`apps.py:_get_owned_app_or_404`): admins can edit/delete any app; users only their own. `apps.py:_get_app` (no ownership check) is intentionally used for `/open` so any user can launch any registered app.
- **Admin-only routes**: `routes/admin.py` defines an `admin_required` decorator that returns plain "Acceso denegado", 403. Use it on top of `@login_required`.

### Auth quirks

- `routes/auth.py:CORREOS_ADMIN` hard-codes `admin@polyline.com` as the only address allowed to use the `@polyline.com` domain; the register form blocks anyone else from claiming it. Admin accounts are not created through registration — use `create_users.py`.
- The login route has a defensive `except` that detects MySQL error 1054 (missing `rol` column) and tells the user to run `create_users.py`. This is a real failure mode on fresh MySQL deployments because there are no migrations.

### Templates & static

Jinja templates extend `templates/base.html`, which renders one of two shells based on `current_user.is_authenticated`: the sidebar+topbar layout (`{% block content %}`) or the auth shell (`{% block auth_content %}`). The sidebar reads `total_apps_global`, injected by the `inject_globals` context processor in `app.py`. Frontend uses Bootstrap 5 + Feather icons + Chart.js from CDNs; project CSS/JS lives in `static/css/main.css` and `static/js/main.js`.

### Language convention

Model fields, form field names, and flash messages are in Spanish (`nombre`, `correo`, `descripcion`, `categoria`, `fecha_acceso`, etc.). Match this when adding fields or messages — don't mix English names into the schema.
