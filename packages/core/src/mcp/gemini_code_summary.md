# Core MCP - Technical Summary

**Target Audience:** Senior Software Engineer

## Architectural Role
`packages/core/src/mcp` implements the client side of the **Model Context Protocol (MCP)**. It enables the Gemini CLI to connect to external "servers" (like the `vscode-ide-companion` or third-party tools) to discover and use their capabilities.

## Design Patterns
-   **Client-Server**: Implements the standard MCP JSON-RPC protocol.
-   **Transport Abstraction**: Supports different transports (Stdio, SSE/HTTP).
-   **Proxy**: Exposes remote MCP tools as local tools in the `ToolRegistry`.

## Critical Data Flow
1.  **Connection**: CLI initiates a connection to an MCP server (e.g., defined in config).
2.  **Negotiation**: Client and Server exchange capabilities (Handshake).
3.  **Discovery**: Client requests the list of available tools/resources.
4.  **Invocation**: When the Agent calls a tool, the request is serialized and sent over the MCP transport to the server for execution.

## Key Components
-   `mcp-client.ts`: The core client logic.
-   `oauth-provider.ts`: Handles authentication flows if the MCP server requires it.
-   `config.ts`: Parsing MCP server configuration.

## Dependencies
-   `@modelcontextprotocol/sdk`: The official SDK for the protocol.
