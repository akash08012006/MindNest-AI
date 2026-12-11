# MindNest AI — implementation and design plan

## Product scope and architecture

Build a responsive full-stack student wellness web application with a React + TypeScript + Tailwind frontend and a Java 21 Spring Boot REST backend. Use React Router, Axios, Recharts, and Lucide React as requested. The backend will use Spring Web, Security, Validation, Spring Data JPA/Hibernate, BCrypt, Flyway migrations, and the managed MySQL-compatible database through `DATABASE_URL`. Include a Maven wrapper so the project is buildable without a system Maven install. Keep frontend and backend in separate `frontend/` and `backend/` trees; Docker will build the Vite frontend and copy its static output into the Spring Boot application for a single-port production container. Preview development will run Vite on port 3000 and the API on its own declared runtime port, with a relative `/api` proxy.

Use student-owned email/password registration because it is specifically required in the brief. Passwords are BCrypt-hashed; authenticated server sessions use an HttpOnly application cookie, with HTTPS Preview cookie settings separated from plain-HTTP local development. All private queries derive the owner from the authenticated principal; no client-supplied user ID grants access. The account, mood, stress, journal/reflection, chat, activity, and privacy records are persisted in relational tables with foreign keys, indexes, and Flyway migrations. Never seed fabricated personal histories or show sample analytics as real data.

The chatbot calls the managed server-side LLM endpoint (`MANUS_API_URL` / `MANUS_API_KEY`) when available, never exposing credentials to the browser; each live response can consume project AI credits. If those credentials are unavailable, a clearly labeled rule-based fallback remains usable. Both paths use supportive, non-diagnostic language and a high-risk response that urges immediate contact with emergency services or a trusted person. Persist conversations by authenticated user and provide clear-history controls. Crisis/resource content will use only verified official sources; where the user's location is unknown, show general immediate-danger guidance and direct them to location-specific official resources rather than guessing numbers.

## Application routes and modules

Public routes: `/` (landing page), `/login`, and `/register`. Protected routes: `/app` (personal dashboard), `/app/chat`, `/app/moods`, `/app/stress`, `/app/activities`, `/app/analytics`, `/app/profile`, `/app/settings`, and `/app/support`. Keep `public/manus-routes.json` synchronized with this complete route list. Use a shared responsive application shell and sidebar on wider screens, compact navigation on mobile, and clear loading, error, success, and empty states.

The dashboard summarizes only the signed-in student's saved mood and assessment records, recent reflections, and activity suggestions. Mood tracking supports the six specified moods, optional reasons/reflections, and create/edit/delete/history actions. The stress self-reflection asks the seven specified questions, calculates and explains a transparent informal score and suggestions, and explicitly says it is not validated or diagnostic. Analytics include weekly and monthly views, mood distribution/frequency, and assessment history from actual records only; missing data gets an honest empty state. Activities include working 4-4-4-4 box breathing, adjustable relaxation, 5-4-3-2-1 grounding, a controllable 25/5 study timer, sleep tips, and guided mindfulness. Profile/settings include validated profile and password changes, privacy/data-management information, and logout. Support includes immediate-danger guidance, a trusted-person prompt, and verified official resources.

## Project structure

```text
frontend/
  src/{app,components,context,pages,services,types,utils}/
  public/manus-routes.json
backend/
  src/main/java/com/mindnest/{config,controller,dto,entity,exception,repository,security,service}/
  src/main/resources/{db/migration,static}/
  src/test/java/com/mindnest/
  mvnw, pom.xml
Dockerfile
.env.example
README.md
plan.md
TODO.md
```

Controllers define validated REST contracts; services hold ownership, scoring, chat-safety, and domain rules; repositories scope reads/writes by authenticated user; DTOs prevent entity/password leakage. API groups cover auth, profile, moods, stress assessments, chatbot/history, activity catalog/completions, analytics, and support. Standardized safe errors and CORS are configured for the frontend origin. Private API responses use `Cache-Control: no-store`.

## Design direction

Style options (planning priors): **Quiet editorial sanctuary** (0.07); **Playful campus companion** (0.05); **Clinical glass dashboard** (0.03). Choose **Quiet editorial sanctuary**: a composed, humane SaaS experience with generous whitespace and a softly structured dashboard, avoiding both clinical severity and childish gamification.

- **Design Movement:** Contemporary editorial wellness, with quiet Swiss-grid discipline softened by organic forms.
- **Core Principles:** Calm before clever; private by default; small actions over streak pressure; clarity without clinical claims.
- **Color Philosophy:** Warm off-white and soft lavender create safety and openness; muted blue supports focus; deep ink keeps text legible. Ownable signature brand color: **Nest Violet `#7766C7`**.
- **Layout Paradigm:** A narrow persistent rail anchors desktop tools; content opens into an asymmetric “daily note” area with a compact insights column. On mobile, the rail becomes a bottom navigation and cards become a readable single flow.
- **Signature Elements:** A simple nest/leaf line-mark; small “breathing-space” lavender panels; thin dotted progress arcs for exercises, used sparingly.
- **Interaction Philosophy:** Low-pressure actions with clear save states, reversible edits, visible privacy cues, and reduced-motion-aware transitions. Never use streaks, guilt language, or urgent-feeling motion for ordinary wellness tasks.
- **Animation:** Short opacity/position transitions (120–180 ms), gentle breathing-phase expansion for the breathing timer, and no looping decorative motion outside an active exercise. Respect `prefers-reduced-motion`.
- **Typography System:** “DM Sans” for interface and headings, paired with “Lora” sparingly for reflective pull quotes; clear 12/14/16/24/32 px scale with high contrast and readable line length.
- **Brand Essence:** A private, practical wellness companion for college students who need supportive routines without diagnosis or judgment. Personality: **grounded, warm, trustworthy**.
- **Brand Voice:** Headlines are reassuring and direct; CTAs are specific and low-pressure. Examples: “Your mind matters. Your wellness comes first.” and “Take a small pause.”
- **Wordmark & Logo:** Custom nest/leaf outline assembled from two rounded strokes beside a compact “MindNest” wordmark; “AI” is a small secondary label, never the visual headline.

## Build and delivery workflow

After approval, create `TODO.md` with complete outcome criteria from the supplied brief, then configure TypeScript diagnostics before application code. Implement database migrations and Java entities/services/controllers/security first, build the responsive React pages and typed Axios API client, then connect each module to the real REST API. Add the LLM-backed chat and explicit fallback, safety messaging, and verified support links. Configure the managed Preview commands and runtime routes; document MySQL environment setup, local frontend/backend startup, container build, API endpoints, authentication, privacy, and AI-credit behavior in `README.md` and `.env.example`. Run frontend type/lint/build checks and backend tests/package checks, resolve actionable failures, and inspect route manifest plus migration/schema consistency. Save the finished implementation as a checkpoint on the canonical `main` remote. Do not publish without the user's separate instruction.

## Constraints and assumptions

The managed database is an empty MySQL-compatible database shared by development and any later publication; migrations will be additive and repeatable, and no destructive database operation is planned. No external AI key is required for the managed LLM; its calls may consume project credits. The user did not specify a country for helplines, so the support experience will not infer location or invent contact numbers. The hosted Preview is a development experience; the source project and container build retain the specified Java/Spring/MySQL stack.
