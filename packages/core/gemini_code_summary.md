# Gemini CLI Core - Technical Summary

**Target Audience:** Senior Software Engineer

## Architectural Role
`packages/core` is the backend brain of the Gemini CLI. It orchestrates the interaction between the user, the Gemini API, and the local system. It is responsible for:
-   Managing the chat session and context.
-   Constructing prompts and handling token limits.
-   Executing tools (file system, shell, web).
-   Integrating with the Model Context Protocol (MCP).
-   Managing agent lifecycles and sub-agent delegation.

## Design Patterns
-   **Orchestrator/Scheduler**: The `Scheduler` (and related `coreToolScheduler`) manages the execution flow, handling the model's tool calls and feeding results back.
-   **Plugin/Tool Registry**: Tools are registered in a central registry (`ToolRegistry`), allowing dynamic capability extension.
-   **Agent Pattern**: Specialized agents (e.g., `codebase-investigator`, `cli-help`) are implemented as distinct modules that can be delegated to.
-   **Policy Engine**: A policy engine governs sensitive actions (like file writes or shell execution), requiring user approval based on configuration.
-   **Dependency Injection**: Services (like `FileSystemService`, `GitService`) are often injected or instantiated centrally to manage state and mockability.

## Critical Data Flow
1.  **Input**: User input (text) or tool output enters the `GeminiChat` or `Scheduler`.
2.  **Processing**:
    -   The `ContentGenerator` or `GeminiChat` constructs the prompt, including context and available tools.
    -   The request is sent to the Gemini API (via `@google/genai`).
3.  **Decision**: The model returns a text response or a tool call request.
4.  **Execution**:
    -   If a tool call is requested, the `Scheduler` validates it against the `PolicyEngine`.
    -   The tool is executed (e.g., `run_shell_command`).
    -   Output is captured and fed back to the model as a new turn.
5.  **Output**: Final text response is returned to the consumer (CLI UI).

## Key Components
-   `src/index.ts`: The main entry point, exporting all public APIs.
-   `src/core/geminiChat.ts`: Manages the chat history and interaction loop.
-   `src/scheduler/scheduler.ts`: Handles the execution of tool calls and the "loop" of model-tool-model interactions.
-   `src/tools/`: Contains the implementation of built-in tools (`read-file`, `run_shell_command`, etc.).
-   `src/agents/`: Definitions for specialized sub-agents.
-   `src/mcp/`: Implements the Model Context Protocol client to connect with external tools.
-   `src/policy/policy-engine.ts`: Enforces security policies (e.g., asking for confirmation).

## Dependencies
-   `@google/genai`: The official SDK for interacting with Gemini models.
-   `@modelcontextprotocol/sdk`: For connecting to MCP servers.
-   `zod`: For schema validation (tool arguments, config).
-   `opentelemetry`: For observability and tracing.
