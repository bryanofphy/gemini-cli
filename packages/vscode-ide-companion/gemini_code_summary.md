# Gemini CLI VS Code Companion - Technical Summary

**Target Audience:** Senior Software Engineer

## Architectural Role
`packages/vscode-ide-companion` is a VS Code extension that bridges the gap between the standalone Gemini CLI and the user's IDE. It transforms VS Code into an MCP (Model Context Protocol) Server, allowing the Gemini CLI (running in a separate terminal) to:
-   Read open file context.
-   Propose code changes via diff views.
-   Sync workspace state.

## Design Patterns
-   **MCP Server**: Implements the Model Context Protocol to expose IDE capabilities as "tools" to the CLI agent.
-   **Local Server**: Spawns an internal Express.js server (`IDEServer`) to handle JSON-RPC requests from the CLI.
-   **Sidecar/Companion**: Runs alongside the main application, communicating via a local port and shared secrets (token/port file).
-   **Observer**: Watches workspace events (`onDidChangeTextDocument`, `onDidChangeWorkspaceFolders`) to push updates to the CLI.

## Critical Data Flow
1.  **Startup**: Extension activates, starts `IDEServer` on a random port.
2.  **Discovery**: Writes connection info (port, auth token) to a temporary file and environment variables (`GEMINI_CLI_IDE_SERVER_PORT`).
3.  **Connection**: The Gemini CLI reads this info and connects to the extension via HTTP.
4.  **Context Sync**: `OpenFilesManager` detects open files and pushes this context to the CLI via MCP notifications.
5.  **Tool Execution**:
    -   CLI Agent decides to edit a file.
    -   Sends `openDiff` MCP tool call to the extension.
    -   Extension (`DiffManager`) opens a Diff Editor in VS Code.
    -   User accepts/rejects. Result returned to CLI.

## Key Components
-   `src/extension.ts`: Main entry point. Registers commands and activates the `IDEServer`.
-   `src/ide-server.ts`: The core logic. Hosts the Express server and the `McpServer` instance.
-   `src/diff-manager.ts`: Manages the lifecycle of "Diff Editors" (showing proposed changes vs current disk content).
-   `src/open-files-manager.ts`: Monitors active editors to provide "context" (what files the user is looking at).

## Dependencies
-   `vscode`: The VS Code Extension API.
-   `@modelcontextprotocol/sdk`: To implement the MCP server.
-   `express`: For the local communication channel.
-   `cors`: To handle local request security.
