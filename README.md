# EduSimplify

EduSimplify is a Django-based backend project that exposes an API (via Django REST Framework) and an "agent" app which integrates with LLM services. It's prepared for deployment to Heroku-like platforms (uses `gunicorn`, `Procfile`, and `runtime.txt`).

## Features

-  Django 5.2 backend
-  REST API using Django REST Framework
-  `agent` app for LLM integration and logic
-  Settings configured to use a PostgreSQL database in production

## Quick start (development)

Prerequisites:

-  Python 3.12 (the project specifies `python-3.12.5` in `runtime.txt`)
-  A virtual environment tool (venv, pipenv, conda)
-  PostgreSQL (optional for local dev — the project uses a local Postgres when DEBUG is True)

1. Clone the repository and open the project root (where `manage.py` lives).

2. Create and activate a virtual environment:

```pwsh
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

3. Install dependencies:

```pwsh
pip install -r requirements.txt
```

4. Create a `.env` file in the project root and add required environment variables. The project expects at least the following:

```
SECRET_KEY=your-secret-key
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1
CORS_ALLOWED_ORIGINS=http://localhost:3000
DATABASE_URL=postgres://USER:PASSWORD@HOST:PORT/DBNAME
```

Note: When `DEBUG=True` the settings use a local Postgres configuration hard-coded in `EduSimplify/settings.py`. For production set `DEBUG=False` and provide `DATABASE_URL`.

5. Run migrations and start the development server:

```pwsh
python manage.py migrate
python manage.py runserver
```

The API will be available at http://127.0.0.1:8000/ by default.

## Environment variables

The project loads environment variables using python-dotenv. Important variables:

-  `SECRET_KEY` — Django secret key (required in production)
-  `DEBUG` — "True" or "False" (string checked in settings)
-  `ALLOWED_HOSTS` — comma-separated hosts
-  `CORS_ALLOWED_ORIGINS` — comma-separated allowed origins for CORS
-  `DATABASE_URL` — production database URL (used when `DEBUG` is not "True")
-  `GEMINI_API_KEY` — API key used by the `agent` app to access Google/Vertex AI (or other LLM providers) when configured

Note about your `.env`: I noticed your `.env` (attached) contains `SECRET_KE` — missing the final `R`. The project expects `SECRET_KEY`. Please rename `SECRET_KE` to `SECRET_KEY` to avoid runtime errors.

## Running tests

If there are tests present, run:

```pwsh
python manage.py test
```

## Deployment notes

-  The project includes a `Procfile` that runs `gunicorn EduSimplify.wsgi` for deployment to Heroku or similar PaaS.
-  `runtime.txt` pins the Python runtime to 3.12.5.
-  Ensure `DEBUG=False` and `SECRET_KEY` is set in production.

## Project structure (important files)

-  `manage.py` — Django CLI entrypoint
-  `requirements.txt` — Python dependencies
-  `Procfile`, `runtime.txt` — deployment files
-  `EduSimplify/settings.py` — Django settings (read `.env` for environment variables)
-  `agent/` — application containing the LLM agent, serializers, views, models, and tests

## Contributing

-  Open an issue or submit a PR. Keep changes small and add tests for new behavior.

## License

This repository does not include a license file. Add a `LICENSE` file to specify terms if you plan to open-source the project.

---

If you'd like, I can add example `.env` templates, update `settings.py` to be more robust (e.g. casting `DEBUG` to boolean), or add a simple Postgres Docker Compose file for local development. Which would you like next?
