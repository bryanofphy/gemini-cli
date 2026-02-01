# CLI Config - Technical Summary

**Target Audience:** Senior Software Engineer

## Architectural Role
`packages/cli/src/config` manages the loading, validation, and persistence of the CLI's configuration. It handles user settings (`config.yaml`), project-specific overrides, authentication credentials, and security policies.

## Design Patterns
-   **Layered Configuration**: Merges defaults < user config < project config < command line flags.
-   **Schema Validation**: Uses Zod to ensure configuration validity.
-   **Secure Storage**: Manages sensitive data (like auth tokens) securely.

## Critical Data Flow
1.  **Startup**: `loadCliConfig` reads setting files and env vars.
2.  **Validation**: Config is validated against schemas.
3.  **Authentication**: `auth.ts` handles the login flow (OAuth, API Key) and stores credentials.
4.  **Runtime**: Other components request config values (e.g., "Which model to use?").

## Key Components
-   `config.ts`: Main entry point for loading configuration.
-   `settings.ts`: Definition of the settings object structure.
-   `auth.ts`: Authentication flows.
-   `policy.ts`: Policy configuration loading.
-   `sandboxConfig.ts`: Configuration for the sandbox environment.

## Dependencies
-   `zod`: For schema validation.
-   `@iarna/toml`, `js-yaml`: For parsing config files.
