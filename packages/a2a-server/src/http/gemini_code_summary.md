# A2A HTTP - Technical Summary

**Target Audience:** Senior Software Engineer

## Architectural Role
`packages/a2a-server/src/http` contains the web server implementation. It handles request parsing, authentication (if any), routing, and response formatting for the A2A API.

## Key Components
-   `server.ts`: Entry point for the Node.js HTTP server.
-   `app.ts`: Express application setup (middleware, routes).
-   `endpoints.ts`: Definition of API handlers (e.g., `POST /task`).

## Dependencies
-   `express`: Web framework.
