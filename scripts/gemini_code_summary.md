# Gemini CLI Scripts - Technical Summary

**Target Audience:** Senior Software Engineer

## Architectural Role
The `scripts` directory contains the automation machinery for the Gemini CLI monorepo. It handles the entire development lifecycle, including building packages, running tests, linting, generating documentation, and managing releases.

## Design Patterns
-   **Task Automation**: Node.js scripts (JavaScript/TypeScript) are used instead of complex Makefiles or shell scripts for cross-platform compatibility and easier logic management.
-   **Monorepo orchestration**: Scripts like `build_package.js` are designed to handle dependencies between the internal packages (`core`, `cli`, etc.).
-   **Code Generation**: Scripts such as `generate-settings-schema.ts` and `generate-settings-doc.ts` ensure that documentation and validation schemas remain in sync with the code.

## Key Components
-   `build.js` / `build_package.js`: The build system entry points.
-   `start.js`: Launches the CLI in development mode.
-   `prepare-package.js` / `releasing/`: Scripts for versioning and publishing to npm/GitHub.
-   `telemetry*.js`: Utilities for handling telemetry during development or specific environments.
-   `generate-*.ts`: Generators for docs and schemas.

## Dependencies
-   `esbuild`: The bundler used by the build scripts.
-   `node:fs`, `node:path`: Standard Node.js APIs for file manipulation.
