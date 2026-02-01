# Gemini CLI A2A Server - Technical Summary

**Target Audience:** Senior Software Engineer

## Architectural Role
`packages/a2a-server` acts as the server-side component for Agent-to-Agent (A2A) communication. It exposes an HTTP API that allows external agents or services to interact with the Gemini CLI's agent capabilities, effectively exposing the CLI's intelligence as a service.

## Design Patterns
-   **REST API**: Uses Express.js to provide HTTP endpoints.
-   **Service Layer**: `executor.ts` likely encapsulates the logic for invoking agents, separating HTTP concerns from business logic.
-   **Middleware**: Uses standard Express middleware patterns.

## Critical Data Flow
1.  **Request**: HTTP request arrives at `src/http/server.ts` -> `src/http/app.ts`.
2.  **Routing**: Express routes the request to the appropriate handler.
3.  **Execution**: The handler delegates to `src/agent/executor.ts`.
4.  **Agent Invocation**: The executor interacts with `@google/gemini-cli-core` to run an agent task.
5.  **Response**: Results are serialized and returned via HTTP.

## Key Components
-   `src/http/server.ts`: The HTTP server entry point.
-   `src/http/app.ts`: Express application setup and route definitions.
-   `src/agent/executor.ts`: Service responsible for executing agent commands/tasks.
-   `src/persistence`: Likely handles storage of task states or logs (using `@google-cloud/storage` or local FS).

## Dependencies
-   `express`: Web server framework.
-   `@a2a-js/sdk`: SDK for the Agent-to-Agent protocol.
-   `@google/gemini-cli-core`: To reuse core agent logic.
-   `winston`: Logging.
