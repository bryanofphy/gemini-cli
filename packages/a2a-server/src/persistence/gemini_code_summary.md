# A2A Persistence - Technical Summary

**Target Audience:** Senior Software Engineer

## Architectural Role
`packages/a2a-server/src/persistence` manages the storage of task state, logs, or results. Since the server is stateless, this layer persists necessary data to an external store (like GCS or local disk) to allow for asynchronous task retrieval.

## Key Components
-   `requestStorage.ts`: Interface for storing request inputs and outputs.

## Dependencies
-   `@google-cloud/storage`: For GCS integration (likely).
