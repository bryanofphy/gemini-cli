# Third Party: get-ripgrep - Technical Summary

**Target Audience:** Senior Software Engineer

## Architectural Role
`third_party/get-ripgrep` is a vendored/forked utility module responsible for ensuring the `ripgrep` (rg) binary is available to the Gemini CLI. `ripgrep` is critical for the CLI's file search capabilities (powering tools like `grep` or `filesearch`).

## Design Patterns
-   **Post-Install Hook**: Uses a `postinstall` script to download the appropriate binary for the host OS/architecture immediately after `npm install`.
-   **Wrapper**: Abstraction layer that provides the path to the executable, shielding the main codebase from platform-specific path logic.

## Critical Data Flow
1.  **Installation**: `npm install` triggers `src/postinstall.js` (implied from package.json).
2.  **Download**: The script detects the OS (Win/Mac/Linux) and architecture (x64/arm64), downloads the correct release from GitHub, and unzips it.
3.  **Runtime**: The main application imports this module to get the absolute path to the `rg` executable.

## Key Components
-   `src/index.js`: Exports the path to the binary.
-   `src/downloadRipGrep.js`: Logic for fetching and extracting the binary.
-   `package.json`: Defines dependencies like `got` (http) and `extract-zip`.

## Dependencies
-   `ripgrep` (Binary): The Rust-based search tool.
-   `got`, `extract-zip`: For downloading artifacts.
