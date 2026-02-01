# Core Utils - Technical Summary

**Target Audience:** Senior Software Engineer

## Architectural Role
`packages/core/src/utils` is a collection of low-level helper functions and shared types used throughout the core package. It prevents code duplication for common tasks like string manipulation, path handling, and error parsing.

## Design Patterns
-   **Utility Library**: Stateless, pure functions.
-   **Polyfills/Wrappers**: consistent interfaces for system APIs.

## Key Components
-   `paths.ts`: Cross-platform path normalization and resolution.
-   `errors.ts`: Custom error classes (`GeminiError`, `PolicyError`).
-   `schemaValidator.ts`: Helper for Zod schema validation.
-   `textUtils.ts`: String formatting, truncation, and analysis.

## Dependencies
-   `zod`: Validation.
-   `node:path`, `node:fs`: Standard library.
