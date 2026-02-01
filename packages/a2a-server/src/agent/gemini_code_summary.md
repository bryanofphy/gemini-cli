# A2A Agent - Technical Summary

**Target Audience:** Senior Software Engineer

## Architectural Role
`packages/a2a-server/src/agent` adapts the core Gemini agent for the "Agent-to-Agent" (A2A) server context. It wraps the core `Scheduler` and `GeminiChat` in an executor service that can be invoked via HTTP requests.

## Key Components
-   `executor.ts`: The main service that receives a task description, spins up an agent, and returns the result.

## Dependencies
-   `@google/gemini-cli-core`: The actual agent implementation.
