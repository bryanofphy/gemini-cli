# CLI UI Contexts - Technical Summary

**Target Audience:** Senior Software Engineer

## Architectural Role
`packages/cli/src/ui/contexts` manages the global state of the CLI application using React Context. It provides dependency injection and state sharing across the component tree without prop drilling.

## Design Patterns
-   **Provider Pattern**: Each context has a Provider component that wraps the application.
-   **Global State**: Manages settings, user session data, active theme, and input focus.

## Key Components
-   `SettingsContext`: Exposes the loaded configuration and provides methods to update it.
-   `SessionContext`: Tracks the current chat session, including history and metadata.
-   `ThemeContext`: Manages the active color scheme and styling constants.
-   `KeypressContext`: Global handler for keyboard shortcuts and input modes.

## Critical Data Flow
1.  **Initialization**: Providers are initialized in `AppContainer`.
2.  **Consumption**: UI components use hooks (e.g., `useSettings()`) to access or modify this state.
