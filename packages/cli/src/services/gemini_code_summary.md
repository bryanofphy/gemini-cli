# CLI Services - Technical Summary

**Target Audience:** Senior Software Engineer

## Architectural Role
`packages/cli/src/services` contains services that are specific to the CLI's operation, such as command discovery and prompt processing. These services sit between the raw UI and the backend logic.

## Design Patterns
-   **Service Layer**: Encapsulates business logic that doesn't belong in the UI components or the generic `core` package.
-   **Plugin/Loader**: `CommandService` and `ExtensionService` manage dynamic content.

## Key Components
-   `commandService.ts`: Registry and dispatcher for CLI slash commands.
-   `prompt-processors/`: Logic to pre-process user input (e.g., handling specific formatting or macros) before sending to the agent.

## Dependencies
-   `packages/cli/src/commands`: The commands managed by the service.
