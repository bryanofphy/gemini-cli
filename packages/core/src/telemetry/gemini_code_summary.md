# Core Telemetry - Technical Summary

**Target Audience:** Senior Software Engineer

## Architectural Role
`packages/core/src/telemetry` provides the observability layer for the application. It handles logging, metrics collection, and distributed tracing to help diagnose issues and understand user behavior (privacy-preserving).

## Design Patterns
-   **Adapter**: Wraps OpenTelemetry (OTLP) to provide a simplified, project-specific API.
-   **Buffering/Batching**: Telemetry events are often batched to reduce I/O overhead.
-   **Privacy Filter**: Critical component that scrubs sensitive data (PII, file contents) before any data leaves the local machine.

## Critical Data Flow
1.  **Instrumentation**: Code calls `logEvent()` or `startSpan()`.
2.  **Processing**: The event is passed through privacy filters.
3.  **Export**:
    -   **Local**: Written to a local log file (debug mode).
    -   **Remote**: Sent to a collection endpoint (Google Cloud Logging/Monitoring) if user opted-in.

## Key Components
-   `index.ts`: Main entry point for recording events.
-   `privacy.ts`: Logic for stripping PII.
-   `logger.ts`: Structured logging implementation.

## Dependencies
-   `@opentelemetry/api`: The industry standard for observability.
-   `@google-cloud/logging`: Exporters for GCP.
