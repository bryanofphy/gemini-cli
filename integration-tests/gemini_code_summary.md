# Gemini CLI Integration Tests - Technical Summary

**Target Audience:** Senior Software Engineer

## Architectural Role
`integration-tests` contains the end-to-end test suite for the Gemini CLI. These tests verify the system's functionality as a black box, ensuring that commands, tools, and UI interactions work as expected when the components are integrated.

## Design Patterns
-   **Deterministic Replay**: Heavily relies on "fake responses" (stored in `*.responses` files) to mock the Gemini API. This allows tests to be deterministic, fast, and free of API costs.
-   **Test Rig Pattern**: Uses the `TestRig` class (from `packages/test-utils`) to manage the CLI process lifecycle, sandbox filesystem, and telemetry verification.
-   **Telemetry Verification**: Verifies internal logic (like tool execution) by inspecting generated telemetry logs rather than parsing flaky natural language output.

## Critical Data Flow
1.  **Setup**: `TestRig` creates a temporary directory and generates a `settings.json` configured for local testing.
2.  **Mocking**: The CLI is started with `--fake-responses <path/to/responses>`.
3.  **Execution**: The test script drives the CLI (via stdin or arguments).
4.  **Mock Response**: When the CLI requests completion, the local mock provider returns the pre-recorded response from the file.
5.  **Verification**: The test asserts on terminal output (stdout/stderr) or polls `telemetry.log` for expected events.

## Key Components
-   `*.test.ts`: The actual test files (e.g., `file-system.test.ts`, `telemetry.test.ts`).
-   `*.responses`: JSON files containing recorded LLM responses.
-   `test-helper.ts`: Local utilities specific to this suite.

## Dependencies
-   `@google/gemini-cli-test-utils`: The core testing infrastructure.
-   `vitest`: Test runner.
