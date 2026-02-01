# CLI UI Hooks - Technical Summary

**Target Audience:** Senior Software Engineer

## Architectural Role
`packages/cli/src/ui/hooks` contains custom React hooks that encapsulate reusable logic for the terminal UI. These hooks often bridge the gap between React's declarative nature and the imperative needs of a terminal (keypresses, focus management).

## Design Patterns
-   **Custom Hooks**: Encapsulate complex logic into reusable functions (`use...`).
-   **Composition**: Hooks can use other hooks to build up functionality.

## Key Components
-   `useFocus`: Manages focus state for interactive elements in the terminal.
-   `useKeypress`: Abstraction for handling keyboard input via Ink.
-   `useScroll`: Logic for implementing scrollable viewports in the terminal.

## Dependencies
-   `ink`: For low-level input handling (`useInput`).
