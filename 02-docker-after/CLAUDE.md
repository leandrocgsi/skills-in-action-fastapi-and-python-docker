# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository context

This folder is one of two sibling copies of the same FastAPI project (People, Books, Auth, Files, e-Mail; ported from a Java/Spring API). `../01-docker-before` is the untouched starting point and must stay that way. `02-docker-after` (here) started identical to it and is where dockerization (Dockerfile, Docker Compose, CI/CD) gets added. The Portuguese `../README.md` documents endpoints and every environment variable.

`../.gitignore` ignores `**/erudio-*` and `**/skills/`, so a new file or folder matching those names is silently left out of git.

## Commands

Python 3.14 and `uv`. Run everything from this folder.

```bash
uv sync
cp .env.example .env
uv run alembic upgrade head        # create and seed the schema
uv run uvicorn erudio.main:create_app --factory --reload

uv run ruff check --fix
uv run ruff format
uv run mypy                        # strict; covers src, tests and migrations

uv run pytest --cov                # needs Docker; coverage gate is 90%
uv run pytest tests/unit           # no Docker
uv run pytest tests/integration/test_person.py::<test_name>
```

Local development uses the MySQL installed on the machine (not a container) on `localhost:3306`, with the database ``CREATE DATABASE `rest-with-fastapi-and-python-erudio-2026` CHARACTER SET utf8mb4;`` (`person` and others inherit the database charset), and an S3-compatible service on `localhost:4566` (LocalStack). The app creates the bucket during startup, so S3 must be up before the API. `DATABASE_URL` and `JWT_SECRET_KEY` (32+ bytes) are required, also by Alembic.

Swagger UI is at `/swagger-ui/index.html`, OpenAPI at `/v3/api-docs`; the seeded login is `leandro` / `admin123`.

Against a running API: the Postman collection (see `postman/README.md`) and Schemathesis (command in the header of `schemathesis.toml`).

## Docker

```bash
docker compose up --build -d --wait api   # API on http://localhost:8000
docker compose down                       # add -v to also drop the database
```

`docker-compose.yml` is self-contained: MySQL (host port 3308), LocalStack (host port 4566), a one-shot `migrate` service that runs Alembic, and the `api`. A standalone LocalStack on 4566 has to be stopped first. Uploaded files are lost when the `localstack` container is recreated. Compose reads `.env`, so `JWT_SECRET_KEY`, `EMAIL_USERNAME` and `EMAIL_PASSWORD` set there reach the containers; the database and S3 addresses are fixed in the compose file.

`../.github/workflows/02-docker-after-ci-cd.yml` runs on pushes to `main` that touch this folder: ruff, mypy, `pytest --cov`, then builds the image and pushes it to Docker Hub as `latest` and the run id. It needs the repository secrets `DOCKER_USERNAME` and `DOCKER_ACCESS_TOKEN`.

## Architecture

Layers under `src/erudio`: `routers` → `services` → `repositories` → `models`, with Pydantic `schemas` at the edge (camelCase on the wire, snake_case in Python). Services own the commits.

`create_app(settings)` is a factory. The engine, session factory and S3 client are built in the lifespan and kept on `app.state`; request code reaches them through dependencies (`SessionDep`, `SettingsDep`, `S3ClientDep`), not module globals.

### Responses and content negotiation

Data endpoints read and write JSON, XML and YAML, so they bypass FastAPI's `response_model` serialization:

- A route sets `response_model=None`, returns `respond(...)` (`RespondDep`) with a neutral object from `core/hypermedia/models.py` (`Resource`, `Page`, `ResourceList`, `Plain`, `PlainList`), and HATEOAS links are built in the router.
- `core/negotiation/formats.py` renders it. JSON is HAL (`_links`, `_embedded`); XML and YAML use a flat `links` list.
- `NegotiatingRoute` (set as the router's `route_class`) converts XML/YAML request bodies to JSON before validation, and checks the token on multipart routes before the upload is read.
- Because serialization is manual, OpenAPI must be declared by hand with `item_responses` / `list_responses` / `page_responses` / `body_docs` (`core/negotiation/docs.py`). Common error responses are added globally by `core/openapi.py`.

### Errors

Two body shapes, both mapped in `core/error_handlers.py`: `ApiError` subclasses (business errors) produce `{timestamp, message, details}` in the negotiated format; framework, validation (400, never 422), auth, 406, 413 and 415 errors produce `application/problem+json`.

Status codes and messages deliberately match the original Java API; the leniencies that follow from that are explained in `schemathesis.toml`.

### Migrations

Each Alembic revision in `migrations/versions` runs a Flyway-style SQL file from `migrations/sql` (copied from the Java project) via `run_sql_file`. `0019` and `0020` are Python-only fixes for this port. There are no downgrades and no autogenerate (`target_metadata=None`), so a schema change means writing the revision and keeping the model in step by hand. `tests/integration/test_migrations.py` asserts the head revision and seed row counts.

`migrations/` and `alembic.ini` are not part of the built wheel. Alembic and sqlparse are in the `migrations` dependency group, not in the runtime dependencies.

## Tests

`tests/conftest.py` starts MySQL and LocalStack (`localstack/localstack:4.11.1`) with Testcontainers, migrates with `alembic upgrade head`, and runs an in-process SMTP server. `TEST_DATABASE_URL` replaces the MySQL container with an existing database. Each test's `client` (authenticated) or `anonymous` runs inside a transaction that is rolled back, so tests can rely on the seed data.
