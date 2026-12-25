# CLAUDE.md

Single-page Flask app: a countdown to Christmas (25 Dec, 00:00), UI in Spanish. No database, no secrets.
Code comments and UI text are in Spanish; commit messages are in English.

## Commands

```bash
.venv/bin/pip install -r requirements.txt        # Flask + gunicorn
.venv/bin/python app.py                          # dev server on :5000 (PORT overrides), debug on
.venv/bin/python -m unittest -v                  # all tests (stdlib unittest, no pytest)
.venv/bin/python -m unittest test_app.ComputeTargetTest.test_christmas_day_still_targets_this_year
APP_TIMEZONE=Europe/Madrid .venv/bin/python app.py   # try another server timezone
kamal deploy                                     # build and deploy to the Pantheon VPS
```

No linter or formatter is configured.

## Architecture

The countdown is computed twice, and both sides must agree on the same rule:

- **Server** (`app.py`, `compute_target`): computes the target in `APP_TIMEZONE` (default `America/Santiago`;
  the `index` route falls back to `UTC` if it is invalid, `compute_target` itself raises) and renders initial values into `templates/index.html`, so the page is correct
  without JS. `is_christmas` controls whether `#celebrate` is rendered `hidden`.
- **Client** (`static/js/countdown.js`, `targetFor`): recomputes every second in the **browser's local
  timezone**, overwriting the server-rendered numbers by element id (`d/h/m/s` tiles and
  `days/hours/minutes/seconds` inline text). So the displayed countdown follows the visitor's timezone, not the server's.

The shared rule: all of 25 Dec still counts as "this" Christmas (show `#celebrate`, hide `#countdown`); only from
26 Dec does the target move to next year. Change it in both `compute_target` and `targetFor`, and keep the
element ids in the template in sync with the JS and with the assertions in `test_app.py`.

Tests freeze time by passing `now` to `compute_target`, or by patching `app.compute_target` for route tests.

## Deploy

`kamal deploy` to the Pantheon VPS. Kamal's local registry over SSH (no GHCR); healthcheck `GET /up`, so keep
that route. `.kamal/secrets` is intentionally empty (no secrets). `.dockerignore` excludes `test_app.py` and the
Kamal config. Host, domain and limits: `config/deploy.yml`.

<!-- PANTHEON:INICIO -->
## Ficha de despliegue (Pantheon)

Este proyecto está registrado en Pantheon. Su ficha vive en `~/code/app-pantheon/fichas/<slug>.md`
(no en este repo): créala o actualízala con la skill `pantheon-app-sheet`. Si en una sesión cambia el
stack, los servicios externos, las variables de entorno o el método de despliegue, actualízala antes de terminar.
<!-- PANTHEON:FIN -->
