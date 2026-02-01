# Core Agents - Technical Summary

**Target Audience:** Senior Software Engineer

## Architectural Role
`packages/core/src/agents` defines the "personas" or specialized agents that the system can employ. It manages the lifecycle, loading, and definition of these agents, allowing the CLI to switch between a generalist mode and specialized modes (like a "Codebase Investigator").

## Design Patterns
-   **Factory Pattern**: `AgentLoader` acts as a factory, instantiating the correct agent strategy based on configuration or context.
-   **Strategy Pattern**: Different agents (e.g., `GeneralistAgent`, `CodebaseInvestigator`) implement a common interface but provide different system prompts, toolsets, and behaviors.
-   **Registry**: A central registry tracks available agents.

## Critical Data Flow
1.  **Selection**: The `Scheduler` or `GeminiChat` requests an agent (defaulting to Generalist).
2.  **Instantiation**: `AgentLoader` loads the agent definition.
3.  **Context Injection**: The agent's specific system instructions and specialized tools are injected into the context window sent to the LLM.

## Key Components
-   `agentLoader.ts`: The main entry point for retrieving agent instances.
-   `generalist-agent.ts`: The default agent logic, capable of general reasoning and tool use.
-   `codebase-investigator.ts`: A specialized agent optimized for deep file analysis and architecture mapping.
-   `types.ts`: Interface definitions for what constitutes an "Agent".

## Dependencies
-   `@google/genai`: For defining model parameters specific to agents.
