# Core Logic - Technical Summary

**Target Audience:** Senior Software Engineer

## Architectural Role
`packages/core/src/core` is the heart of the application. It manages the fundamental interaction loop with the Gemini API, handles token management, and orchestrates the high-level flow of conversation turns.

## Design Patterns
-   **Facade**: `GeminiChat` provides a simplified interface to the complex state management of a multi-turn LLM conversation.
-   **State Machine**: Manages the transitions between `User Input` -> `Model Generation` -> `Tool Execution` -> `Model Response`.
-   **Adapter**: Wraps the raw `@google/genai` client to handle project-specific needs like retries, logging, and token counting.

## Critical Data Flow
1.  **Input**: User text is received by `GeminiChat`.
2.  **Context Assembly**: `ContentGenerator` combines the user input with history, system prompts, and tool definitions.
3.  **API Request**: `GeminiRequest` sends the payload to Google's GenAI API.
4.  **Response Handling**: The raw response is parsed. If it's a tool call, it's delegated to the `Scheduler`. If it's text, it's returned to the UI.

## Key Components
-   `geminiChat.ts`: Manages the session state and conversation history.
-   `client.ts`: The low-level wrapper around the GenAI SDK.
-   `prompts.ts`: Logic for constructing the system prompt.
-   `tokenLimits.ts`: Utilities for estimating and managing context window usage.

## Dependencies
-   `@google/genai`: The primary driver for LLM interaction.
