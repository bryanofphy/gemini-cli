# CLI UI Utils - Technical Summary

**Target Audience:** Senior Software Engineer

## Architectural Role
`packages/cli/src/ui/utils` provides helper functions specific to the UI rendering layer. It includes logic for text formatting, color manipulation, and Ink-specific hacks or workarounds.

## Key Components
-   `ConsolePatcher.ts`: Critical component that intercepts `console.log/error` calls and redirects them to the UI's log stream, preventing them from messing up the Ink render cycle.
-   `updateCheck.ts`: Logic for checking for new CLI versions and displaying notifications.
-   `markdown.ts`: Utilities for rendering Markdown text in the terminal.

## Dependencies
-   `ink`: The rendering target.
