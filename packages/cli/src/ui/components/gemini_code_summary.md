# CLI UI Components - Technical Summary

**Target Audience:** Senior Software Engineer

## Architectural Role
`packages/cli/src/ui/components` contains the library of React components used to build the terminal interface. These components render to stdout using `Ink`.

## Design Patterns
-   **Atomic Design**: Components are roughly split into atoms (shared), molecules (messages), and organisms (views).
-   **Presentational Components**: Most components are pure, receiving data via props or context.

## Critical Data Flow
-   **Rendering**: Components receive state from `contexts/` or props and return `Ink` elements (`<Text>`, `<Box>`).
-   **User Interaction**: Components handle keypress events (via `useInput`) to support navigation or selection.

## Key Components
-   `messages/`: Components for rendering chat turns (UserMessage, ModelResponse, ToolCall).
-   `views/`: High-level screens (e.g., `ChatView`, `HistoryView`).
-   `shared/`: Reusable widgets (Spinner, Table, MarkdownRenderer).
-   `triage/`: Components specific to the triage flow.

## Dependencies
-   `ink`: The rendering engine.
-   `react`: The component framework.
