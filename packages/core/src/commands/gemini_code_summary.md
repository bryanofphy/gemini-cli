# Core Commands - Technical Summary

**Target Audience:** Senior Software Engineer

## Architectural Role
`packages/core/src/commands` contains the business logic for specific CLI commands (like `/init`, `/restore`, `/memory`). While the *routing* of these commands happens in the UI layer, the *execution logic* resides here to remain UI-agnostic.

## Design Patterns
-   **Command Pattern**: Each file typically exports a function handling a specific command.
-   **Separation of Concerns**: Decouples "what the command does" (Core) from "how the command is invoked" (CLI/Yargs).

## Critical Data Flow
1.  **Invocation**: User types `/init` in the CLI.
2.  **Routing**: The CLI package detects the slash command and calls the corresponding function here.
3.  **Execution**: The function performs actions (e.g., writing a config file, clearing memory).
4.  **Feedback**: Returns success/failure status to the UI.

## Key Components
-   `init.ts`: Logic for scaffolding a new project or config.
-   `memory.ts`: Logic for managing the agent's long-term memory.
-   `restore.ts`: Logic for restoring a chat session from history.

## Dependencies
-   `packages/core/src/config`: To modify settings.
-   `packages/core/src/services`: To interact with the file system.
