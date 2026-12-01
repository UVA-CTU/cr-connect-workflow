# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Start dev server (port 5000, Swagger UI at http://localhost:5000/v1.0/ui/)
pipenv run python run.py

# Run all tests with coverage
pipenv run coverage run -m pytest

# Run a single test file
pipenv run pytest tests/path/to/test_file.py

# Run a single test by name
pipenv run pytest tests/path/to/test_file.py::ClassName::test_method

# Database migrations
pipenv run flask db upgrade
pipenv run flask db migrate -m "description"

# Flask CLI commands
pipenv run flask clear-db           # wipe the database
pipenv run flask load-example-data  # seed example workflows
pipenv run flask validate-all <study_id>             # validate all workflow specs
pipenv run flask validate-all <study_id> <category>  # validate one category
pipenv run flask validate-all <study_id> <category> <spec_id>  # validate one spec

# Start Postgres via Docker (required before running app or tests; run from project root)
./postgres/start.sh
```

## Architecture

### Framework Stack

The app is built on **Connexion** (an OpenAPI-first framework wrapping Flask). The entire REST API is defined in `crc/api.yml`, which maps routes to Python handler functions via `operationId`. Adding or modifying endpoints requires editing both `api.yml` and the corresponding handler in `crc/api/`.

The app is instantiated in `crc/__init__.py`, which is the source of truth for global singletons: `app`, `db`, `session`, `mail`, `migrate`, `ma`, and `scheduler`.

### Core Domain: Study → Workflow → Task

- A **Study** represents a research protocol (sourced from Protocol Builder, an external UVA service).
- Each Study has multiple **Workflows** — instances of **WorkflowSpecs** (BPMN diagrams).
- A **Master Spec** is a special workflow that runs first for every study to determine which other workflows are enabled, disabled, or required. This is the entry point for understanding study-level behavior.
- Workflows contain **Tasks** (User Tasks, Script Tasks, Manual Tasks, etc.) executed by SpiffWorkflow.

### Workflow Specs Are on the Filesystem, Not the Database

`WorkflowSpecService` reads and writes workflow specs as JSON + BPMN files from the directory set in `SYNC_FILE_ROOT` (default: `tests/data/IMPORT_TEST` for dev, `tests/SPECS` for tests, a git-managed repo in production). Each spec directory contains a `workflow.json` metadata file and one or more `.bpmn` files. Categories are represented as directories with a `category.json`. This design allows workflow specs to be version-controlled independently and synced between environments.

### WorkflowProcessor vs WorkflowService

- `WorkflowProcessor` (`crc/services/workflow_processor.py`): Low-level wrapper around SpiffWorkflow. Loads a `WorkflowModel` from the DB (which stores the serialized SpiffWorkflow state as JSON), executes tasks, and saves state back. Contains `CustomBpmnScriptEngine` which injects Python libraries (`datetime`, `dateparser`, `pytz`) and all `Script` subclasses into the BPMN execution environment.
- `WorkflowService` (`crc/services/workflow_service.py`): Higher-level service that converts SpiffWorkflow's internal models into the API response models (`WorkflowApi`, `Task`). Also handles test/validation execution.

### Scripts System (crc/scripts/)

Script Tasks in BPMN diagrams call Python scripts by module name. Every file in `crc/scripts/` that subclasses `Script` is auto-discovered at startup and injected into the BPMN execution environment by module filename (e.g., `email.py` → callable as `email(...)` in BPMN expressions).

Each script must implement:
- `do_task(self, task, study_id, workflow_id, *args, **kwargs)` — production execution
- `do_task_validate_only(self, task, study_id, workflow_id, *args, **kwargs)` — called during validation; must not make external calls or write to the DB

### Configuration Layers

1. `config/default.py` — all settings with environment variable overrides and defaults
2. `config/testing.py` — overrides for test runs (`crc_test` DB, mock LDAP, `tests/SPECS` file root)
3. `instance/config.py` — local machine overrides, not committed to git

Tests set `TESTING=true` as an env var before importing anything from `crc`. This is critical — `base_test.py` must be the first import in every test file for the correct config to load.

### External Dependencies

- **Protocol Builder**: External UVA service providing study metadata. Controlled by `PB_ENABLED` (false by default in dev/test). When disabled, studies must be created manually. A [mock service](https://github.com/sartography/protocol-builder-mock) is available for local development on port 5001.
- **LDAP**: User directory. Set `LDAP_URL=mock` in testing (automatic via `config/testing.py`) to use a built-in mock with users `dhf8r`, `lb3dp`, `kcm4zc`.
- **SpiffWorkflow**: Pinned to a specific git commit in `Pipfile`. If testing local SpiffWorkflow changes: `pipenv install --editable ../SpiffWorkflow` (revert before committing).

### Background Jobs

`APScheduler` runs two periodic jobs (configured in `crc/__init__.py`):
- `WorkflowService.do_waiting()` — processes workflows waiting on external events
- `WorkflowService.process_failing_workflows()` — emails `CRC_SYSTEM_ADMIN_EMAIL` a list of links to workflows in the `erroring` state (it does not retry them)

`do_waiting()` also emails `CRC_SYSTEM_ADMIN_EMAIL` with the error details at the moment it marks a workflow `erroring`.

Both are controlled by `PROCESS_WAITING_TASKS` and their respective interval configs.

`do_waiting()` only picks up workflows whose `next_due` has passed. `WorkflowProcessor.save()`
writes that column as the earliest time any of the workflow's waiting timers can fire, and writes
`None` for anything it can't resolve to an absolute time (cycle timers, unstarted timers). `NULL`
means "due now", so a workflow is only ever skipped when every one of its timers is accounted for.

### Database

PostgreSQL. Dev DB: `crc_dev`. Test DB: `crc_test`. Migrations managed by Flask-Migrate/Alembic in `migrations/`. The `WorkflowModel` stores the full serialized SpiffWorkflow state as a JSON blob — schema changes to the serialization format require migrations.

## Session Start

At the start of a session, if `RESUME.md` exists in the project root, read it for context on where the previous session left off.
