# CLI Core - Technical Summary

**Target Audience:** Senior Software Engineer

## Architectural Role
`packages/cli/src/core` contains the fundamental initialization and lifecycle logic for the CLI application. It bootstraps the environment, initializes the agent runtime from `packages/core`, and sets up global services.

## Design Patterns
-   **Bootstrapper**: `initializer.ts` is responsible for the "startup sequence" (logging, config, services).
-   **Factory**: Creates the `GeminiChat` and `ContentGenerator` instances used by the UI.

## Critical Data Flow
1.  **Entry**: `gemini.tsx` calls `initializeApp`.
2.  **Setup**:
    -   Initialize Logging.
    -   Load Config.
    -   Setup Auth.
    -   Create Agent Runtime.
3.  **Return**: Returns the initialized `Config` object to the UI.

## Key Components
-   `initializer.ts`: Main startup logic.
-   `logging.ts`: CLI-specific logging setup.

## Dependencies
-   `packages/core`: The runtime being initialized.
