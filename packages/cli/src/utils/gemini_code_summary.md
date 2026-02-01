# CLI Utils - Technical Summary

**Target Audience:** Senior Software Engineer

## Architectural Role
`packages/cli/src/utils` contains general-purpose utility functions used by the CLI package. Unlike `ui/utils`, these are not rendering-specific and may be used by the config, core, or command layers.

## Key Components
-   `readStdin.ts`: Asynchronously reads data piped to stdin.
-   `sandbox.ts`: Logic for spawning the CLI in a sandboxed environment (Docker/Podman).
-   `sessionCleanup.ts`: Maintenance tasks for cleaning up old session files.
-   `relaunch.ts`: Logic for restarting the CLI process (e.g., after memory configuration changes).

## Dependencies
-   `node:child_process`, `node:fs`: System APIs.
