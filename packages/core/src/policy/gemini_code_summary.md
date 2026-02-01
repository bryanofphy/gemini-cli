# Core Policy - Technical Summary

**Target Audience:** Senior Software Engineer

## Architectural Role
`packages/core/src/policy` enforces security and operational constraints. It is the "guardrail" system that decides whether a tool call is allowed to proceed automatically, requires user confirmation, or is strictly forbidden.

## Design Patterns
-   **Rule Engine**: Evaluates a set of configured rules against a proposed action.
-   **Configuration-Driven**: Policies are often defined in user configuration (e.g., "Always allow `read-file` in project root").
-   **Access Control**: Similar to an IAM system, defining who (Agent) can do what (Tool) on which resources (Paths).

## Critical Data Flow
1.  **Input**: A `ToolCall` object (Tool Name + Arguments).
2.  **Evaluation**: `PolicyEngine` checks the user's settings and security defaults.
3.  **Decision**: Returns a `PolicyDecision` (`ALLOW`, `DENY`, `ASK_USER`).
4.  **Enforcement**: The `Scheduler` enforces this decision.

## Key Components
-   `policy-engine.ts`: The main logic for evaluating tool calls against rules.
-   `types.ts`: Definitions of `ApprovalMode` (e.g., `YOLO` vs `Strict`) and `PolicyDecision`.
-   `config.ts`: Loads policy configurations from files.

## Dependencies
-   `@iarna/toml`: Often used for policy configuration files.
