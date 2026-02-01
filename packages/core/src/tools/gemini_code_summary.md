# Core Tools - Technical Summary

**Target Audience:** Senior Software Engineer

## Architectural Role
`packages/core/src/tools` contains the implementations of the built-in capabilities provided to the Gemini agent. It serves as the bridge between the AI's intent (e.g., "I want to read file X") and the actual system operation.

## Design Patterns
-   **Command Pattern**: Each tool (`read-file`, `run_shell_command`) encapsulates a specific action with defined inputs and outputs.
-   **Registry**: `ToolRegistry` dynamically manages the set of available tools, allowing tools to be enabled/disabled or added at runtime (e.g., via MCP).
-   **Schema Definition**: Every tool exports a Zod schema defining its arguments, which is used to generate the function declaration sent to the LLM.

## Critical Data Flow
1.  **Definition**: Tools register their schemas with `ToolRegistry`.
2.  **Discovery**: The `ContentGenerator` queries the registry to send available tools to the LLM.
3.  **Invocation**: When the LLM calls a tool, the `Scheduler` looks up the implementation in this directory and executes it.

## Key Components
-   `tool-registry.ts`: Central hub for managing available tools.
-   `tools.ts`: Base interfaces and types for tool definitions.
-   `read-file.ts`, `write-file.ts`: File system operations.
-   `shell.ts`: Shell command execution logic.
-   `mcp-tool.ts`: Adapter for tools provided by external MCP servers.

## Dependencies
-   `zod`: For strict runtime validation of tool arguments.
-   `fs`, `child_process`: Node.js built-ins for actual execution.
