# A07 – Cloud Hosting and Backend-as-a-Service

Technical presentation for the course **Team Project – IT** (Vistula University), advanced track.

One small task manager, built twice. In **architecture A** a static frontend talks directly to Supabase (Backend-as-a-Service). In **architecture B** the same frontend talks to our own Java REST backend, which is the only component that connects to the SQL database. The presentation explains the theory, walks through the code of both versions, runs them, breaks them on purpose and compares the results.

## Authors and contributions

- **Student ID 73196** – GitHub: [vistula-team-project-73196](https://github.com/vistula-team-project-73196)
  The introduction, Parts 1, 6 and 8 of the presentation (hosting, the Java backend, tests and deployment) and the wrap-up; the Spring Boot backend with its tests, the container image and the GitHub Actions workflows; hosting of the frontends and of the backend; maintenance of this repository.
  Git history: [the commits of `vistula-team-project-73196`](https://github.com/vistula-team-project-73196/presentation-cloud-hosting-baas/commits/main?author=vistula-team-project-73196) in this repository.
- **Student ID 71616** – GitHub: [vistula-team-project-71616](https://github.com/vistula-team-project-71616)
  Parts 2, 3, 4, 5 and 7 of the presentation (Backend-as-a-Service, the two architectures in theory, the shared demo application, the Supabase version, the comparison); the Supabase project with its table, its Row Level Security policies and its sign-in settings; review of the slides and speaker notes.
  Git history: [pull request #1](https://github.com/vistula-team-project-73196/presentation-cloud-hosting-baas/pull/1), which connects architecture A to the Supabase project, and [the commits of `vistula-team-project-71616`](https://github.com/vistula-team-project-73196/presentation-cloud-hosting-baas/commits/main?author=vistula-team-project-71616).

Both authors agreed on the outline and on the comparison of the two architectures together. AI tools were used to prepare the slides, the speaker notes, the source code and the narration, as the course rules permit. The narration of the recording is generated from the speaker notes with a text-to-speech tool, one voice for each author, so the notes in `presentation.pptx` match the recording word for word. The authors ran every demonstrated project themselves; all screenshots and terminal output on the slides come from real runs.

## Links

As agreed with the lecturer, the work is submitted in Platon as one OneDrive folder instead of three separate links, and the recording is published there instead of on YouTube. The folder contains:

- `A07-cloud-hosting-and-baas.mp4` – the video recording (2:23:17)
- `presentation.pptx` – the slides with full speaker notes
- `source-code.zip` – a copy of this repository
- `READ-ME-FIRST.txt` – a short guide to the folder

**73196:**
- GitHub repository: https://github.com/vistula-team-project-73196/presentation-cloud-hosting-baas
- YouTube recording (group has received permission to publish video on OneDrive): https://vistulaedu-my.sharepoint.com/:f:/g/personal/yrovnia1_stu_vistula_edu_pl/IgCYXkmNsY9rTJHIh2aJq5kbAe-eOA6_-2e32Xr1YE2IVd8?e=b5ZdE9
- PowerPoint: [presentation.pptx](presentation.pptx) – direct URL: https://github.com/vistula-team-project-73196/presentation-cloud-hosting-baas/blob/main/presentation.pptx

**71616:**
- GitHub repository: https://github.com/vistula-team-project-71616/presentation-cloud-hosting-baas
- YouTube recording (group has received permission to publish video on OneDrive): https://vistulaedu-my.sharepoint.com/:f:/g/personal/yrovnia1_stu_vistula_edu_pl/IgCYXkmNsY9rTJHIh2aJq5kbAe-eOA6_-2e32Xr1YE2IVd8?e=b5ZdE9
- PowerPoint: [presentation.pptx](presentation.pptx) – direct URL: https://github.com/vistula-team-project-71616/presentation-cloud-hosting-baas/blob/main/presentation.pptx

**Running demo:**
- Both frontends: https://vistula-team-project-73196.github.io/presentation-cloud-hosting-baas/ (architecture A under `/a/`, architecture B under `/b/`)
- Backend of architecture B: https://task-manager-backend-1jw4.onrender.com/api/info

## Learning objectives

After watching the presentation, a viewer should be able to:

1. Tell static hosting from backend hosting and say which part of a web application needs which.
2. Describe what a Backend-as-a-Service platform provides, using Supabase as the example.
3. Explain the two kinds of Supabase API keys and how Row Level Security protects data when the browser talks to the data service directly.
4. Explain what TLS and CORS do – and what they do not do.
5. Compare a BaaS architecture with a custom Java REST backend and justify a choice between them.
6. Read, run and test both versions of the demo application from this repository.

## Contents and timestamps

The recording is 2 hours 23 minutes long (2:23:17). The first voice speaks for student 73196, the second for student 71616.

- **0:00:00** Introduction: the problem, learning objectives and plan
- **0:06:03** Part 1 – Hosting: three parts of a web application, static hosting and its limits, hosting a backend, hosting a database, TLS and HTTPS
- **0:16:59** Part 2 – Backend-as-a-Service: what BaaS is, inside a Supabase project, generated REST, publishable and secret keys, Row Level Security, the authentication boundary
- **0:28:54** Part 3 – Two architectures: browser to BaaS, custom Java backend, one request through both, secrets, CORS, configuration, error handling, comparison
- **0:45:27** Part 4 – The demo application: the repository, one page and two adapters, the shared code
- **0:52:09** Part 5 – Architecture A in practice: the table and the policies, the adapter, the running application, the user token, two users, errors, requests without the page
- **1:15:50** Part 6 – Architecture B in practice: the four layers, two related tables, errors, configuration, CORS, the running application, the history of a task
- **1:49:19** Part 7 – Side by side: request logs, rules, secrets, JDBC and generated REST, errors, numbers
- **2:02:26** Part 8 – Tests and deployment: backend tests, a test of the transaction, policy tests, GitHub Actions, hosting, what went wrong
- **2:19:43** Wrap-up: common mistakes, summary and references

## Application overview

**Purpose.** A task manager: list the tasks, add a task with a title, an optional description and an optional due date, change its status (to do, in progress, done), filter by status, delete. The application is simple on purpose, so the presentation can focus on where each part runs, who can reach it and where the secrets live.

**Architecture.** Diagrams: [architecture A](doc/architecture-a-baas.png), [architecture B](doc/architecture-b-java-backend.png), [the components of a Supabase project](doc/supabase-components.png), [the authentication boundary](doc/authentication-boundary.png).

- **Architecture A:** browser → Supabase Auth and generated REST API (PostgREST) → PostgreSQL with Row Level Security. No server code of ours.
- **Architecture B:** browser → Spring Boot REST API (controller → service → repository) → SQL over JDBC → H2 locally, PostgreSQL with the `postgres` profile.

**Components.**

```text
presentation-cloud-hosting-baas/
├── README.md, presentation.pptx
├── architecture-a-supabase/
│   ├── index.html, styles.css, app.js   shared user interface
│   ├── api.js, config.js                adapter A: Supabase Auth and REST with plain fetch
│   ├── supabase/schema.sql              the table and four Row Level Security policies
│   └── tests/policies.test.mjs          tests of the policies through the public API
├── architecture-b-java-backend/
│   ├── frontend/                        the same user interface with adapter B
│   └── backend/                         Spring Boot project, tests, Dockerfile, requests.http
├── tools/                               static file server for the local run, start page of the hosted demo
├── doc/                                 diagrams and screenshots
└── .github/workflows/                   backend tests and deployment of the frontends
```

**Design decisions.**

- One user interface for both versions. `index.html`, `styles.css` and `app.js` are identical files in both folders; only `api.js` and `config.js` differ. Every difference in behaviour therefore comes from the architecture and not from different frontend code.
- The page shows a log of every HTTP request it sends, so the two request paths can be compared without the developer tools of the browser.
- Adapter A uses plain `fetch` instead of the Supabase client library, so every request and every header is visible.
- The backend uses JDBC (`JdbcClient`) and hand-written SQL instead of JPA, so the SQL can be compared with what Supabase generates from a URL.
- The backend keeps a history of every task in a second table. Creating or changing a task writes two rows in one transaction; the list reads both tables with a join.
- All configuration of the backend comes from environment variables with safe defaults. With no variables set it runs on an in-memory H2 database, so a clean checkout starts with one command and needs no secret.
- Every error of the backend has the same JSON shape; details such as SQL errors stay in the server log.

**Limitations.**

- The backend of architecture B has no user accounts. Everybody who can reach the API works with the same list of tasks. CORS limits which web pages may call it from a browser, but that is not authentication.
- The hosted backend runs with the default in-memory H2 database, so its tasks are lost whenever the container restarts. The PostgreSQL profile is tested (see [Automated tests](#automated-tests)) but not connected in the hosted demo; it needs the `postgres` profile and the three `DB_*` variables, and no change in the code.
- The history of a task is available through the API only. The shared page does not show it, because the page is identical in both architectures.
- In GitHub Actions the backend tests run on H2 in PostgreSQL mode. Running them on a real PostgreSQL is a manual step.
- The policy tests of architecture A sign up two new users on every run, and those users stay in the project. They are therefore run by hand.
- The backend is hosted on a free plan that stops the container when it is idle. The first request after such a pause took 64 seconds in our measurement.

## Prerequisites and setup

- **Java 21** for the backend. Spring Boot 4.0.3; Gradle 9.3.1 is downloaded by the wrapper.
- **Node.js 20 or newer** for the local static file server and for the policy tests. No packages have to be installed.
- **A free Supabase project** for architecture A.
- Docker is optional: for building the container image and for running the tests on PostgreSQL.

### Architecture B: run locally

```
cd architecture-b-java-backend/backend
./gradlew bootRun
```

On Windows use `gradlew.bat bootRun`. Expected output: `Tomcat started on port 8080` and `Started TaskManagerApplication`. The API is at http://localhost:8080/api/tasks, and http://localhost:8080/api/info answers `{"database":"H2","application":"task-manager-backend"}`.

In a second terminal, from the root of the repository:

```
node tools/static-server.mjs architecture-b-java-backend/frontend 5502
```

Open http://localhost:5502.

### Architecture B: configuration

Every value comes from an environment variable; [`backend/.env.example`](architecture-b-java-backend/backend/.env.example) lists them with placeholders.

- `DB_URL`, `DB_USER`, `DB_PASSWORD` – the JDBC address and the credentials of the database. Default: in-memory H2.
- `SPRING_PROFILES_ACTIVE=postgres` – for a PostgreSQL database: enables Row Level Security on the tables of the backend and limits the connection pool.
- `APP_CORS_ALLOWED_ORIGINS` – origins of the frontends that may call the API from a browser, separated by commas. Default: `http://localhost:5502`.
- `PORT` – port of the HTTP server. Default: 8080.

The tables are created on startup if they do not exist ([`schema.sql`](architecture-b-java-backend/backend/src/main/resources/schema.sql)).

### Architecture A: set up and run

1. Create a project at https://supabase.com.
2. In the dashboard open the SQL Editor and run [`architecture-a-supabase/supabase/schema.sql`](architecture-a-supabase/supabase/schema.sql).
3. Copy the project URL and the publishable key into [`architecture-a-supabase/config.js`](architecture-a-supabase/config.js). Both values are public.
4. Switch off "Confirm email" in the e-mail provider settings of Supabase Auth. It is on by default, and while it is on a sign-up returns no session, so the demo page cannot sign in.
5. From the root of the repository:

```
node tools/static-server.mjs architecture-a-supabase 5501
```

Open http://localhost:5501, sign up and add tasks. Sign up as a second user in a private window to see that each user gets only their own rows.

## API and database

### REST API of architecture B

- `GET /api/tasks` – all tasks, newest first. Optional filter: `?status=TODO`, `IN_PROGRESS` or `DONE`. Answers 200.
- `GET /api/tasks/{id}` – one task. 200, or 404 if it does not exist.
- `GET /api/tasks/{id}/events` – the history of one task, oldest entry first. 200, or 404 if the task does not exist.
- `POST /api/tasks` – create. 201 with a `Location` header and the created task.
- `PUT /api/tasks/{id}` – replace. 200, or 404.
- `DELETE /api/tasks/{id}` – delete the task and its history. 204, or 404.
- `GET /api/info` – the name of the database product the backend is connected to.

Request body of `POST` and `PUT`: `title` (required, at most 100 characters), `description` (optional, at most 1000 characters), `status` (optional, default `TODO`), `dueDate` (optional, `YYYY-MM-DD`). The client cannot set `id`, `createdAt` or `changeCount`; `changeCount` is the number of history entries, counted by the database on every read.

Example, taken from a real run:

```
$ curl -i -X POST http://localhost:8080/api/tasks \
    -H "Content-Type: application/json" \
    -d '{"title":"Created with curl","description":"No browser involved","dueDate":"2026-12-10"}'

HTTP/1.1 201
Location: /api/tasks/5
Content-Type: application/json

{"id":5,"title":"Created with curl","description":"No browser involved","status":"TODO","dueDate":"2026-12-10","createdAt":"2026-12-09T23:44:55.530508+01:00","changeCount":1}
```

After two `PUT` requests that changed the status, the history of the same task:

```
$ curl http://localhost:8080/api/tasks/5/events

[{"id":7,"event":"CREATED","status":"TODO","createdAt":"2026-12-09T23:44:55.530508+01:00"},
 {"id":8,"event":"UPDATED","status":"IN_PROGRESS","createdAt":"2026-12-09T23:45:20.806641+01:00"},
 {"id":9,"event":"UPDATED","status":"DONE","createdAt":"2026-12-09T23:45:20.83118+01:00"}]
```

The first entry carries exactly the timestamp of the task itself: both rows were inserted in one transaction.

Every error has the same shape:

```
{"status":400,"error":"Bad Request","message":"Validation failed","fieldErrors":{"title":"Title is required"}}
{"status":404,"error":"Not Found","message":"Task 999999 was not found","fieldErrors":{}}
```

- 400 – a validation rule is broken (with a message per field), the body is not readable JSON, the status is unknown, or an id or filter has a wrong type.
- 404 – no task with this id.
- 503 – the database cannot be reached.

The file [`backend/requests.http`](architecture-b-java-backend/backend/requests.http) contains all these requests, including the error cases, the history and two CORS preflight requests, ready to run from IntelliJ IDEA.

### Database of architecture B

Two related tables, created by [`schema.sql`](architecture-b-java-backend/backend/src/main/resources/schema.sql); the same statements run on H2 and on PostgreSQL.

- `backend_tasks` – one row per task. `CHECK` constraints repeat the validation of the Java code as a second line of defence.
- `backend_task_events` – the history: one row for the creation of a task and one for every change. The column `task_id` is a foreign key to `backend_tasks` with `ON DELETE CASCADE`, and it has an index.

The SQL statements are in [`TaskRepository.java`](architecture-b-java-backend/backend/src/main/java/com/example/taskmanager/TaskRepository.java); all values are passed as named parameters. Tasks are read with a `LEFT JOIN` on the history and a `GROUP BY`, so every task comes back with the number of its events, also a task that has none. `TaskService` writes a task and its history entry in one transaction (`@Transactional`).

What we measured on PostgreSQL 17 with these tables:

- An event for a task that does not exist is refused: `violates foreign key constraint "backend_task_events_task_id_fkey"`.
- Deleting a task through the API removed its three history entries with it.
- For every task the `created_at` of the task and of its `CREATED` entry were equal to the microsecond, because both were written in one transaction.
- With Row Level Security enabled and no policy, the owner of the tables read its 2 tasks and 3 history entries, while a second role with read and write privileges on both tables read 0 rows and its `INSERT` failed with `new row violates row-level security policy`.

### Database and API of architecture A

[`supabase/schema.sql`](architecture-a-supabase/supabase/schema.sql) creates the table `tasks` with a foreign key to the users of Supabase Auth (`user_id`, filled in by the database from the token), `CHECK` constraints for the title and the status, and four Row Level Security policies: a signed-in user can read, add, change and delete only their own rows; an anonymous caller matches no policy.

The API is generated by Supabase from the table. The adapter sends these requests, each with the `apikey` header (publishable key) and, after sign-in, `Authorization: Bearer <user token>`:

- `POST /auth/v1/signup`, `POST /auth/v1/token?grant_type=password`, `POST /auth/v1/logout` – sign up, sign in, sign out
- `GET /rest/v1/tasks?select=…&order=created_at.desc&status=eq.DONE` – list, with an optional filter
- `POST /rest/v1/tasks` – create; the body has no `user_id`
- `PATCH /rest/v1/tasks?id=eq.42` and `DELETE /rest/v1/tasks?id=eq.42` – change and delete

Answers of the generated API that we measured on our project:

- No `apikey` header: 401 `No API key found in request`. A wrong key: 401 `Invalid API key`.
- Publishable key only, read: 200 with an empty array. Publishable key only, insert: 401 with the PostgreSQL code 42501.
- A user token with a broken signature: 401, code `PGRST301`.
- An empty title or an unknown status: 400, code 23514, with the name of the violated `CHECK` constraint.
- An insert with the `user_id` of another user: 403, code 42501 (`new row violates row-level security policy`).
- A change or a delete of another user's task, or of a task that does not exist: 200 with an empty array. Nothing is changed, and it is not an error; the adapter turns the empty answer into a message.
- `PATCH` without a filter: 400 `UPDATE requires a WHERE clause`.
- A column that does not exist: 400, code `PGRST204`. A table that does not exist: 404, code `PGRST205`.
- A wrong password: 400 `Invalid login credentials`.
- A preflight request from any origin is answered with `Access-Control-Allow-Origin: *`.
- The access token is a JWT signed with ES256; it carries the role `authenticated` and is valid for 3600 seconds.

## Verification and deployment

### Automated tests

Architecture B has 23 API tests ([`TaskApiTests.java`](architecture-b-java-backend/backend/src/test/java/com/example/taskmanager/TaskApiTests.java)). They start the whole application with a real SQL database and send HTTP requests through every layer: create (5 tests), read and filter (6), update (2), delete (2), the history of a task (5), CORS preflight requests (2) and the info endpoint (1). Twelve of the 23 check that the API fails in the right way.

```
cd architecture-b-java-backend/backend
./gradlew test
```

Actual result: `tests: 23, failures: 0, errors: 0, skipped: 0`; the class takes about six seconds. The same command runs in GitHub Actions on every push that touches the backend ([workflow](.github/workflows/backend-tests.yml), [runs](https://github.com/vistula-team-project-73196/presentation-cloud-hosting-baas/actions/workflows/backend-tests.yml)).

One of the tests checks the transaction. It makes the second `INSERT` of `TaskService.create` fail, expects the answer 503 and then checks that no task was saved. We also removed `@Transactional` from the method once to see the test fail: without the annotation the half-saved task stays in the table.

By default the tests use H2. The same 23 tests also pass on a real PostgreSQL; we checked it with PostgreSQL 17 in Docker. To repeat it, start a database and point the tests to it:

```
docker run -d --name pg-test -e POSTGRES_PASSWORD=local-only -p 5433:5432 postgres:17
export SPRING_PROFILES_ACTIVE=postgres DB_URL=jdbc:postgresql://localhost:5433/postgres DB_USER=postgres DB_PASSWORD=local-only
./gradlew cleanTest test
```

On Windows set the four variables with `$env:NAME = "value"` and run `gradlew.bat cleanTest test`. In our check the application connected as an ordinary database role, not as a superuser.

Architecture A has no backend code of ours, but its policies are code. [`tests/policies.test.mjs`](architecture-a-supabase/tests/policies.test.mjs) calls the real project as a browser would, with two freshly signed-up users, and checks that each user can reach only their own rows, that an anonymous caller reaches nothing and that the database rejects invalid tasks.

```
node --test architecture-a-supabase/tests/policies.test.mjs
```

Actual result against our project: `tests 11, pass 11, fail 0`, in about two and a half seconds. The tests need "Confirm email" to be switched off. Supabase refuses sign-ups with `example.com` addresses (`email_address_invalid`), so the tests use a disposable-mail domain; set `TEST_EMAIL_DOMAIN` to use another one.

### Manual scenario

1. Start architecture B as described above and open http://localhost:5502.
2. Add three tasks, one of them with a due date. Each appears at the top of the list.
3. Change the status of one task to done: it is crossed out. Set the filter to done: only this task is shown.
4. Reload the page: the tasks are still there, because they come from the backend.
5. Open http://localhost:8080/api/tasks/1/events: the history of the first task, one entry for its creation and one for every change.
6. Delete a task.
7. Press the four buttons of the error handling demo and read the answers of the server in the message bar: 400 with a field message, 400, 404, 400.
8. Look at the request log at the bottom of the page: every action above is one request to `http://localhost:8080/api/tasks`, followed by a `GET` that reloads the list.
9. Serve the same frontend on another port (`node tools/static-server.mjs architecture-b-java-backend/frontend 5599`) and open http://localhost:5599: the page reports that the backend gave no answer, and the console of the browser shows that CORS blocked the request, because this origin is not in `APP_CORS_ALLOWED_ORIGINS`.
10. Repeat steps 2 to 8 (without step 5) with architecture A on http://localhost:5501 after signing up. The request log now shows requests to the Supabase project. Sign up as a second user in a private window: the list is empty, because each user sees only their own rows.

The same two pages run as a hosted demo at https://vistula-team-project-73196.github.io/presentation-cloud-hosting-baas/. There the page of architecture B calls the backend on Render, and its first request after a pause can take about a minute.

### Deployment

- **Frontends – GitHub Pages.** The workflow [`pages.yml`](.github/workflows/pages.yml) publishes both frontends after every push to `main` that touches them: architecture A under `/a/`, architecture B under `/b/`, and a start page with two links. One-time setup: repository Settings → Pages → Source: GitHub Actions. With the source "Deploy from a branch" GitHub publishes the README over the site.
- **Architecture A – Supabase.** Nothing is deployed: `schema.sql` was run once in the SQL Editor of the project.
- **Backend – Render.** The backend runs as a web service on Render, built from the [`Dockerfile`](architecture-b-java-backend/backend/Dockerfile) (root directory `architecture-b-java-backend/backend`). Render rebuilds and restarts it after every push to `main`. The platform supplies `PORT`; we set `APP_CORS_ALLOWED_ORIGINS=https://vistula-team-project-73196.github.io`. Nothing secret is in the repository or in the image.

Checked from outside after the deployment: `GET /api/info` answers 200 over HTTPS; a preflight request with the origin of our GitHub Pages site is answered with 200 and `Access-Control-Allow-Origin`; a preflight request from another origin is answered with 403.

To connect the hosted backend to PostgreSQL, set `SPRING_PROFILES_ACTIVE=postgres`, `DB_URL`, `DB_USER` and `DB_PASSWORD` in the settings of the web service. The password then exists only there.

To build and run the image locally:

```
cd architecture-b-java-backend/backend
docker build -t task-manager-backend .
docker run -p 8080:8080 -e APP_CORS_ALLOWED_ORIGINS=http://localhost:5502 task-manager-backend
```

### Measurements

Counted in this repository and timed from one laptop in Warsaw on 9 and 10 December 2026. They describe our project, not the platforms in general.

- Code of our own beyond the shared page: architecture A 293 lines (`schema.sql` 47, `api.js` 233, `config.js` 13); architecture B 700 lines (13 Java classes 521, two SQL files 30, two property files 24, `api.js` 112, `config.js` 13). The shared page is 413 lines and identical in both.
- Tests: 11 policy tests for A (167 lines), 23 API tests for B (one class).
- Downloaded by the browser from GitHub Pages: 20 713 bytes for A, 16 340 bytes for B, five files each.
- Response time with a new HTTPS connection for every request, median of seven: GitHub Pages 0.12 s, Supabase REST 0.19 s (0.10 to 0.58 s), Supabase Auth 0.11 s, the backend on Render 0.10 s.
- The first request to the backend after about 16 minutes without traffic: 64 seconds (the free plan had stopped the container). The five requests after it: 0.17 to 0.27 s.
- Start of the backend from the jar on the laptop: 2.6 seconds.

### Screenshots

The screenshots in [`doc/screenshots/`](doc/screenshots/) were taken from the running applications and are the ones used on the slides.

Architecture A (files that start with `a-`):

- [`a-03-anna-top.png`](doc/screenshots/a-03-anna-top.png) – the page of a signed-in user with three tasks
- [`a-05-anna-log.png`](doc/screenshots/a-05-anna-log.png) – the request log: sign-up, then requests to the generated REST API
- [`a-09-ben-tasks.png`](doc/screenshots/a-09-ben-tasks.png) and [`a-21-anna-again.png`](doc/screenshots/a-21-anna-again.png) – two users, each with their own rows
- [`a-11-error-message.png`](doc/screenshots/a-11-error-message.png) to [`a-14-error-message.png`](doc/screenshots/a-14-error-message.png) – the four error demos

Architecture B (files that start with `b-`):

- [`b-02-page.png`](doc/screenshots/b-02-page.png) – the whole page with tasks and the request log
- [`b-05-log-crud.png`](doc/screenshots/b-05-log-crud.png) – the request log after creating and changing tasks
- [`b-11-error-message.png`](doc/screenshots/b-11-error-message.png) to [`b-14-error-message.png`](doc/screenshots/b-14-error-message.png) – the four error demos
- [`b-20-cors-page.png`](doc/screenshots/b-20-cors-page.png) – the same frontend opened from an origin that the backend does not allow

[`cmp-log-a.png`](doc/screenshots/cmp-log-a.png) and [`cmp-log-b.png`](doc/screenshots/cmp-log-b.png) show the same two clicks in both request logs.

## References

Official documentation:

- Supabase Docs – REST API: https://supabase.com/docs/guides/api
- Supabase Docs – API keys: https://supabase.com/docs/guides/api/api-keys
- Supabase Docs – Row Level Security: https://supabase.com/docs/guides/database/postgres/row-level-security
- PostgREST documentation: https://docs.postgrest.org/
- PostgreSQL – Row Security Policies: https://www.postgresql.org/docs/current/ddl-rowsecurity.html
- GitHub Pages documentation: https://docs.github.com/en/pages
- MDN – Cross-Origin Resource Sharing (CORS): https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS
- MDN – Transport Layer Security: https://developer.mozilla.org/en-US/docs/Web/Security/Transport_Layer_Security
- Let's Encrypt – How it works: https://letsencrypt.org/how-it-works/
- Spring Framework – CORS: https://docs.spring.io/spring-framework/reference/web/webmvc-cors.html
- The Twelve-Factor App – Config: https://12factor.net/config

Course material:

- Presentation Topics, topic A07: https://vistula.devlabs.pl/grading/?doc=presentation-topics
- Presentation Repository Guide: https://vistula.devlabs.pl/grading/?doc=presentation-repository-guide
