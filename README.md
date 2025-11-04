# City Safari Travel Guide

Discover cities fast with AI‑assisted destination reports, live context, and a clean, responsive UI. This monorepo contains a Spring Boot backend and a React + Vite + Tailwind frontend.

- Backend: `city-safari-backend/` (Java 17, Spring Boot 3)
- Frontend: `city-safari-frontend/` (React 18, Vite, Tailwind)
- Docs: `docs/` (Architecture, UML, Implementation, Experimental Results, Future Scope, References)

## What it does

City Safari composes a destination report for a given city (optionally from an origin), returning a structured payload with sections your users can act on quickly:

- Transport options (when an origin is provided)
- Getting around (local transit tips)
- Must‑visit places (highlights with ratings and notes)
- Local food (luxury and budget‑friendly picks)
- Hotels (luxury and budget‑friendly options)
- Weather (current and short forecast)
- Events (high‑level upcoming activities)
- Travel tips (practical pointers)

The frontend presents these sections with sticky tabs, smooth in‑page navigation, a sky/blue theme, and deep links to Google Maps for routes.

## Key features

- AI‑assisted content composition (Gemini) returned as a normalized DTO
- Optional caching for faster repeat requests (DB‑backed cache)
- Search history endpoints and client‑side history UX
- City autocomplete, quick actions, and route deep links
- Glassy sticky navbar with Home/About/Services scrolling

## Architecture at a glance

- React SPA talks only to the Spring Boot API over JSON
- Composition pipeline merges AI sections and live context, then caches
- MySQL stores users, preferences, search history, and cached reports
- Designed for clean extensibility (more providers, richer personalization)

See `docs/architecture.md` for diagrams and `docs/implementation.md` for a narrative walkthrough. UML diagrams are included.

## Prerequisites

- Java 17+
- Maven 3.8+
- Node.js 18+ and npm
- MySQL 8.0+ (or compatible)

## Quick start

1) Backend — configure, provision DB, run

- Create your database and tables (optional but recommended):
  - Run `city-safari-backend/database/schema.sql` in your MySQL instance.
- Set environment variables (recommended) in your shell or IDE run config:
  - `GEMINI_API_KEY` — your Gemini API key
  - `DB_URL` — e.g. `jdbc:mysql://localhost:3306/citysafari_db?useSSL=false&serverTimezone=UTC&allowPublicKeyRetrieval=true`
  - `DB_USERNAME` — e.g. `root`
  - `DB_PASSWORD` — your MySQL password
- Start the API (runs on port 8080 by default):

```bash
cd city-safari-backend
mvn spring-boot:run
```

2) Frontend — install and run dev server

```bash
cd city-safari-frontend
npm install
npm run dev
# Vite serves on http://localhost:5173 by default
```

Open http://localhost:5173 and generate a report.

Note: CORS origins are configured in `city-safari-backend/src/main/resources/application.properties` via `cors.allowed-origins`. Update if needed (e.g., when using a different port/host).

## Configuration

Backend configuration (with safe environment overrides):

- `server.port=8080`
- `gemini.api.key=${GEMINI_API_KEY:...}` (environment variable strongly recommended)
- `gemini.api.url=https://generativelanguage.googleapis.com/v1beta/models/gemini-2.0-flash:generateContent`
- `cors.allowed-origins=http://localhost:3000,http://localhost:5173`
- `spring.datasource.*` (use `DB_URL`, `DB_USERNAME`, `DB_PASSWORD` to override)

Database schema lives in `city-safari-backend/database/schema.sql`.

## API (quick reference)

Base URL: `http://localhost:8080/api`

- GET `/report`
  - Params: `city` (required), `fromCity` (optional), `userId` (optional)
  - Returns: DestinationReport DTO (transport, gettingAround, places, food, hotels, tips, weather, events)
- GET `/history`
  - Params: `userId` (required)
  - Returns: recent searches for the user
- DELETE `/history/{id}`
  - Deletes one history item by id
- DELETE `/history?userId=...`
  - Clears all history for the user

Note: Weather in the current code path is composed via AI; external provider hooks are designed for future enhancement.

## Project structure

```
city-safari-backend/
  pom.xml
  database/schema.sql
  src/main/java/com/citysafari/
    controller/ (TravelController, AuthController)
    service/ (GeminiService, UserService)
    repository/ (UserRepository, SearchHistoryRepository, TravelReportCacheRepository, ...)
    entity/ (User, SearchHistory, TravelReportCache, ...)
  src/main/resources/application.properties
city-safari-frontend/
  package.json
  src/ (App.jsx, components/...)
Docs/
  architecture.md, implementation.md, experimental-results.md, future-scope.md, references.md, conclusion.md
```

## Scripts

- Backend: `mvn spring-boot:run` (dev)
- Frontend: `npm run dev` (dev), `npm run build` (prod), `npm run preview` (serve build)

## Security and secrets

- Do not hardcode API keys. Prefer environment variables (`GEMINI_API_KEY`, `DB_URL`, `DB_USERNAME`, `DB_PASSWORD`).
- Update `cors.allowed-origins` to trusted origins only.

## Roadmap (high level)

- Integrate live geocoding + weather provider into the composition flow
- Personalized itineraries, richer ranking, and improved cache freshness policies
- Expanded data sources (Places/Events/Transit) and collaborative features

## Documentation

- Architecture: `docs/architecture.md`
- Implementation: `docs/implementation.md`
- Experimental Results & Analysis: `docs/experimental-results.md`
- Future Scope: `docs/future-scope.md`
- References: `docs/references.md`
- Conclusion: `docs/conclusion.md`

## License

This project currently does not include a license. If you plan to open-source it, consider adding one (e.g., MIT).
