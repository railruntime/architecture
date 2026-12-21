# ADR 0002 — Local server and roster

**Accepted by the founder.** Implementation and performance remain unverified.

## Context

The first demo needs a persistent roster on a home server with no internet access after installation. Later, device sessions, telemetry and simulated time should continue while all browsers are closed.

## Options considered

- Python, FastAPI and SQLite would simplify the first installation. We prefer to start with PostgreSQL so future concurrent writers can use the same database from the outset.
- A TypeScript backend would share a language with the UI. We chose Go for its concurrency model and ability to ship the application and compiled UI in one executable. No benchmark ruled out Node.js.

## Decision

Use one modular Go application with PostgreSQL. Build the React interface in TypeScript with Vite and serve the compiled assets from Go. Deploy the application and database as two Docker Compose services. Describe the REST API in OpenAPI. Introduce WebSockets when a live view needs them.

## Consequences

The build needs Go and JavaScript tooling. The deployed application needs no Node.js process. PostgreSQL adds a service to configure, migrate, back up and restore. Keep the API contract in the server repository so frontend and backend changes can be reviewed together.

Device connections and simulation belong to server modules with lifetimes independent of browser requests. Physical stops and communication-loss handling stay embedded. No separate worker or broker is required for the roster.

## Validation

Run the [roster demo](https://github.com/railruntime/server/blob/main/ROADMAP.md) offline. Verify stable IDs across process restarts, container replacement and backup restoration. Before introducing telemetry, measure request latency and processing backlog with representative device traffic.
