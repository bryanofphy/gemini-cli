# Core Services - Technical Summary

**Target Audience:** Senior Software Engineer

## Architectural Role
`packages/core/src/services` provides shared, stateful infrastructure components that are used across the application. These services abstract complex subsystems like the file system, git operations, or session context management.

## Design Patterns
-   **Singleton/Service Locator**: Services are typically instantiated once and shared (injected) into agents or tools.
-   **Facade**: Provide simplified APIs over complex operations (e.g., `GitService` abstracts raw git commands).

## Critical Data Flow
-   **FileSystemService**: Centralizes file I/O, enabling features like "Shadow File System" for dry runs or sandboxing.
-   **GitService**: Handles repository discovery, diffing, and commit history analysis.
-   **ContextManager**: Manages the "working memory" of files the user is currently focused on.

## Key Components
-   `fileSystemService.ts`: Abstraction for file operations.
-   `gitService.ts`: Wrapper for `simple-git`.
-   `contextManager.ts`: Tracks the "Active Context" (open files, selected code).
-   `shellExecutionService.ts`: Centralizes shell command execution, often integrating with the policy engine.

## Dependencies
-   `simple-git`: For git operations.
-   `fs-extra` / `node:fs`: For file operations.
