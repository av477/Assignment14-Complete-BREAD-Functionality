# Reflection: Assignment 14, Complete BREAD Functionality

## What I built

This assignment extended my Assignment 13 project (JWT registration and login)
into a full BREAD application for calculations:

- **Back end:** five FastAPI routes under `/calculations` (Browse, Read, Edit,
  Add, Delete), all protected by the JWT login token and limited to the
  logged-in user's own data.
- **Front end:** a new **My calculations** page with forms and controls for
  every operation, plus client-side validation.
- **Tests:** updated integration tests for the secured API and a new
  Playwright suite covering positive and negative scenarios in a real browser.

## Key experiences and what I learned

### 1. "The routes exist" is not the same as "the feature is done"

When I started, my project already had `GET`, `POST`, `PATCH` and `DELETE`
routes for `/calculations` from earlier modules. At first glance BREAD looked
finished. Looking closer, none of the routes checked who was calling: anyone
could list every user's calculations, edit or delete them, and `POST` trusted a
`user_id` sent in the request body. The assignment asks for calculations
"belonging to the logged-in user", so the real work was **authorization**, not
new routes.

I fixed this by adding the `get_current_user` dependency to every route and
taking the owner from the token instead of the request body. This taught me
the difference between *authentication* (who are you?) and *authorization*
(are you allowed to touch this record?). The login from Assignment 13 only
solved the first one.

### 2. Returning 404 instead of 403 for other users' data

When user B asks for user A's calculation, I return **404 Not Found**, the same
answer as for an id that doesn't exist. A 403 would confirm that the id is real
and belongs to someone else. Using one answer for both cases leaks nothing. I
applied the same rule to `GET /users/{id}/calculations`, which also turned out
to be readable by anyone.

### 3. Client-side validation is for the user, server-side validation is for security

On the front end I check that both numbers are filled in, that they really are
numbers, that division by zero is not attempted, and that the operation is one
of the four allowed. I used text inputs with a number pattern instead of
`<input type="number">`, because the browser silently turns invalid text into an
empty value, which makes the check harder to explain to the user and harder to
test. The server still validates everything with Pydantic, so someone who
edits the page or calls the API directly can't store bad data. One Playwright
test proves this by injecting a fake "Power" operation into the page.

### 4. Handling an expired login gracefully

JWTs expire (30 minutes here). I made every API call on the page go through one
helper: if any response is **401**, the page clears the stored token, hides the
user's data, and shows "Your session has expired. Please log in again." Putting
this in one place meant I didn't have to repeat the logic for each of the five
operations.

### 5. Writing reliable Playwright tests

- **Waiting for the right thing.** Instead of sleeping, I used
  `page.expect_response(...)` to wait for a specific API call and then checked
  its status code, and Playwright's `expect(...)` assertions, which retry until
  the page updates.
- **Proving nothing was sent.** For the validation tests I recorded every
  request the page made to `/calculations` and asserted that no `POST` or
  `PATCH` went out. This shows the client-side check really stopped the
  request, not just that an error message appeared.
- **Dialogs.** Delete uses `confirm()`. Playwright dismisses dialogs by
  default, so I had to accept them explicitly with `page.once("dialog", ...)`,
  and I added a test for the cancel path too.
- **Independent tests.** The browser tests share one database, so every test
  registers its own user with a random email. This keeps the tests from
  affecting each other.

## Challenges

- **A test that passed by luck.** I wrote an integration test that checked
  Browse returns calculations oldest first. It passed the first time and failed
  later. The cause: the integration tests run inside one database transaction,
  and PostgreSQL's `now()` returns the *same* time for the whole transaction,
  so all rows had identical `created_at` values and the order fell back to the
  random UUID. I changed the test to check the actual ordering rule
  (`created_at`, then `id`) instead of assuming insert order. Lesson: run new
  tests several times before trusting them.
- **Updating existing tests.** Securing the routes broke many older tests that
  called the API without a token. I added a shared `make_user` fixture that
  registers a user, logs in and returns the `Authorization` header, which made
  the updates short and consistent.
- **Keeping the test database separate.** The test setup drops and recreates
  all tables. I ran the tests against a throwaway PostgreSQL container on a
  different port so they could never wipe the data of the app running in
  `docker compose`.
- **Project setup.** I copied the Assignment 13 project as a starting point, so
  I also had to rename the leftover project and Docker image names to the new
  assignment.

## Results

- 348 unit and integration tests and 69 Playwright browser tests pass.
- CI runs all three test suites, requires at least 90 % coverage, scans the
  Docker image with Trivy, and pushes it to Docker Hub from `main`.

## What I would improve next

- Allow changing the operation type when editing (this needs care because each
  type is a different SQLAlchemy subclass in single-table inheritance).
- Add a `PUT` route for full replacement alongside `PATCH`.
- Add paging and sorting to Browse for users with many calculations.
- Require a login for `GET /users/{id}` as well, which still shows any user's
  username and email.
- Store the token in an HttpOnly cookie instead of `localStorage`, so scripts
  on the page can't read it.
