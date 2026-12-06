# Assignment14-Complete-BREAD-Functionality

A FastAPI calculator app with user accounts (JWT login) and complete **BREAD**
(Browse, Read, Edit, Add, Delete) operations for saved calculations. Each user
can only see and change their own calculations. Data is stored in PostgreSQL,
the front end is plain HTML and JavaScript, and the project is tested with
pytest (unit and integration) and Playwright (browser end-to-end tests).

- **GitHub repository:** https://github.com/av477/Assignment14-Complete-BREAD-Functionality
- **Docker Hub repository:** [av477/assignment14-complete-bread-functionality](https://hub.docker.com/r/av477/assignment14-complete-bread-functionality)
- **Reflection:** [REFLECTION.md](REFLECTION.md)

---

## Contents

1. [Features](#features)
2. [Tech stack](#tech-stack)
3. [Project structure](#project-structure)
4. [Run the app with Docker (recommended)](#run-the-app-with-docker-recommended)
5. [Run the app without Docker](#run-the-app-without-docker)
6. [Using the app](#using-the-app)
7. [API reference](#api-reference)
8. [Running the tests](#running-the-tests)
9. [CI/CD with GitHub Actions and Docker Hub](#cicd-with-github-actions-and-docker-hub)
10. [Troubleshooting](#troubleshooting)

---

## Features

- **Register and log in** with an email and password. Passwords are stored only
  as bcrypt hashes. A successful login returns a JWT access token (valid for 30
  minutes by default).
- **BREAD for calculations**, all protected by the login token:
  | Operation | Method and path | What it does |
  |---|---|---|
  | Browse | `GET /calculations` | Lists the logged-in user's calculations, oldest first |
  | Read | `GET /calculations/{id}` | Returns one calculation |
  | Edit | `PATCH /calculations/{id}` | Changes `a` and/or `b`; the result is recalculated |
  | Add | `POST /calculations` | Saves a new calculation (`a`, `b`, `type`) |
  | Delete | `DELETE /calculations/{id}` | Removes a calculation |
- **Privacy:** requests without a valid token get **401**. Asking for another
  user's calculation gets **404**, exactly like an id that doesn't exist, so the
  API never reveals which ids belong to someone else.
- **Operations:** Add, Sub, Multiply and Divide. Dividing by zero and results
  too large to store are rejected.
- **Front end** with forms for every BREAD operation and client-side
  validation (numbers required, numeric checks, no division by zero, valid
  operation types). The server checks everything again.

## Tech stack

| Part | Technology |
|---|---|
| Web framework | FastAPI, Uvicorn |
| Validation | Pydantic v2 |
| Database | PostgreSQL 17, SQLAlchemy 2, Alembic migrations |
| Auth | bcrypt password hashing, JWT (PyJWT, HS256) |
| Front end | Jinja2 templates, HTML, CSS, vanilla JavaScript |
| Tests | pytest, pytest-cov, Playwright (Chromium) |
| Delivery | Docker, Docker Compose, GitHub Actions, Trivy, Docker Hub |

## Project structure

```
app/
  main.py                  # routes: pages, auth, users, BREAD calculations
  config.py                # settings read from environment variables / .env
  database.py              # engine, sessions, declarative base
  auth/                    # password hashing and JWT tokens
  models/                  # SQLAlchemy models (User, Calculation + subclasses)
  schemas/                 # Pydantic request/response schemas
  operations/              # database operations for users and calculations
  templates/               # base, calculator, my_calculations, register, login pages
alembic/                   # database migrations
tests/
  unit/                    # no database needed
  integration/             # run against a real PostgreSQL database
  e2e/                     # Playwright browser tests against the running app
Dockerfile
docker-compose.yml
requirements.txt           # app + unit/integration test dependencies
requirements-e2e.txt       # adds Playwright for the browser tests
.github/workflows/ci-cd.yml
```

---

## Run the app with Docker (recommended)

**You need:** [Docker Desktop](https://www.docker.com/products/docker-desktop/)
installed and running.

1. Clone the repository and go into the folder:
   ```bash
   git clone https://github.com/av477/Assignment14-Complete-BREAD-Functionality.git
   cd Assignment14-Complete-BREAD-Functionality
   ```
2. Build and start everything:
   ```bash
   docker compose up -d --build
   ```
   This starts three services:
   - `db`: PostgreSQL on port **5432**
   - `migrate`: runs `alembic upgrade head` to create the tables, then exits
   - `api`: the app on port **8000**
3. Open the app in your browser: **http://localhost:8000**
4. Check that it's healthy (optional):
   ```bash
   curl http://localhost:8000/health
   # {"status":"ok"}
   ```

**Useful commands**

```bash
docker compose ps              # what's running
docker compose logs -f api     # follow the app's logs
docker compose down            # stop everything (keeps the data)
docker compose down -v         # stop everything and delete the database data
```

**Ports already in use?** Pick other ones:

```bash
# macOS / Linux
DB_PORT=5434 API_PORT=8001 docker compose up -d --build
```
```powershell
# Windows PowerShell
$env:DB_PORT=5434; $env:API_PORT=8001; docker compose up -d --build
```

**Login token secret:** for anything beyond local testing, set your own
`JWT_SECRET_KEY` before starting (see the next section for how to generate one).

---

## Run the app without Docker

**You need:** Python 3.12 or newer, and a PostgreSQL server you can reach
(the easiest way is to start only the database with Docker:
`docker compose up -d db`).

1. Create and activate a virtual environment:
   ```bash
   python -m venv .venv
   # macOS / Linux
   source .venv/bin/activate
   # Windows PowerShell
   .venv\Scripts\Activate.ps1
   ```
2. Install the dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Create your settings file by copying the example:
   ```bash
   cp .env.example .env          # Windows: copy .env.example .env
   ```
   Then edit `.env`:
   | Variable | Meaning | Example |
   |---|---|---|
   | `DATABASE_URL` | PostgreSQL connection | `postgresql+psycopg2://appuser:apppassword@localhost:5432/secure_users` |
   | `JWT_SECRET_KEY` | Signs login tokens; use a long random value | generate with `python -c "import secrets; print(secrets.token_urlsafe(48))"` |
   | `ACCESS_TOKEN_EXPIRE_MINUTES` | How long a login lasts | `30` |
4. Create the tables:
   ```bash
   alembic upgrade head
   ```
5. Start the app:
   ```bash
   uvicorn app.main:app --reload
   ```
6. Open **http://localhost:8000**

---

## Using the app

| Page | URL | What it's for |
|---|---|---|
| Calculator | http://localhost:8000/ | Quick calculation, nothing is saved |
| My calculations | http://localhost:8000/my-calculations | All BREAD operations on your saved calculations |
| Register | http://localhost:8000/register | Create an account |
| Log in | http://localhost:8000/login | Log in to an existing account |
| API docs (Swagger) | http://localhost:8000/docs | Try every API route in the browser |
| API docs (ReDoc) | http://localhost:8000/redoc | Read-only API reference |

**A typical session**

1. Go to **Register** and create an account (password: at least 8 characters
   with an uppercase letter, a lowercase letter and a digit). You are logged in
   straight away; the token is kept in the browser's `localStorage`.
2. Open **My calculations**.
3. **Add:** enter two numbers, choose an operation and press **Add**.
4. **Browse:** your saved calculations appear in the table.
5. **Read:** press **View** to see all details of one calculation.
6. **Edit:** press **Edit**, change `a` and/or `b`, then **Save changes**.
   (The operation itself can't be changed.)
7. **Delete:** press **Delete** and confirm.
8. Press **Log out** in the green bar to forget the token.

**Client-side validation on My calculations** (nothing is sent until it passes):

- both numbers are required
- numbers must be plain decimals such as `10`, `-2.5`, `.5` or `1e3`
  (text such as `abc` or `1,5` is rejected)
- dividing by zero is rejected
- the operation must be Add, Sub, Multiply or Divide
- when editing, at least one number must be changed

If your login expires while the page is open, the page tells you so, hides
your data and asks you to log in again.

---

## API reference

All calculation routes need the header `Authorization: Bearer <access_token>`.

### Authentication

| Method | Path | Body | Success |
|---|---|---|---|
| POST | `/register` | `{"email", "password", "confirm_password"?, "username"?}` | 201 + token |
| POST | `/login` | `{"email", "password"}` (email or username) | 200 + token |
| GET | `/users/me` | needs token | 200, the logged-in user |

The token response looks like:

```json
{
  "access_token": "<jwt>",
  "token_type": "bearer",
  "expires_in": 1800,
  "user": {"id": "...", "username": "alice", "email": "alice@example.com", "created_at": "..."}
}
```

### Calculations (BREAD)

| Method | Path | Body | Success | Errors |
|---|---|---|---|---|
| GET | `/calculations` | – | 200, list | 401 |
| GET | `/calculations/{id}` | – | 200 | 401, 404, 422 (bad id) |
| PATCH | `/calculations/{id}` | `{"a"?, "b"?}` (at least one) | 200 | 401, 404, 422 |
| POST | `/calculations` | `{"a", "b", "type"}` | 201 | 401, 422 |
| DELETE | `/calculations/{id}` | – | 204, no body | 401, 404, 422 (bad id) |
| GET | `/users/{id}/calculations` | – (only your own id) | 200 | 401, 404 |
| POST | `/calculate` | `{"a", "b", "type"}` (no login, nothing saved) | 200 | 422 |

`type` is one of `Add`, `Sub`, `Multiply`, `Divide` (any letter case). A
`user_id` sent in the body of `POST /calculations` is ignored: the owner is
always the logged-in user.

A saved calculation looks like:

```json
{
  "id": "6f1c...",
  "user_id": "a2b4...",
  "type": "Divide",
  "a": 8.0,
  "b": 2.0,
  "result": 4.0,
  "created_at": "2026-12-06T05:17:39.123Z",
  "updated_at": "2026-12-06T05:17:39.123Z"
}
```

### Try it with curl

```bash
# 1. Register and keep the token
TOKEN=$(curl -s -X POST http://localhost:8000/register \
  -H "Content-Type: application/json" \
  -d '{"email":"alice@example.com","password":"Secret123"}' | python -c "import sys,json; print(json.load(sys.stdin)['access_token'])")

# 2. Add
curl -s -X POST http://localhost:8000/calculations \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"a": 8, "b": 2, "type": "Divide"}'

# 3. Browse
curl -s http://localhost:8000/calculations -H "Authorization: Bearer $TOKEN"

# 4. Read / Edit / Delete (replace <id> with an id from the list)
curl -s http://localhost:8000/calculations/<id> -H "Authorization: Bearer $TOKEN"
curl -s -X PATCH http://localhost:8000/calculations/<id> \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" -d '{"a": 20}'
curl -s -X DELETE http://localhost:8000/calculations/<id> -H "Authorization: Bearer $TOKEN"
```

---

## Running the tests

The tests use their own database and **delete all tables in it**, so never
point them at a database with data you want to keep. The commands below start a
separate throwaway PostgreSQL container on port 5544.

1. Install the test dependencies and the Playwright browser:
   ```bash
   pip install -r requirements-e2e.txt
   playwright install chromium
   ```
2. Start a throwaway test database:
   ```bash
   docker run -d --rm --name bread-test-db \
     -e POSTGRES_USER=ci_user -e POSTGRES_PASSWORD=ci_password -e POSTGRES_DB=ci_users \
     -p 5544:5432 postgres:17
   ```
3. Point the tests at it:
   ```bash
   # macOS / Linux
   export DATABASE_URL=postgresql+psycopg2://ci_user:ci_password@localhost:5544/ci_users
   export JWT_SECRET_KEY=test-only-secret-key-that-is-long-enough-0123456789
   ```
   ```powershell
   # Windows PowerShell
   $env:DATABASE_URL="postgresql+psycopg2://ci_user:ci_password@localhost:5544/ci_users"
   $env:JWT_SECRET_KEY="test-only-secret-key-that-is-long-enough-0123456789"
   ```
4. Run the suites:
   ```bash
   pytest tests/unit -m unit                 # fast, no database
   pytest tests/integration -m integration   # API and database
   pytest tests/e2e -m e2e                   # Playwright browser tests
   ```
   With coverage:
   ```bash
   pytest tests/unit tests/integration --cov=app --cov-report=term-missing
   ```
   Watch the browser tests run:
   ```bash
   pytest tests/e2e -m e2e --headed --slowmo 300
   ```
5. Remove the test database when done:
   ```bash
   docker stop bread-test-db
   ```

### What the tests cover

| Suite | Highlights |
|---|---|
| **Unit** (`tests/unit`) | Pydantic schemas, calculation models and factory, password hashing, JWT tokens, the OpenAPI document (which routes need a token, which errors are documented) |
| **Integration** (`tests/integration`) | Every BREAD route against real PostgreSQL: success cases, 401 without or with a bad/expired token, 404 for other users' calculations, invalid input (422), rows checked directly in the database |
| **End-to-end** (`tests/e2e`) | Playwright drives Chromium through the real app |

**Playwright scenarios for My calculations** (`tests/e2e/test_calculations_page.py`):

- **Positive:** add each operation, browse only your own calculations (oldest
  first), view details, edit and see the recalculated result, cancel an edit,
  delete after confirming, cancel a delete, and a full Add → Browse → Read →
  Edit → Delete cycle that survives a page reload.
- **Negative, invalid input:** empty fields, non-numeric text, `1e999`,
  divide by zero, an operation that doesn't exist, unchanged edit. Each check
  confirms that no request reached the server.
- **Negative, unauthorized access:** logged-out visitor, invalid token, token
  that stops working mid-session, log out, API calls without a token (401),
  another user's calculation (404) and never shown on the page.
- **Negative, error responses:** "Result is too large to store" on add and
  edit, "Calculation not found" when a calculation was deleted in another tab.

---

## CI/CD with GitHub Actions and Docker Hub

The workflow in `.github/workflows/ci-cd.yml` runs on every push and on pull
requests to `main`.

1. **Test job** (with a PostgreSQL 17 service):
   - installs the dependencies
   - runs the migrations and `alembic check` (the models must match the migrations)
   - runs the unit tests, then the integration tests with **at least 90 % coverage**
   - installs Chromium and runs the Playwright browser tests
   - uploads the test results and coverage report
2. **Image job** (only if the tests pass):
   - builds the Docker image
   - scans it with **Trivy** and fails if it finds CRITICAL or HIGH
     vulnerabilities that already have a fix available
   - on a push to `main`, pushes it to Docker Hub as
     [`av477/assignment14-complete-bread-functionality`](https://hub.docker.com/r/av477/assignment14-complete-bread-functionality)
     with the tags `latest` and the commit SHA

**Set up Docker Hub publishing once:**

1. On Docker Hub, go to **Account settings → Personal access tokens** and create
   a token with *Read & Write* access.
2. In the GitHub repository, go to **Settings → Secrets and variables → Actions**
   and add two repository secrets:
   - `DOCKERHUB_USERNAME`: your Docker Hub username
   - `DOCKERHUB_TOKEN`: the access token from step 1
3. Push to `main`. The image appears on Docker Hub after the workflow finishes.

**Run the published image from Docker Hub:**

Docker Hub repository:
**https://hub.docker.com/r/av477/assignment14-complete-bread-functionality**

The image needs a PostgreSQL database. The container runs the migrations
(`alembic upgrade head`) every time it starts.

```bash
docker pull av477/assignment14-complete-bread-functionality:latest

# A network so the app can reach the database by name
docker network create bread-net

docker run -d --name bread-db --network bread-net \
  -e POSTGRES_USER=appuser -e POSTGRES_PASSWORD=apppassword -e POSTGRES_DB=secure_users \
  postgres:17

docker run -d --name bread-api --network bread-net -p 8000:8000 \
  -e DATABASE_URL=postgresql+psycopg2://appuser:apppassword@bread-db:5432/secure_users \
  -e JWT_SECRET_KEY=change-me-to-a-long-random-value \
  av477/assignment14-complete-bread-functionality:latest
```

Then open http://localhost:8000. (If the app starts before the database is
ready, run `docker restart bread-api`.) To clean up:

```bash
docker rm -f bread-api bread-db && docker network rm bread-net
```

---

## Troubleshooting

| Problem | Fix |
|---|---|
| `port is already allocated` when starting Docker | Use `DB_PORT` / `API_PORT` (see [Run the app with Docker](#run-the-app-with-docker-recommended)) or stop whatever uses the port |
| `failed to connect to the docker API` | Start Docker Desktop and wait until it says it's running |
| The app exits with a database error | Make sure PostgreSQL is running and `DATABASE_URL` is correct; with Docker, check `docker compose logs db` |
| My calculations says "You need to be logged in" | Log in again; tokens expire after 30 minutes by default |
| Browser tests fail with "Executable doesn't exist" | Run `playwright install chromium` |
| `alembic check` fails in CI | A model changed without a migration: create one with `alembic revision --autogenerate -m "..."` |
