# MindNest AI — Student Wellness

A private student-wellness application built with React, TypeScript, Tailwind CSS, and Vite, backed by Java 21, Spring Boot, Spring Security, JPA, Flyway, and a MySQL-compatible database. The app offers mood tracking and reflections, an informal stress self-reflection, supportive chat, wellness activities and timers, personal analytics, account settings, and region-specific support links.

MindNest is a supportive wellness tool. It does not diagnose, treat, or replace professional care. It is not monitored as an emergency service.

## Requirements

- Node.js 22 or later and pnpm 11.25.0 (`corepack enable` can install the pinned pnpm release).
- Java 21. The included Maven wrapper at `backend/mvnw` downloads the pinned Maven 3.9.9 release; no system Maven install is required.
- MySQL 8-compatible database for durable multi-user use. Local development can run without a database by using the included file-backed H2 database in MySQL compatibility mode; this is a local convenience, not the production storage engine.

## Run locally

1. Copy `.env.example` to `.env` if you need local environment values. Never commit real secrets. The root `.env` file is not automatically loaded by Spring Boot or Vite; either export variables in your shell or load it explicitly in each terminal as shown below.
2. In a backend terminal, run `cd backend`; if using the root `.env`, load it with `set -a; . ../.env; set +a` (only when that file exists), then run `./mvnw spring-boot:run`. By default the backend uses local H2 at `backend/data/mindnest` and listens on port 8080. To use MySQL, provide a server-side DSN such as `DATABASE_URL=mysql://USER:PASSWORD@HOST:3306/mindnest?sslMode=REQUIRED`, or set `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME`, and `SPRING_DATASOURCE_PASSWORD`. Flyway applies the committed migration on startup.
3. In a frontend terminal at the repository root, load optional variables with `if [ -f .env ]; then set -a; . ./.env; set +a; fi`, then run `pnpm install` and `pnpm dev` to start Vite on port 3000. Browser requests to `/api` are proxied to `http://127.0.0.1:8080`.
4. Create an account from the landing page. Registration requires a name, email, and password of at least eight characters; college is optional.

For a direct local API check, `GET http://localhost:8080/api/health` returns service health. The complete API reference appears below. The frontend API client uses relative `/api` requests so Preview and production do not depend on internal server hostnames.

## Managed Preview and deployment

The project uses the managed MySQL-compatible database when `DATABASE_URL` is provided. The schema is applied by Flyway and persists independently of container restarts. The application is configured for HTTPS-secure `HttpOnly` session cookies in Preview/production and a separate plain-HTTP local profile. Preview development runs Vite and Spring Boot as separate managed processes; the frontend proxy keeps requests same-origin in the browser. For a production image, the multi-stage `Dockerfile` builds the frontend and Spring API together, serves the static assets through Spring Boot on `PORT` (3000 by default), and exposes the unauthenticated `GET /api/health` readiness endpoint.

No production deployment credentials are committed. Do not publish a version until database configuration, privacy policy, contact details, and support coverage have been reviewed for the intended audience.

## AI assistant and safety

If the runtime supplies `MANUS_API_URL` and `MANUS_API_KEY`, the server can call the managed chat-completions service; the API key is never sent to the browser. Each live assistant response may consume project AI credits. If the service is absent or unavailable, the chatbot returns a clearly labeled rule-based fallback. Urgent-risk keyword handling returns immediate-contact guidance and support options; this automated safeguard is not a substitute for human help and may not identify every crisis.

The support page starts without a selected location. Its current entries link to official sources for India (Tele-MANAS), the United States (988 Lifeline), and England/UK listening support. Contact details are region-specific; expand only after verifying a source for the location. If someone is in immediate danger, contact the emergency service where they are.

## REST API reference

| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/api/auth/register` | Create a student account and start an authenticated session |
| POST | `/api/auth/login` | Sign in |
| GET | `/api/auth/me` | Current authenticated account |
| POST | `/api/auth/logout` | Clear the session |
| GET / PUT | `/api/users/profile` | Read or update name and college |
| PUT | `/api/users/change-password` | Change password after verifying current password |
| GET / PUT | `/api/users/settings` | Read or update privacy/reminder preferences |
| GET | `/api/users/export` | Download a basic account summary |
| POST / GET | `/api/moods` | Create or list mood entries |
| GET / PUT / DELETE | `/api/moods/{id}` | Read, update, or delete an owned mood entry |
| POST / GET | `/api/stress-assessments` | Submit or list informal self-reflections |
| GET | `/api/stress-assessments/{id}` | Read an owned assessment |
| POST | `/api/chatbot/message` | Save a message and return a supportive reply |
| GET / DELETE | `/api/chatbot/history` | Read or clear the authenticated student's history |
| GET | `/api/activities` | Read the wellness activity catalog |
| POST | `/api/activities/complete` | Record an activity completion |
| GET | `/api/activities/history` | Read owned activity history |
| GET | `/api/analytics/weekly`, `/api/analytics/monthly` | Read owned mood and assessment data for a date range |
| GET | `/api/analytics/mood-distribution?range=week|mont|all` | Read owned mood frequency for the selected range (default: all) |
| GET | `/api/dashboard` | Read the signed-in student's dashboard summary |
| GET | `/api/support/resources` | Read the verified, region-scoped support directory |
| GET | `/api/health` | Liveness/readiness response |

The endpoints that read or change personal records require an authenticated session. IDs supplied by the browser are always rechecked against the authenticated account. CSRF protection is enabled for state-changing requests.

## Data and privacy notes

Flyway migration `V1__create_wellness_schema.sql` creates normalized user, mood, assessment, chatbot, activity, and settings tables with foreign keys and owner/date indexes. Passwords are BCrypt-hashed. Private API responses are intended for the signed-in student; journal and chatbot content are not exposed to other accounts. The sample notification setting records a preference only; the app does not send notifications.

Before any public launch, publish a reviewed privacy policy and support contact, determine data retention and deletion practices, verify the full support directory for intended countries, configure production database and AI settings, and perform security review. This project is not represented as a clinical system.
