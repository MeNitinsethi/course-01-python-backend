# Course 01 - Python and Backend

Part of the Unwrapping AI complete course. Pure English, original lessons, beginner-first: every concept starts with a story, then plain-English theory, a real-world case, build-along code, mistakes, exercise, and interview angle.

## Outcome

Write, test, and serve Python code that an AI system can depend on.

## Lessons (15)

1. Python setup, virtual environments and reproducible runs
2. Variables, types and why types prevent silent bugs
3. Control flow, functions and clean function design
4. Lists, dictionaries, sets and choosing the right container
5. Strings, text cleaning and regular expressions
6. Files, JSON, CSV and safe data loading
7. Classes, objects and simple design patterns
8. Errors, exceptions and defensive programming
9. Modules, packages and project layout
10. Type hints and data validation with Pydantic-style models
11. SQL basics: tables, joins, aggregation, indexing
12. HTTP, REST and how APIs really work
13. Building an API service with FastAPI
14. Async Python: when waiting is the bottleneck
15. Docker basics, environment variables and deployment

Lesson files are in `lessons/`, in order.

## Module build

A task-manager API with validation, SQLite storage, SQL aggregation, clear status codes, async demo, Docker file, exercises, interview pack, and cheat sheet.

## Run

```bash
python3 -m unittest discover -s tests -v
python3 src/evaluate.py
PYTHONPATH=src python3 src/run.py
```

No third-party dependencies. Python 3.11+ standard library only. Lesson 13 shows the FastAPI shape; the runnable service uses standard-library WSGI so tests work offline for every learner.

## Measured results

See `outputs/metrics.json`. The evaluator creates 200 tasks in-process and reports counts and timing. It is not a network benchmark.

## Honest limits

- Teaching service, not a production deployment: no authentication, rate limiting, or migrations.
- SQLite suits learning and small services; larger systems need a managed database and backup plan.
- Docker file is a starting point; production needs a non-root user, health checks, logs, and rollback.

## Status

Prepared locally for Nitin approval before GitHub publishing. Nothing has been posted or published.
