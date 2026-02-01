# CLI Commands - Technical Summary

**Target Audience:** Senior Software Engineer

## Architectural Role
`packages/cli/src/commands` defines the available commands within the interactive CLI session (e.g., `/help`, `/clear`). It bridges the user's intent (typed command) with the underlying business logic.

## Design Patterns
-   **Command Pattern**: Each directory/file represents a specific command handler.
-   **Extensibility**: Supports dynamic loading of commands from extensions or skills.

## Critical Data Flow
1.  **Input**: User types a slash command (e.g., `/hooks list`).
2.  **Parsing**: The input is parsed by the UI layer and routed to the `CommandService`.
3.  **Dispatch**: The service locates the handler in this directory.
4.  **Execution**: The handler executes the logic (often calling into `core`).
5.  **Output**: Results are returned to be displayed in the UI.

## Key Components
-   `extensions/`: Logic for managing CLI extensions (install, list, remove).
-   `mcp/`: Logic for managing MCP servers.
-   `skills/`: Logic for managing agent skills.
-   `hooks/`: Logic for inspecting hooks.

## Dependencies
-   `packages/cli/src/services`: For command registration.
-   `packages/core`: For the actual business logic of the commands.
