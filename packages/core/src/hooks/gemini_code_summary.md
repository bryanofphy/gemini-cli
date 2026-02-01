# Core Hooks - Technical Summary

**Target Audience:** Senior Software Engineer

## Architectural Role
`packages/core/src/hooks` implements an event-driven extensibility framework. It allows different parts of the system (or external plugins) to listen for and intercept key lifecycle events, such as "Session Start", "Before Tool Execution", or "After Model Response".

## Design Patterns
-   **Observer Pattern**: Listeners subscribe to specific event types.
-   **Chain of Responsibility / Middleware**: Hooks can block or modify the flow (e.g., a hook could block a tool execution or inject extra context into the prompt).
-   **Plugin System**: Enables features like "Context Compression" or "Telemetry" to be implemented as decoupled modules.

## Critical Data Flow
1.  **Registration**: Hook implementations register with `HookRegistry`.
2.  **Event Firing**: Core components (like `GeminiChat` or `Scheduler`) call `fireEvent(event)`.
3.  **Execution**: The `HookSystem` iterates through registered hooks.
4.  **Effect**: Hooks can return:
    -   `NoAction`: Continue as normal.
    -   `Stop`: Halt the current operation.
    -   `Context`: Add new information to the system.

## Key Components
-   `index.ts`: Entry point for the hook system.
-   `types.ts`: Definitions of all available hook events (`PRE_TOOL_EXECUTION`, `POST_MODEL_RESPONSE`, etc.).
-   `hook-registry.ts`: Manages the list of active hooks.

## Dependencies
-   None external; this is a pure internal framework.
