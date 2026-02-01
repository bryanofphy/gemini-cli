# Gemini CLI UI - Technical Summary

**Target Audience:** Senior Software Engineer

## Architectural Role
`packages/cli` is the presentation layer and entry point for the Gemini CLI application. It handles:
-   Command-line argument parsing (using `yargs`).
-   Rendering the interactive terminal UI (using `React` and `Ink`).
-   Managing the non-interactive execution mode (piping input/output).
-   Application bootstrapping (loading config, authentication, auto-updates).

## Design Patterns
-   **React/Component-Based UI**: The terminal interface is built as a tree of React components (`src/ui`), rendered to stdout via `Ink`.
-   **Context Provider Pattern**: Heavily uses React Context (`SettingsContext`, `SessionContext`, `KeypressContext`) to share state like configuration, user session data, and keyboard inputs across the component tree.
-   **Event-Driven Output**: `ConsolePatcher` and `coreEvents` (from core) decouple the backend logic's output from the UI's rendering, allowing stream-like updates.
-   **Main Loop/Entry Point**: `src/gemini.tsx` acts as the `main()` function, initializing the environment before handing off to React.

## Critical Data Flow
1.  **Startup**: `src/index.ts` -> `src/gemini.tsx`. Config is loaded, arguments parsed.
2.  **Mode Selection**:
    -   **Interactive**: Launches `startInteractiveUI`, which renders the `AppContainer` via Ink.
    -   **Non-Interactive**: Calls `runNonInteractive` to process input/output via stdio.
3.  **User Input**: Captured via `Ink`'s `useInput` or standard stdin reading, then fed into the `GeminiChat` instance (in `core`).
4.  **Rendering**: State changes in `core` (e.g., new token arrived, tool executed) trigger React re-renders to update the terminal display.

## Key Components
-   `src/gemini.tsx`: The application bootstrapper. Handles auth, flags, and cleanup.
-   `src/ui/AppContainer.tsx`: The root React component for the interactive UI.
-   `src/nonInteractiveCli.ts`: Logic for the "pipe-in/pipe-out" execution mode.
-   `src/config/config.ts`: Loads and merges configuration from files and CLI flags.
-   `src/ui/contexts/`: Directory containing React Context definitions.
-   `src/ui/components/`: Reusable UI elements (spinners, code blocks, input fields).

## Dependencies
-   `@google/gemini-cli-core`: The backend logic.
-   `ink`: React-based renderer for CLI interfaces.
-   `react`: UI framework.
-   `yargs`: Argument parsing.
-   `zod`: Schema validation.
