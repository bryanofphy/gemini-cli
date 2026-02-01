# Gemini CLI Behavioral Evals - Technical Summary

**Target Audience:** Senior Software Engineer

## Architectural Role
The `evals` directory contains behavioral evaluations designed to measure the model's decision-making quality. Unlike integration tests (which verify *if* the code works), evals verify *what* the model chooses to do (e.g., "Does it decide to use `write_file` when asked to save code?").

## Design Patterns
-   **Probabilistic Assertion**: Tests are categorized by reliability policies:
    -   `ALWAYS_PASSES`: Deterministic behaviors that must never fail (run in CI).
    -   `USUALLY_PASSES`: Behaviors that are mostly reliable but may have occasional LLM-induced flakiness (run nightly).
-   **Helper Abstraction**: Uses `evalTest` to standardize the setup, execution, and assertion logic for evaluation cases.
-   **Log Analysis**: Some evals may enable logging to `evals/logs` for deeper debugging of the model's "thought process".

## Critical Data Flow
1.  **Test Definition**: A test case is defined with a specific prompt and an assertion function.
2.  **Execution**: `evalTest` initializes a `TestRig` (spawning the CLI).
3.  **Interaction**: The prompt is sent to the CLI.
4.  **Assertion**: The test code inspects the CLI's output or telemetry (via `TestRig`) to verify that the model triggered the expected tools or produced the correct text.

## Key Components
-   `evals/test-helper.ts`: The primary entry point for defining evals. Exports `evalTest`.
-   `*.eval.ts`: Individual evaluation files (e.g., `gitRepo.eval.ts` tests git-related behaviors).
-   `README.md`: Detailed documentation on running and interpreting evals.

## Dependencies
-   `@google/gemini-cli-test-utils`: Provides the `TestRig` for controlling the CLI.
-   `vitest`: The test runner.
