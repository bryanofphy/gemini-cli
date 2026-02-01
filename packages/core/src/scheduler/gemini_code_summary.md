# Core Scheduler - Technical Summary

**Target Audience:** Senior Software Engineer

## Architectural Role
`packages/core/src/scheduler` handles the execution lifecycle of a tool call. While `core/` decides *what* to do, `scheduler/` manages *how* it is done—specifically focusing on the user approval loop, argument modification, and the actual function invocation.

## Design Patterns
-   **Interceptor/Middleware**: The scheduler intercepts the raw tool call from the model to check permissions.
-   **Human-in-the-Loop**: Core responsibility is pausing execution to ask the user "Do you want to run this command?", handling their response (Approve, Deny, Edit), and then proceeding.
-   **State Management**: Tracks the status of a tool call (Pending, Approved, Executing, Completed).

## Critical Data Flow
1.  **Trigger**: The model emits a `functionCall`.
2.  **Interception**: `Scheduler` catches this and checks the `PolicyEngine`.
3.  **Confirmation**: If required, a confirmation request is sent to the `ConfirmationBus` (UI).
4.  **Action**:
    -   **Approve**: `ToolExecutor` runs the tool.
    -   **Edit**: User modifies arguments; `ToolModificationHandler` updates the call.
    -   **Deny**: Execution is blocked, and an error is returned to the model.
5.  **Result**: The output is returned to the `Core` loop.

## Key Components
-   `scheduler.ts`: Main orchestration logic.
-   `tool-executor.ts`: Handles the actual invocation of the tool implementation.
-   `confirmation.ts`: Logic for formatting and handling user confirmation requests.
-   `tool-modifier.ts`: Logic allowing users to "tweak" a command before running it.

## Dependencies
-   `packages/core/src/policy`: To know if confirmation is needed.
-   `packages/core/src/tools`: To find the function to execute.
